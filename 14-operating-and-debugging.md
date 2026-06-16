# 14 — Operating and debugging MQTT

> **You'll be able to:** debug a live broker with `mosquitto_sub`/`mosquitto_pub`,
> read `$SYS` health, capture packets, and work through Umka's real failure
> catalog.

This is the hands-on lecture. The recurring theme from the whole course: **MQTT
fails silently, so you debug by observing at the broker, not by trusting clients.**
The tools below are how you observe.

## The two essential tools: mosquitto_sub / mosquitto_pub

Your stethoscope and your test injector. Install via the `mosquitto-clients`
package.

**`mosquitto_sub` — watch what's actually flowing:**

```bash
# Subscribe to EVERYTHING (the firehose) — best first move when "nothing works":
mosquitto_sub -h localhost -p 41883 -u cms -P "$PW" -t '#' -v
#   -v prints "topic payload" so you see which topic each message is on
#   '#' matches every topic (needs broad read ACL — use a privileged role)

# Watch one kiosk's whole tree:
mosquitto_sub -h localhost -p 41883 -u cms -P "$PW" -t 'umka/kiosks/kiosk-1-1/#' -v

# Watch all commands across the fleet, to see if a command even hit the wire:
mosquitto_sub -h localhost -p 41883 -u cms -P "$PW" -t 'umka/kiosks/+/commands/#' -v
```

If a message *appears* here, it routed; if it doesn't, the publisher failed
(usually an ACL drop or a topic typo — lecture 10). This single tool resolves most
"my message disappeared" tickets in seconds, because it makes the silent visible.

**`mosquitto_pub` — inject a known-good message:**

```bash
# Simulate the CMS issuing a power command, to test the kiosk side in isolation:
mosquitto_pub -h localhost -p 41883 -u cms -P "$PW" \
  -t 'umka/kiosks/kiosk-1-1/commands/power' \
  -m '{"commandId":"test-1","issuedAt":"2026-06-16T10:00:00Z","value":"off"}'
```

Injecting as a specific **role** is also how you test the ACL: publish the same
message as `kiosk` (silent drop) vs `cms` (delivered) and watch your subscriber —
that's the lecture 10 lab, and it's the fastest way to confirm an authorization
bug.

Useful flags: `-q 1` (QoS), `-r` (retain), `-n` (null/empty payload — clears a
retained message), `--will-*` (test wills, lecture 8 lab), `-d` (debug: prints the
CONNECT/PUBLISH/PINGREQ handshake — a poor man's packet trace).

## Broker health: the `$SYS` tree

Mosquitto publishes its own metrics under the reserved `$SYS/` topic tree. Watch
it to gauge broker health:

```bash
mosquitto_sub -h localhost -p 41883 -u cms -P "$PW" -t '$SYS/#' -v
```

Useful branches:

| Topic | Tells you |
|---|---|
| `$SYS/broker/clients/connected` | how many clients are connected right now |
| `$SYS/broker/clients/disconnected` | persistent sessions currently offline |
| `$SYS/broker/messages/received` / `sent` | throughput |
| `$SYS/broker/load/messages/.../1min` | message rate trend |
| `$SYS/broker/retained messages/count` | retained-message accumulation (lecture 6) |
| `$SYS/broker/uptime` | did the broker restart? (explains a blank dashboard — lecture 6) |

> **In Umka:** the docker healthcheck *uses* `$SYS` — it runs `mosquitto_sub -t
> '$SYS/#' -C 1 -W 3` as the `healthcheck` user (whose ACL grants only `read
> $SYS/#`) to confirm the broker answers. If `clients/connected` is far below your
> expected fleet size, kiosks aren't connecting (creds? network? VPN?). If
> `$SYS/broker/uptime` just reset, retained state was wiped (`persistence false`)
> and the dashboard will be blank until kiosks re-publish — *expected*, not a bug.

## Packet-level: tcpdump / Wireshark

When you need ground truth below the application — is the client *actually* setting
`clean`/the will/the QoS it claims (lecture 11)? — capture packets:

```bash
# Capture broker traffic to a file, open in Wireshark (has an MQTT dissector):
sudo tcpdump -i any -w mqtt.pcap 'tcp port 41883'
```

Wireshark labels packet types, flags, topic, QoS, retain, the will — everything
from lecture 11. Reach for this for the *hard* cases: a client that reconnects in a
loop (clientId collision — lecture 7), a QoS that's silently downgraded, a will
that won't fire. For everyday debugging, `mosquitto_sub -t '#'` is enough; packets
are the escalation.

## Umka failure catalog — symptom → cause → fix

Real failure modes from this project, as a lookup table. Notice how many are
*silent* at the source — that's the through-line.

| Symptom | Likely cause | Confirm / fix |
|---|---|---|
| Publish "succeeds," subscriber gets nothing | **ACL write missing** for that role+topic (silent drop) | `mosquitto_sub -t '#'` as cms; add `topic write` in `acl.conf`; **restart broker** (lec. 10) |
| Added a new topic, messages vanish | ACL not updated for the new topic | same as above — every new topic needs a grant (lec. 10) |
| Edited ACL, still dropping | **Stale bind-mounted inode** on SIGHUP reload | full container restart, not SIGHUP (lec. 10) |
| Command times out in ActionLog | kiosk offline, or silent ACL drop, or no ack handler | check `system/heartbeat` retained value; check `commands/#` on the wire; check `ack` topic |
| Kiosk flaps online/offline rapidly | **clientId collision** — two processes, same id | unique clientId per process; look for a stale Player racing a new one (lec. 7) |
| Dashboard blank after broker restart | retained state wiped (`persistence false`) | expected; wait for kiosks to re-publish (lec. 6) |
| Dashboard goes deaf after a network blip | missing **re-subscribe** on `clean:true` reconnect | re-subscribe in the connect handler (lec. 7) |
| Kiosk shows "online" but screen is frozen | renderer wedged; MQTT keepalive still answering | application heartbeat watchdog (Sentinel) restarts Player (lec. 9) |
| `[MQTT] Failed to parse message` in Player logs | bare-string command on `commands/app` hits `JSON.parse` | **expected** on app_start/stop/restart; not a bug (lec. 12) |
| Stale "playing" status for an unplugged kiosk | retained status has no freshness | trust the will + `graceful` flag for liveness, not retained status; check `timestamp` (lec. 6/8) |
| Can't tell planned shutdown from crash | reading only "offline" | read the `graceful` field on `system/heartbeat` (lec. 8) |

## An operational checklist for a new MQTT topic

Distilling the gotchas into a procedure (tape this to the wall):

1. Define the topic in `protocol/src/topics.ts` (never hand-type strings).
2. Add `topic write <pattern>` for the **publishing** role in `acl.conf`.
3. Add `topic read <pattern>` for each **consuming** role.
4. Decide QoS (0 best-effort / 1 must-arrive) and retain (current-state? → yes).
5. Add a `parseWirePayload` schema and validate at every ingest (lec. 12).
6. **Restart the broker container** (not SIGHUP) and verify with
   `mosquitto_sub -t '<topic>' -v` that real traffic flows.

Six steps, each one a lesson from an earlier lecture. Skip step 2 and you get the
silent drop; skip step 6 and you debug a phantom.

## The debugging mindset, one line

When something doesn't work, **don't ask the publisher if it worked — ask the
broker what it saw.** `mosquitto_sub -t '#' -v` is the answer to 80% of MQTT
tickets.

---

Previous: [13 — Patterns and architecture](13-patterns-and-architecture.md) ·
Next: [15 — MQTT 5.0 and why we mostly don't use it](15-mqtt-5.md)
