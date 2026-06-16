# 02 — The mental model: clients, broker, messages

> **You'll be able to:** draw the whole MQTT system correctly on a whiteboard and
> name every moving part precisely.

If you get the vocabulary exactly right now, the rest of the course is mostly
detail. Sloppy mental models ("a topic is like a queue", "subscribing downloads
messages") cause real bugs later.

## The cast of characters

```
   ┌────────────┐         ┌─────────────────────┐         ┌────────────┐
   │  CLIENT A  │         │       BROKER        │         │  CLIENT B  │
   │ publisher  │─PUBLISH▶│  - sessions         │─PUBLISH▶│ subscriber │
   │            │         │  - subscription tbl │         │            │
   │ (any TCP/  │◀SUBACK──│  - retained store   │──SUBACK▶│            │
   │  WS conn)  │         │  - message router   │         │            │
   └────────────┘         └─────────────────────┘         └────────────┘
```

**Client.** Any program with an MQTT library that opens a connection to the
broker. A client is *not* "a publisher" or "a subscriber" — those are *roles* a
client plays per message. The same connection can publish to some topics and
subscribe to others. There is no such thing as a "server client" in MQTT; even
the CMS is just a client of the broker.

> **In Umka:** the clients are the Player (`mqtt.js`, Electron), Sentinel
> (`mqtt.js`, Node), guide-app (`mqtt.js` over WebSocket), CMS (`mqtt.js`, Node),
> modbus-bridge (`paho-mqtt`, Python), and wol-relay (`mqtt.js`, Node). Six client
> *types*, many client *instances* (one Sentinel + one Player per kiosk machine).
> Each one is "just a client" to mosquitto.

**Broker.** The one server. Covered in lecture 01 — accepts connections, tracks
subscriptions, routes, enforces guarantees. Holds no business logic.

**Message (PUBLISH packet).** The unit of communication. Its important fields:

- **Topic** — a UTF-8 string like `umka/kiosks/kiosk-1-1/status`. The routing
  key. (Lecture 03.)
- **Payload** — an opaque byte array. The broker never parses it. For us it's
  almost always a JSON string, but MQTT does not know or care.
- **QoS** — 0, 1, or 2: the delivery guarantee. (Lecture 05.)
- **Retain flag** — should the broker keep this as the topic's "last value"?
  (Lecture 06.)
- **Packet identifier, dup flag** — plumbing for QoS 1/2 (lecture 05/11).

**Topic.** A hierarchical name, *not* a queue and *not* a thing you create. You
do not "declare" a topic; it exists the instant someone publishes to it and stops
existing when no retained message and no subscription reference it. This trips up
people coming from RabbitMQ/Kafka, where queues/partitions are durable objects
you provision. (Lecture 03.)

**Subscription.** A standing request from a client to the broker: "send me
everything matching this topic filter." It lives in the broker's subscription
table for as long as the session does. Subscribing does **not** fetch anything by
itself (except a retained message, if present) — it changes future routing.

**Session.** The broker's per-client memory: its subscriptions and, if QoS > 0,
queued messages. A session can outlive the TCP connection (lecture 07). Identified
by **clientId**.

## What a "connection" is, physically

MQTT runs over a reliable, ordered byte stream — almost always **TCP**, or
**WebSocket** (which is TCP underneath) when the client is a browser. MQTT does
not reinvent reliable transport; it assumes TCP gives it in-order bytes and builds
its packet framing on top.

This matters: a *TCP connection* and an *MQTT session* are different things. TCP
can drop while the broker still holds your session and queues messages for you.
Conflating the two is the root of most "why didn't my client get the message"
confusion (lecture 07).

> **In Umka:** servers speak MQTT over plain TCP to `mosquitto:1883`
> (container-internal) / `:41883` (host). The guide-app runs in a browser, which
> cannot open raw TCP sockets, so it speaks **MQTT over WebSocket** to `:9001` /
> `:49001`. Identical protocol, different transport. This is why a browser can be a
> first-class MQTT client at all.

## The lifecycle of one message, start to finish

Trace a single status update so the parts click together:

1. The Player's state changes to `playing`. It serializes a JSON payload.
2. The Player (client) sends a **PUBLISH** packet to the broker: topic
   `umka/kiosks/kiosk-1-1/status`, QoS 0, retain `true`, payload `{…}`.
3. The broker receives it. Because retain is `true`, it **stores** this payload as
   the last-known value for that exact topic, replacing any previous one.
4. The broker scans its **subscription table** for filters matching the topic.
   The CMS subscribed to `umka/kiosks/+/status` and the guide-app to the same —
   both match.
5. The broker sends a PUBLISH packet to each matching subscriber's connection.
6. Later, a *new* dashboard subscribes to `umka/kiosks/+/status`. Because a
   retained message exists, the broker immediately delivers it — the dashboard
   shows the kiosk's state without waiting for the next publish.

Notice what the publisher never learned: who received it, whether anyone did, or
when. That ignorance is the feature.

## A mental model checklist

You understand the model if you can answer these without hedging:

- *Is a topic a queue?* No. It's a routing label on each message; nothing is
  stored at a topic except at most one retained message.
- *Does subscribing download past messages?* No (except one retained message).
  You only receive messages published *after* you subscribe — unless the session
  was holding queued QoS>0 messages from before a reconnect.
- *Can two clients share a clientId?* They can try, but the broker kicks the older
  one off — clientId is meant to be unique. (Lecture 07 — this is a real Umka
  footgun.)
- *Who guarantees ordering?* The broker preserves order **per topic, per
  subscriber connection**. There's no global order across topics.
- *Does the broker understand my JSON?* Never. Payloads are opaque bytes.

---

Previous: [01 — Why MQTT exists](01-why-mqtt-exists.md) ·
Next: [03 — Topics and wildcards](03-topics-and-wildcards.md)
