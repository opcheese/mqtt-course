# MQTT, end to end — a course

A working engineer's course on MQTT: what it is, how it actually works under the
hood, what it can and cannot do, and how we use (and misuse) it across Umka.

It is written for two readers:

- **The CTO** who wants a complete, honest mental model — enough to make
  architecture calls, smell bad ideas, and ask the right questions in a review.
- **A future Umka developer** who will publish to a topic, debug a kiosk that
  "went offline," or add a new command — and needs to know why the broker
  silently dropped their message.

Everything generic is portable to any MQTT system. Everything Umka-specific is
flagged in an **In Umka** callout and uses our *real* topics, ports, ACLs, and
code, not invented examples.

## How to read it

Read `01`–`10` in order — they build one mental model, each lecture assuming the
previous. The wire-protocol lecture (`11`) and MQTT 5.0 lecture (`15`) are
**optional deep dives**: skip them on a first pass and come back when you need to
read a packet capture or evaluate a v5 feature. `12`–`14` are the "senior
engineer" lectures — limits, patterns, and operations — and are where most of the
hard-won Umka lessons live.

Each lecture is self-contained markdown. Diagrams are ASCII or Mermaid so they
render in the editor and on GitHub. Code snippets are runnable where it makes
sense; the labs use a local `mosquitto` and `mosquitto_pub`/`mosquitto_sub`.

## Syllabus

| #  | Lecture | What you'll be able to do | Depth |
|----|---------|---------------------------|-------|
| 01 | [Why MQTT exists](01-why-mqtt-exists.md) | Explain pub/sub vs request/response, and when MQTT is the right tool | Concept |
| 02 | [The mental model: clients, broker, messages](02-mental-model.md) | Draw the whole system on a whiteboard correctly | Concept |
| 03 | [Topics and wildcards](03-topics-and-wildcards.md) | Design a topic taxonomy; read our `umka/…` and `museum/…` trees | Concept + Umka |
| 04 | [Publish / subscribe mechanics](04-pub-sub-mechanics.md) | Trace a message from publisher to N subscribers | Concept |
| 05 | [Quality of Service (QoS 0/1/2)](05-qos.md) | Choose a QoS per topic and explain the delivery guarantee | Concept + wire |
| 06 | [Retained messages](06-retained-messages.md) | Use the "last known state" pattern; avoid the stale-retain trap | Concept + Umka |
| 07 | [Sessions, clientId, reconnection](07-sessions-and-reconnect.md) | Reason about `clean` sessions and what survives a disconnect | Concept + Umka |
| 08 | [Last Will & Testament](08-last-will-and-testament.md) | Detect a crashed client; distinguish graceful from ungraceful exit | Concept + Umka |
| 09 | [Keepalive and the connection lifecycle](09-keepalive-lifecycle.md) | Tune keepalive; understand why a client looks alive when it isn't | Concept + wire |
| 10 | [Security: auth, ACLs, and the silent drop](10-security-and-acls.md) | Write an ACL; debug the "publish succeeded but nothing arrived" bug | Concept + Umka |
| 11 | [The wire protocol, byte by byte](11-wire-protocol-deep-dive.md) | Read a packet capture; understand CONNECT/PUBLISH/SUBACK | **Deep dive** |
| 12 | [What MQTT cannot do](12-limits-and-anti-patterns.md) | Recognize anti-patterns; know when *not* to reach for MQTT | Concept |
| 13 | [Patterns and architecture](13-patterns-and-architecture.md) | Build request/response, command/ack, and gatekeeper patterns on pub/sub | Concept + Umka |
| 14 | [Operating and debugging MQTT](14-operating-and-debugging.md) | Debug a live broker with `mosquitto_sub`, `$SYS`, and Wireshark | Practical + Umka |
| 15 | [MQTT 5.0 and why we mostly don't use it](15-mqtt-5.md) | Decide whether a v5 feature earns its complexity | **Deep dive** |
| 16 | [Message storms: accumulation, floods, fragile downstreams](16-message-storms.md) | Spot every storm vector; protect a device that dies under load | Concept + Umka |
| 17 | [Acknowledgements: delivery vs. outcome](17-acknowledgements.md) | Build a trustworthy command/ack layer; know what an ack really proves | Concept + Umka |

Lecture 16 reads as a practical companion to 12–14 — the payoff of understanding
sessions (07), retain (06), and QoS (05) is recognizing how each turns into a
flood. It's numbered last so the existing lectures keep their numbers.

Appendix: [Labs setup](appendix-b-labs-setup.md) — a self-contained local
mosquitto for the hands-on exercises.

## The Umka system in one paragraph (so the examples make sense)

A central **CMS** (Payload) and a browser **guide-app** dashboard control a fleet
of museum **kiosks**. Each kiosk machine runs a **Sentinel** (supervisor process)
and a **Player** (Electron app showing content). A **mosquitto** broker sits in
the middle. Operators never publish directly: the guide-app calls REST on the
CMS, and the CMS publishes the MQTT command. Kiosks publish status/heartbeats
back. A **modbus-bridge** exposes museum IoT (lights) on the same broker. Native
MQTT is on `41883` (servers), WebSocket on `49001` (browsers). The wire contract
lives in the `@umka/protocol` package. Keep this picture in your head — almost
every lecture points back to it.
