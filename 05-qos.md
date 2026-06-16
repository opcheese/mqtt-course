# 05 — Quality of Service (QoS 0, 1, 2)

> **You'll be able to:** choose a QoS per topic, explain the exact delivery
> guarantee each gives, and avoid the classic "QoS 2 = exactly-once business
> logic" mistake.

QoS is the single most misunderstood feature of MQTT. It is a **delivery
guarantee between one client and the broker on a single hop** — nothing more. It
is not end-to-end, and it is not idempotency. Get that framing right and the three
levels are simple.

## The three levels

### QoS 0 — "at most once" (fire and forget)

The sender transmits one PUBLISH and forgets it. No acknowledgment, no retry. If
the network drops it or the receiver is briefly gone, it's lost — silently.

```
sender ──PUBLISH(qos0)──▶ receiver        (that's the whole handshake)
```

- Cheapest: one packet, no broker bookkeeping.
- Lossy: tolerates loss by design.
- Use for: high-frequency telemetry where the *next* message supersedes this one,
  so a dropped one doesn't matter.

### QoS 1 — "at least once" (acknowledged, may duplicate)

The sender stores the message and transmits PUBLISH. The receiver replies with
**PUBACK**. If the sender doesn't see a PUBACK within a timeout, it **re-sends**
with the DUP flag set. The receiver may therefore get the message **more than
once** (e.g., the original arrived but its PUBACK was lost, so a retransmit comes
too).

```
sender ──PUBLISH(qos1, id=7)──▶ receiver
sender ◀──────── PUBACK(id=7) ── receiver        (if lost → sender resends id=7)
```

- Guarantees delivery (eventually), at the cost of possible duplicates.
- The receiver **must be idempotent** or dedupe on its own.
- Use for: commands and events that must not be lost.

### QoS 2 — "exactly once" (four-packet handshake)

A two-phase handshake ensures the message is delivered to the receiver exactly
once, never duplicated:

```
sender ──PUBLISH(qos2, id=9)──▶ receiver
sender ◀──────── PUBREC(id=9) ── receiver     (received, remember it)
sender ──PUBREL(id=9)─────────▶ receiver     (release it)
sender ◀──────── PUBCOMP(id=9) ─ receiver     (done, forget id 9)
```

- Strongest, slowest, most state. Four packets and stored packet-ids on both ends.
- Guarantees no duplicate *delivery* of that PUBLISH on that hop.
- Use for: the rare case where a duplicate is genuinely unacceptable *and* you
  can't dedupe at the application layer.

## The two things everyone gets wrong

**1. QoS is per hop, not end to end.** Publisher→broker and broker→subscriber are
*separate* QoS contracts. A message published at QoS 2 to the broker is delivered
to each subscriber at `min(publishQoS, subscriptionQoS)`. If a subscriber
subscribed at QoS 0, it gets at-most-once delivery *even though the publish was
QoS 2*. There is no such thing as "exactly once from device A to device B" in a
single MQTT hop-pair — only "exactly once from A to broker" and "≤ that from
broker to B."

**2. QoS 2 is not application idempotency.** QoS 2 prevents the broker from
delivering the same PUBLISH packet twice. It does **not** prevent your application
from *sending* the same logical command twice (e.g., an operator double-clicks, or
your code publishes in a retried HTTP handler). For real "this action happens once"
guarantees you need an application-level idempotency key — which is exactly what
Umka's `commandId` is (lecture 13). QoS is plumbing; idempotency is your job.

## Choosing a QoS: the decision

| Question | Answer → QoS |
|---|---|
| Will the next message make this one obsolete anyway? | **0** |
| Must it arrive, and can the receiver tolerate a duplicate? | **1** |
| Must it arrive exactly once *and* you cannot dedupe in the app? | **2** (rare) |

In practice, well-designed systems use **0 and 1** almost exclusively, and make
their handlers idempotent so QoS 1's duplicates are harmless. QoS 2's cost is
rarely worth it when a `commandId` dedupe gets you the same end result more
cheaply.

> **In Umka:** we use only QoS 0 and QoS 1 — no QoS 2 anywhere. The split is
> deliberate and worth memorizing:
>
> | Topic | QoS | Why |
> |---|---|---|
> | `heartbeat` (Player liveness) | **0** | A missed ping is fine; another comes in 10 s. The *next* heartbeat supersedes this one. |
> | `status` | **0** | Latest-state snapshot; also retained. A lost update is corrected by the next state change + retain. |
> | `system/heartbeat` (Sentinel) | **1** | Supervisor state carries circuit-breaker/crash info we don't want to lose; also retained. |
> | `commands/*` | **1** | A command must not be silently dropped. Handlers tolerate duplicates because commands are idempotent (set volume = 70 twice = same result). |
> | `system/crash`, `system/logs`, `update-status` | **1** | Events we must not lose; not retained. |
> | `ack` (CommandAck) | **1** | The correlation reply must arrive or the CMS marks the command `timeout`. |
>
> The published QoS in code, e.g. `prototype/player/src/services/mqtt.ts`:
> ```ts
> client.publish(topics.status(slug),  JSON.stringify(full), { qos: 0, retain: true })
> client.publish(topics.ack(slug),     JSON.stringify(ack),  { qos: 1 })
> ```
> And subscriptions request QoS 1 for commands:
> ```ts
> client.subscribe(topic, { qos: 1 }, cb)
> ```
> Because commands are QoS 1 *and* the Sentinel uses a persistent session
> (lecture 07), a `power: off` published while the Sentinel is briefly offline is
> **queued by the broker and delivered on reconnect** — it is not lost. That is the
> whole reason power commands aren't QoS 0.

## Why duplicates are usually fine (the idempotency mindset)

QoS 1 says "at least once," so plan for twice. The cure is not QoS 2 — it's
designing handlers so a repeat is a no-op:

- "Set volume to 70" applied twice → still 70. Idempotent.
- "Restart the app" applied twice in quick succession → guard with a debounce or a
  `commandId` you've already seen.
- "Increment counter" → **not** idempotent; never do this over QoS 1 without a
  dedupe key.

> **In Umka:** `commandId` (a UUID in every command envelope since protocol
> 1.6.0 / Epic M-9) is the dedupe key. Even if QoS 1 delivers a command twice, an
> executor that tracks seen `commandId`s applies it once. This is how we get
> exactly-once *effect* without paying for QoS 2.

## Lab

Watch QoS 1 retransmit. Subscribe at QoS 1, publish at QoS 1, then kill the
subscriber mid-handshake (or use a broker with logging) and observe the DUP flag
on redelivery. The cleaner demonstration is the persistent-session one in
lecture 07: publish a QoS 1 command while a `clean:false` subscriber is
disconnected, reconnect it, watch the message arrive late but intact.

---

Previous: [04 — Publish / subscribe mechanics](04-pub-sub-mechanics.md) ·
Next: [06 — Retained messages](06-retained-messages.md)
