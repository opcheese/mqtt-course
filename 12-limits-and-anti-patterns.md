# 12 — What MQTT cannot do (limits and anti-patterns)

> **You'll be able to:** recognize when a problem is being forced onto MQTT, and
> name the limit you're hitting so you can choose a better tool or pattern.

This is the most important lecture for a CTO. MQTT is excellent at one thing —
moving small messages between decoupled parties over flaky links — and people keep
trying to make it be a database, an RPC framework, a file transfer, and a workflow
engine. Each of those is an anti-pattern with a predictable failure mode. Knowing
the limits is what lets you push back in a design review.

## Limit 1 — MQTT is not a database

There is **no query**. You cannot ask the broker "what was kiosk-1-1's status an
hour ago" or "list all online kiosks." The broker holds at most **one retained
message per topic** (lecture 06) and whatever's transiently queued for sessions —
that's the entire memory. No history, no aggregation, no joins, no filtering on
payload contents.

- **Anti-pattern:** treating retained messages as a key-value store you read back
  on demand by subscribing/unsubscribing in a loop.
- **What to do instead:** if you need history or queries, have a consumer
  **subscribe and write to a real database.** That's precisely the CMS's job in
  Umka — it ingests every status/heartbeat/ack and persists it to Payload
  collections, which *are* queryable. MQTT is the transport; the database is the
  memory.

## Limit 2 — no request/response, no correlation, built in

Pub/sub is one-way by construction. There's no "call and wait for the reply"
primitive, no built-in correlation between a message and its answer. A publisher
doesn't even learn whether anyone received its message (QoS acks come from the
*broker*, not the end subscriber — lecture 05).

- **Anti-pattern:** publishing a "request" and blocking, expecting the protocol to
  hand you a correlated response.
- **What to do instead:** build request/response *on top* of pub/sub with a
  **correlation id** and a **reply topic** — and accept that you must implement the
  timeout yourself. Lecture 13 shows the full pattern; Umka's `commandId` + `ack`
  topics + 30 s CMS timeout *is* this pattern. The point here is that MQTT gives
  you none of it for free.

## Limit 3 — delivery guarantees are per-hop, not end-to-end

Re-stating lecture 05 as a *limit* because it's so often assumed away: QoS is a
contract between **one client and the broker**. "Exactly once from device to
device" does not exist. End-to-end exactly-once *effect* is **your** job, via
idempotency keys.

- **Anti-pattern:** "we set QoS 2 so the command can't run twice." False. QoS 2
  prevents duplicate *packet delivery on a hop*, not duplicate *actions*.
- **What to do instead:** make handlers idempotent and dedupe on an application id.
  (Umka: `commandId`.)

## Limit 4 — no ordering across topics

Order is preserved per topic per subscriber, and nothing more (lecture 04). Two
related commands on two topics can be processed in either order.

- **Anti-pattern:** splitting a state machine across topics and assuming the
  subscriber sees transitions in order.
- **What to do instead:** keep an ordered concern on **one** topic, or carry an
  explicit **sequence number** in the payload and discard stale ones. (Umka:
  `seekRequest{position, seq}` for player seek.)

## Limit 5 — big payloads are a bad fit

Yes, the spec allows up to 256 MB. No, you should not. The broker **buffers the
whole payload in memory** and **fans it out** to every subscriber. A 50 MB video
to ten subscribers is 500 MB of broker egress and a memory spike, blocking other
traffic.

- **Anti-pattern:** shipping media, firmware, or large blobs over MQTT.
- **What to do instead:** publish a small message containing a **URL / id**, and
  let receivers fetch the blob over HTTP. Umka does exactly this — the Player gets
  a JSON content descriptor over MQTT and downloads media over HTTP. MQTT carries
  the *pointer*, never the *payload*.

## Limit 6 — no schema, no validation

Payloads are opaque bytes (lecture 02). The broker will happily route
`"banana"` to a topic expecting a command envelope. Nothing validates anything
unless *you* do, at the edges.

- **Anti-pattern:** assuming "the topic is for status, so the payload is a valid
  status." A buggy or old client can publish garbage.
- **What to do instead:** validate on **ingest**, at every subscriber. Umka's
  `@umka/protocol` exposes `parseWirePayload(...)` functions; consumers parse and
  reject malformed messages rather than trusting them. The wire contract is enforced
  in code, not by the broker.

> **In Umka (a real instance of this):** when Epic M-9 introduced the command
> *envelope* (`{commandId, issuedAt, value}`), older clients still publishing bare
> strings (`"stop"`) started failing validation at the subscriber's
> `parseWirePayload`. The broker didn't care — it routed both — but the schema
> change was only safe because validation lives at ingest. Also note the flip side:
> `commands/app` deliberately accepts *two* shapes (a JSON object for the Player, a
> bare string for the Sentinel), so a `JSON.parse()` on the bare-string path throws
> a benign, *expected* `[MQTT] Failed to parse message` every time an operator hits
> "restart." Without a schema, "expected parse failures" become a thing you have to
> document so they don't look like bugs.

## Limit 7 — silent failures everywhere

This is the cultural limit, summarizing lectures 05/10: a huge fraction of MQTT
failure modes produce **no error at the originator** — silent ACL drops, topic
typos routing nowhere, QoS 0 loss, a clientId collision dropping a subscriber.

- **Anti-pattern:** trusting that `publish()` returning success means "it was
  delivered and processed."
- **What to do instead:** design for **observability** — correlation ids and acks
  so you *know* something landed (lecture 13), and debug by **observing at the
  broker**, never by trusting the publisher (lecture 14).

## Limit 8 — the broker is a single point of failure (and trust)

Every message flows through the broker. If it's down, the system is mute. If it's
compromised, everything is exposed. MQTT clustering/bridging exists but adds real
operational complexity; a single mosquitto is simple but central.

- **Anti-pattern:** assuming MQTT is "distributed" and therefore resilient. The
  *clients* are decoupled; the *broker* is very much centralized.
- **What to do instead:** size and monitor the broker as the critical
  infrastructure it is; decide consciously whether you need HA (bridging,
  clustered brokers like EMQX/HiveMQ) or can tolerate broker-down windows. Umka
  runs a single mosquitto with `restart: unless-stopped` and accepts brief
  broker-down windows — a deliberate simplicity choice for a venue-scale fleet, not
  an oversight.

## The summary table — reach for X instead

| You want… | MQTT gives you | Reach for |
|---|---|---|
| History / queries | one retained value per topic | a database (fed by an MQTT consumer) |
| Request → correlated reply | one-way pub/sub | correlation-id pattern (lec. 13) or HTTP/RPC |
| Exactly-once *action* | per-hop delivery QoS | app idempotency key |
| Cross-topic ordering | per-topic ordering only | sequence numbers in payload |
| Large file transfer | in-memory fan-out | a URL over MQTT + HTTP fetch |
| Schema / validation | opaque bytes | validate at ingest (e.g. `@umka/protocol`) |
| Delivery proof to the app | broker-side acks only | end-to-end ack message |
| High availability | one central broker | broker clustering/bridging (weigh the cost) |

If a design pushes a problem from the right column onto MQTT, that's your cue to
ask "should this be MQTT at all?" — often the answer is "MQTT for the live-state
part, something else for the rest," which is exactly how Umka is built.

---

Previous: [11 — The wire protocol deep dive](11-wire-protocol-deep-dive.md) ·
Next: [13 — Patterns and architecture](13-patterns-and-architecture.md)
