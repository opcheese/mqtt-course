# 13 — Patterns and architecture

> **You'll be able to:** build the patterns MQTT *doesn't* give you for free —
> request/response, command/ack, and a centralized gatekeeper — and recognize
> them in Umka's design.

Lecture 12 listed what MQTT can't do. This lecture shows the well-worn patterns
that *layer* the missing capabilities on top of pub/sub. None are exotic; all are
in Umka's codebase. Learn them as named, reusable shapes.

## Pattern 1 — request/response over pub/sub (correlation + reply topic)

MQTT is one-way, but you can simulate a call/reply:

1. The requester publishes a request that includes a **correlation id** and the
   **topic to reply on**.
2. The responder does the work and publishes the result to that reply topic,
   echoing the correlation id.
3. The requester, subscribed to the reply topic, matches the id to its pending
   request — and runs its **own timeout** in case no reply ever comes.

```
requester ──PUB request{corrId, replyTo}──▶ [broker] ──▶ responder
requester ◀──PUB reply{corrId, result} ──── [broker] ◀── responder
   └─ match corrId → resolve; or fire timeout if none arrives
```

The two things MQTT forces you to own: **the correlation id** (the protocol won't
link request and reply) and **the timeout** (nobody tells you a reply isn't
coming). MQTT 5 has a dedicated `Response Topic` + `Correlation Data` property to
formalize this (lecture 15); in 3.1.1 you put them in your payload.

## Pattern 2 — command / ack (fire-and-confirm)

A specialization of pattern 1 for "do this thing, tell me you did it." This is the
backbone of Umka's control plane. This section is the *shape* of it; lecture 17 is
the deep dive — what an ack actually proves, two-phase acks, idempotency, staleness
guards, and monotonic reconciliation.

