# 11 — The wire protocol, byte by byte (deep dive)

> **Optional.** Skip on a first pass. Come back when you need to read a packet
> capture, write a minimal client, or understand *why* MQTT is so cheap on the
> wire.
>
> **You'll be able to:** decode an MQTT packet from raw bytes and explain the
> fixed/variable header layout.

Everything in lectures 02–09 — CONNECT, PUBLISH, SUBSCRIBE, PINGREQ — is a
**control packet** with a precise binary layout. This lecture opens the envelope.
We cover MQTT **3.1.1** (the version Umka uses); lecture 15 notes the 5.0
additions.

## Every packet has the same skeleton

```
┌─────────────────────────────────────────────┐
│ Fixed header        (2–5 bytes, always)       │
│   byte 1: packet type (4 bits) + flags (4)    │
│   bytes 2..: Remaining Length (1–4 bytes, VBI) │
├─────────────────────────────────────────────┤
│ Variable header     (present for some types)  │
├─────────────────────────────────────────────┤
│ Payload             (present for some types)  │
└─────────────────────────────────────────────┘
```

This uniformity is why MQTT is tiny: a PINGREQ is literally **2 bytes** —
`0xC0 0x00` — because the fixed header alone is a complete packet for control
types that carry nothing.

## The fixed header, bit by bit

**Byte 1** packs the packet type and four flag bits:

```
 7   6   5   4   3   2   1   0
┌───┬───┬───┬───┬───┬───┬───┬───┐
│  packet type  │     flags     │
└───┴───┴───┴───┴───┴───┴───┴───┘
```

The 14 *defined* packet types (high nibble values 1–14; values 0 and 15 are
reserved in MQTT 3.1.1 — 15 becomes AUTH in MQTT 5.0):

| Value | Type | Direction | Purpose |
|---|---|---|---|
| 1 | CONNECT | C→B | open session |
| 2 | CONNACK | B→C | accept/reject |
| 3 | PUBLISH | both | carry a message |
| 4 | PUBACK | both | QoS 1 ack |
| 5 | PUBREC | both | QoS 2 step 1 |
| 6 | PUBREL | both | QoS 2 step 2 |
| 7 | PUBCOMP | both | QoS 2 step 3 |
| 8 | SUBSCRIBE | C→B | add filters |
| 9 | SUBACK | B→C | granted QoS |
| 10 | UNSUBSCRIBE | C→B | remove filters |
| 11 | UNSUBACK | B→C | ack |
| 12 | PINGREQ | C→B | keepalive |
| 13 | PINGRESP | B→C | keepalive ack |
| 14 | DISCONNECT | C→B | clean exit |

For most types the four flag bits are reserved (zero). **PUBLISH is the
exception** — its flags carry real meaning:

```
PUBLISH flags:  DUP │ QoS(2 bits) │ RETAIN
```

- **DUP** — this is a re-delivery (QoS 1/2 retransmit). Lecture 05.
- **QoS** — 0, 1, or 2.
- **RETAIN** — store as the topic's retained message. Lecture 06.

So a single byte tells you "this is a PUBLISH, QoS 1, not a dup, retained." When
you stare at a capture in lecture 14, that first byte is the most information-dense
one in the packet.

## Remaining Length — the variable-byte integer

Bytes 2+ encode how many bytes follow, using a clever **variable-length encoding**:
7 bits of value per byte, the high bit a "more bytes follow" continuation flag.
One byte covers 0–127; up to four bytes cover up to 268,435,455 bytes (256 MiB).
That's the maximum **Remaining Length** — i.e. variable header *plus* payload — so
the maximum application payload is 256 MiB *minus* the variable header (topic name
+ packet identifier for QoS > 0). This is where MQTT's oft-quoted 256 MB ceiling
comes from; the usable payload is a few bytes under it.

```
length 0–127      → 1 byte
length 128–16383  → 2 bytes
…                  up to 4 bytes
```

This is why small messages have tiny headers (1-byte length) but the protocol
still supports huge ones — you only pay length-encoding bytes proportional to the
size. It's the same frugality principle as the 2-byte PINGREQ.

## A real PUBLISH, decoded

Publish `playing` (7 bytes) to `a/b` at QoS 0, no retain, no dup:

```
30 0a 00 03 61 2f 62 70 6c 61 79 69 6e 67   ... (payload)
│  │  └──┬──┘ └─┬─┘ └──────── "playing" ────────┘
│  │     │     "a/b"
│  │     └ topic length = 0x0003 = 3
│  └ Remaining Length = 0x0a = 10 bytes follow
└ 0x30 = type 3 (PUBLISH), flags 0000 (qos0, no dup, no retain)
```

Byte-by-byte:
- `30` = `0011 0000` → PUBLISH, flags all zero.
- `0a` = remaining length 10.
- `00 03` = topic name length 3.
- `61 2f 62` = `a / b` in ASCII.
- (no packet identifier — QoS 0 PUBLISH has none; QoS 1/2 would insert a 2-byte id
  here.)
- `70 6c 61 79 69 6e 67` = `playing`, the payload — **opaque bytes** to the broker
  (lecture 02).

That's the whole message: 14 bytes for a topic + payload. Compare to the hundreds
of bytes of headers an equivalent HTTP POST would carry. *This* is what "1999 oil
pipeline over satellite" bought us.

## CONNECT, the heaviest packet

CONNECT's variable header carries the protocol name (`MQTT`), level (4 = v3.1.1),
a **connect-flags byte**, and the keepalive. The connect-flags byte is dense:

```
 bit:    7        6        5      4    3      2         1        0
       ┌────────┬────────┬──────┬───────────┬─────────┬──────────┬──────┐
       │username│password│ will │  will QoS │  will   │  clean   │ rsvd │
       │  flag  │  flag  │retain│ (2 bits)  │  flag   │ session  │  =0  │
       └────────┴────────┴──────┴───────────┴─────────┴──────────┴──────┘
         bit 7    bit 6   bit 5   bits 4-3    bit 2     bit 1      bit 0
```

Note **Will QoS occupies two bits** (4–3) — it's a QoS value (0/1/2), not a flag —
and bit 0 is **reserved and must be 0**. Every flag we discussed conceptually lives
here: clean session (lecture 07), the will flag + will QoS + will retain
(lecture 08), and whether username/password follow in the payload (lecture 10).
The CONNECT payload then
carries, in order: clientId, then (if their flags are set) will topic, will
payload, username, password. Decoding a CONNECT tells you a client's *entire*
configured behavior at a glance.

## Why this matters even if you never write a client

You will, someday, run `tcpdump`/Wireshark against the broker (lecture 14).
Wireshark has an MQTT dissector that labels all of this for you — but knowing the
layout means you can:

- Confirm a client *actually* set `retain`/`clean`/the will you think it did
  (rather than trusting the code).
- Spot a QoS mismatch (published 1, delivered 0) by reading the flag nibble.
- See a DUP-flagged retransmit and infer a lost PUBACK / flaky link.
- Recognize a 2-byte PINGREQ keeping a connection alive when no data flows.

The wire is the ground truth. Code lies (or has bugs); the bytes don't.

---

Previous: [10 — Security and ACLs](10-security-and-acls.md) ·
Next: [12 — What MQTT cannot do](12-limits-and-anti-patterns.md)
