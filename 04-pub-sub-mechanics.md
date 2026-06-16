# 04 — Publish / subscribe mechanics

> **You'll be able to:** trace a message from one publisher to N subscribers, and
> explain exactly what the broker does at each hop.

Lectures 01–03 gave you the parts. This one is about the *flow*: what packets
cross the wire and in what order when a client connects, subscribes, and messages
start moving. Knowing the packet sequence makes debugging (lecture 14) much
faster, because you can predict what *should* be on the wire.

## Connecting: CONNECT / CONNACK

Before anything, a client must establish an MQTT session by sending a **CONNECT**
packet over its (already-open) TCP/WebSocket connection. CONNECT carries:

- **clientId** — the session's unique name.
- **clean session / clean start** flag — keep or discard prior session state
  (lecture 07).
- **keepalive** — max seconds between client packets before the broker considers
  it dead (lecture 09).
- **username / password** — credentials (lecture 10).
- **will** — the Last Will message, if any (lecture 08).

The broker replies with **CONNACK**, which says *accepted* (and whether a prior
session was resumed) or *rejected* (bad credentials, etc.). No CONNACK, no
session — you cannot publish or subscribe before it.

```
client ──CONNECT (clientId, clean, keepalive, creds, will)──▶ broker
client ◀─────────────── CONNACK (accepted, sessionPresent) ── broker
```

> **In Umka:** every client sets a `clientId` and credentials. The Sentinel and
> Player also pass a `will` here (lecture 08). The Sentinel connects with
> `clean: false` (persistent session); Player, guide-app, and CMS use
> `clean: true`. Same CONNECT packet, different flags — and those flags change
> behavior dramatically, which is why lecture 07 exists.

## Subscribing: SUBSCRIBE / SUBACK

To start receiving, a client sends **SUBSCRIBE** with one or more
(topic filter, requested-QoS) pairs. The broker records them in its subscription
table and replies with **SUBACK**, granting a QoS per filter (it may grant a
*lower* QoS than requested — you don't always get what you ask for).

```
client ──SUBSCRIBE [(umka/kiosks/+/status, qos1)] ──▶ broker
client ◀──────────── SUBACK [granted: qos1] ──────── broker
```

Two things to internalize:

- **SUBSCRIBE returns immediately**; it does not back-fill history. From this
  moment forward you receive matching messages. The *one* exception: if a matching
  topic has a **retained** message, the broker delivers it right after SUBACK
  (lecture 06).
- The QoS in SUBSCRIBE is the **maximum** QoS at which the broker will deliver to
  *this* subscriber. Delivery QoS is `min(publish QoS, subscription QoS)` — see
  the QoS lecture. So a subscriber can "downgrade" itself.

> **In Umka:** the Sentinel subscribes to `commands/power`, `commands/app`, and
> the Player's `heartbeat` at QoS 1. The guide-app subscribes to the fleet
> filters. The CMS subscribes to a long list (`status`, `heartbeat`,
> `system/heartbeat`, `system/crash`, `system/logs`, `update-status`, `ack`,
> `iot/+/status`, `iot/+/ack`) — it's the central consumer that ingests everything
> and writes it to Payload collections.

## Publishing and fan-out: PUBLISH

A client sends **PUBLISH** (topic, payload, QoS, retain). The broker:

1. If `retain` is set, updates the stored retained message for that topic
   (lecture 06).
2. Finds every subscription whose filter matches the topic.
3. Sends a PUBLISH to each matching subscriber, at the negotiated QoS, with the
   QoS handshake appropriate to that level (lecture 05).

```
                                    ┌── match umka/kiosks/+/status ──▶ guide-app
publisher ──PUBLISH(.../status)──▶ broker
                                    └── match umka/kiosks/+/status ──▶ CMS
```

Key properties of fan-out:

- **One publish, many deliveries.** The publisher sends once; the broker
  replicates. Cost scales with subscriber count, on the *broker*, not the
  publisher.
- **Independent delivery.** Each subscriber's delivery (and QoS handshake) is
  independent. A slow subscriber doesn't block a fast one (the broker queues
  per-client).
- **No echo to self by default in MQTT 3.1.1.** If a client is subscribed to a
  topic it also publishes to, it *will* receive its own message (the broker
  doesn't know it's the same logical actor). MQTT 5 adds a "no local" option;
  3.1.1 doesn't. Design so you don't subscribe to your own chatter, or tag and
  ignore your own messages.

## Ordering guarantees (and their limits)

The spec guarantees ordering **per topic, between a given publisher and the
broker, and between the broker and a given subscriber**, at the same QoS. In
practice:

- Messages from one publisher to one topic arrive at a subscriber in send order.
- There is **no ordering guarantee across different topics.** A `commands/volume`
  and a `commands/playback` published back-to-back may be processed in either
  order by the subscriber. If order matters across topics, encode sequence in the
  payload (lecture 13 — we do exactly this with `seq` for seek).
- QoS 2's stronger handshake doesn't buy you cross-topic ordering either.

> **In Umka:** this is why the guide-folder seek fix uses a `seekRequest{position,
> seq}` pattern — a monotonically increasing `seq` in the payload lets the Player
> ignore stale/out-of-order seeks, because MQTT alone won't order them for us. When
> you need ordering MQTT doesn't provide, you add a sequence number; you don't
> assume the broker did it.

## Unsubscribing and disconnecting

- **UNSUBSCRIBE / UNSUBACK** removes a filter from the session.
- **DISCONNECT** is a clean, deliberate teardown the client sends before closing
  TCP. It tells the broker "I'm leaving on purpose" — which, crucially, makes the
  broker **discard the will** rather than fire it (lecture 08). If the TCP
  connection just drops without a DISCONNECT, the broker fires the will.

That single distinction — DISCONNECT vs. dropped socket — is the basis of Umka's
graceful-vs-crashed detection. Hold it; lecture 08 builds on it.

## The full packet sequence, one diagram

```
client                                   broker
  │                                         │
  ├──────────── CONNECT ───────────────────▶│
  │◀─────────── CONNACK ────────────────────┤
  │                                         │
  ├──────────── SUBSCRIBE ─────────────────▶│
  │◀─────────── SUBACK ─────────────────────┤
  │◀─────────── PUBLISH (retained, if any) ─┤   ← only if a retained msg matches
  │                                         │
  │            … live messages flow …       │
  │◀─────────── PUBLISH ────────────────────┤
  │◀─────────── PUBLISH ────────────────────┤
  │                                         │
  ├──────────── PINGREQ ───────────────────▶│   ← keepalive, lecture 09
  │◀─────────── PINGRESP ───────────────────┤
  │                                         │
  ├──────────── DISCONNECT ────────────────▶│   ← clean exit; will is discarded
  │                                         │
```

Memorize this skeleton. When you're staring at a capture in lecture 14, you're
just checking which expected packet is missing or out of order.

---

Previous: [03 — Topics and wildcards](03-topics-and-wildcards.md) ·
Next: [05 — Quality of Service](05-qos.md)