> **In Umka:** since protocol 1.6.0 / Epic M-9 (#248), **every** command travels
> in an envelope and every executor echoes an ack:
>
> ```ts
> // Command envelope (CMS → executor, on commands/*)
> CommandEnvelope<T> = { commandId: string /*uuid*/, issuedAt: string /*iso*/, value: T }
>
> // Ack (executor → CMS, on .../ack)
> CommandAck = {
>   commandId: string,                 // ← correlates back to the command
>   source: 'sentinel'|'player'|'modbus-bridge'|'wol-relay',
>   result: 'received'|'applied'|'failed'|'unsupported',
>   detail?: string,
>   timestamp: string,
> }
> ```
>
> The flow, end to end:
>
> ```
> guide-app ──REST──▶ CMS ──PUB commands/power {commandId:X, value:"off"}──▶ Sentinel
>                      │                                                         │ executes
>      DB: ActionLog ◀─┤◀────────── PUB ack {commandId:X, result:"applied"} ─────┘
>      deviceResult    │
>                      └─ monitorTick (every 10s): any pending row older than
>                         ACK_TIMEOUT (30s)?  → mark deviceResult:'timeout'
> ```
>
> Every piece of pattern 1 is here: `commandId` is the correlation id, the `ack`
> topic is the reply channel, and the CMS's `monitorTick` is the **self-implemented
> timeout** — because MQTT will never tell the CMS "the kiosk never answered." The
> ack also doubles as Umka's cure for the silent-failure limit (lecture 12): a
> command that was silently ACL-dropped or hit a dead kiosk surfaces as a `timeout`
> in the ActionLog, instead of vanishing. The ack is how you *know*.

Why QoS 1 + idempotency, not QoS 2, makes this exactly-once in effect: the command
is QoS 1 (won't be lost), the executor dedupes on `commandId` (won't apply twice),
and the ack closes the loop (the CMS knows the outcome). That trio replaces QoS 2
with cheaper, observable machinery (lecture 05).

## Pattern 3 — the gatekeeper (centralized publish authority)

Rather than let every UI client publish commands directly, route all writes
through **one trusted service** that authenticates the human, authorizes the
action, writes an audit record, and *then* publishes to MQTT.

> **In Umka:** the guide-app **never publishes commands** to MQTT. It subscribes
> read-only (status, heartbeats, IoT) for live display, but every *action* goes
> **REST → CMS → MQTT**. The ACL enforces this: the `guide-app` role's command
> write grant exists, but the architecture funnels operator actions through the CMS
> so that:
>
> - the human is authenticated by the CMS (MQTT only knows the coarse `guide-app`
>   role — lecture 10),
> - the action is written to `ActionLog` *before* it hits the wire (audit + the
>   ack-timeout machinery above),
> - museumId / slug resolution and validation happen in one place.
>
> This is least-privilege at the architecture level, complementing the ACL's
> least-privilege at the topic level. The pattern generalizes: **when you need
> auth, audit, or validation on commands, put a gatekeeper service between the UI
> and the broker** rather than scattering publish rights across clients.

## Pattern 4 — telemetry ingestion (broker → database)

The mirror of the gatekeeper. One consumer subscribes to the firehose of telemetry
and persists it, turning ephemeral MQTT state into queryable history (closing
lecture 12's "no database" limit).

> **In Umka:** the CMS subscribes to `umka/kiosks/+/status`,
> `+/heartbeat`, `+/system/heartbeat`, `+/system/crash`, `+/system/logs`,
> `+/update-status`, `+/ack`, and `museum/+/iot/+/status|ack`, and writes them into
> Payload collections. The guide-app then reads *current* state live from MQTT
> (fast, decoupled) while the CMS holds *history* in the DB (queryable). Two
> consumers of the same stream, two different jobs — a clean separation worth
> copying.

## Pattern 5 — the protocol bridge

Devices that don't speak MQTT get a small adapter that translates their native
protocol to/from MQTT topics, making them first-class citizens of the pub/sub
fabric.

> **In Umka:** the **modbus-bridge** (Python `paho`) speaks Modbus to physical
> light controllers and MQTT to the broker: it publishes device state to
> `museum/{museumId}/iot/{deviceId}/status` (retained) and subscribes to
> `.../command`, acking on `.../ack` — the *same* command/ack pattern as kiosks. A
> `light-simulator` plays the same role in dev with no hardware. Because the bridge
> normalizes everything to the standard topic + envelope shape, the CMS and
> dashboard treat a light exactly like any other commandable device. The lesson:
> **a bridge lets you extend an MQTT system to non-MQTT hardware without the rest
> of the system knowing the difference.**

## Pattern 6 — sequence numbers for ordered intent

When order matters but MQTT won't guarantee it across topics/redeliveries, carry a
monotonic counter and let the receiver discard stale messages (lecture 04/12).

> **In Umka:** player seek uses `seekRequest{position, seq}`. The Player keeps the
> highest `seq` it has applied and ignores any seek with a lower one — so an
> out-of-order or duplicated (QoS 1!) seek can't rewind playback. This is the
> general antidote to "MQTT delivered my messages out of order / twice": **make the
> latest-wins decision explicit in the payload.**

## Putting it together — the Umka control plane as patterns

```
            ┌──────────────┐  read-only telemetry (live)
            │  guide-app   │◀───────────────────────────────┐
            └──────┬───────┘                                 │
                   │ REST (gatekeeper)                       │
                   ▼                                         │
            ┌──────────────┐  command/ack (corr id+timeout)  │
            │     CMS      │──────────┐         ┌────────────┴────────┐
            │ (gatekeeper +│          ▼         │       BROKER        │
            │  ingestion)  │◀── ack ──┤         │     (mosquitto)     │
            └──────┬───────┘          │         └──────┬──────┬───────┘
                   │ persist                  status/  │      │ commands/*
                   ▼                          heartbeat│      ▼
            ┌──────────────┐                           │  ┌─────────────┐
            │  Payload DB  │                           └──│ Sentinel/   │
            │  (history)   │                              │ Player /    │
            └──────────────┘                              │ modbus-brdg │
                                                          └─────────────┘
```

Every arrow is one of the patterns above. Once you see the system as *patterns
layered on pub/sub* rather than raw MQTT, both the design and its rationale become
obvious — and you can apply the same shapes to the next system you build.

---

Previous: [12 — What MQTT cannot do](12-limits-and-anti-patterns.md) ·
Next: [14 — Operating and debugging MQTT](14-operating-and-debugging.md)
