# 17 — Acknowledgements: confirming delivery vs. confirming outcome

> **You'll be able to:** build a trustworthy command/acknowledgement layer on
> pub/sub — and explain precisely what an ack does and does not tell you.

MQTT is one-way (lecture 04). The moment you send a *command* — "turn the light
off," "restart the player" — you want to know it landed and took effect. The
protocol gives you nothing for that: a publisher never learns whether a subscriber
received, understood, or acted on a message. So you build acknowledgement on top.

This chapter is about doing that *correctly*, because the naïve version is subtly
wrong in ways that bite in production. It's the practical payoff of QoS (05),
sessions (07), retained messages (06), and the patterns lecture (13) — and it's
where the most expensive distributed-systems confusions live.

## The two acknowledgement layers (don't conflate them)

There are **two** completely different "acks" in play, and mixing them up is the
single most common mistake:

```
        application command ack  (your CommandAck message)
        ┌───────────────────────────────────────────────┐
        │                                                 │
   CMS ──PUBLISH cmd──▶ [broker] ──PUBLISH cmd──▶ executor
        ◀──PUBACK──────         ◀──PUBACK──────
            └── QoS 1 transport ack (per hop) ──┘
```

- **The QoS 1 PUBACK (lecture 05)** is a *transport* ack. It means "the broker
  accepted this publish" — or, on the second hop, "the subscriber's MQTT library
  received the packet." It is **per-hop** and says nothing about your application.
- **The application ack** is a message *you* design — the executor publishes a
  `CommandAck` back on a reply topic after it has *done something*.

A PUBACK is not confirmation that the command was executed. It isn't even
confirmation that it reached the executor's application logic — only that the
library got the bytes. **If you treat QoS 1 as "the command worked," you are
wrong.** The application ack is the only thing that carries real meaning, and you
must build it.

> **In Umka:** every command is a `CommandEnvelope { commandId, issuedAt, value }`
> published QoS 1; each executor (Sentinel, Player, modbus-bridge, wol-relay)
> echoes a `CommandAck { commandId, source, result, detail?, timestamp }` on an
> `ack` topic, also QoS 1. The CMS correlates the ack back to the command by
> `commandId` and records the outcome. The two QoS-1 hops just get the bytes
> there and back; the `CommandAck` is what tells the operator anything.

## What "applied" actually means

Here's the uncomfortable truth a good ack design confronts head-on: a result of
`applied` usually means **"the executor received the command and didn't error
while attempting it,"** *not* "the world is now in the desired state." Consider:

- A **Wake-on-LAN** relay sends magic packets and acks `applied` — but it has *no
  way* to know whether the machine woke. The packet is fire-and-forget broadcast
  UDP. "applied" here is the strongest ack physically possible: *packets sent*.
- A **shutdown** command must be acked *before* the machine powers off (you can't
  publish after you've shut down). So `applied` means "I'm about to shut down," not
  "I shut down."
- A handler that doesn't throw isn't proof of effect — a no-op that silently does
  nothing also doesn't throw.

The honest reading of `applied` is **"received and attempted."** That's often
exactly what you need — but design (and dashboards, and on-call intuition) must not
over-trust it. **Genuine outcome confirmation is a separate concern:** to know a
light is *actually off* or a kiosk is *actually playing*, you reconcile against the
device's reported **state** (a retained `status` topic, lecture 06), not the ack.
The ack confirms the *request was honored*; state confirms the *result*. Keep them
distinct.

> **In Umka:** the ack `result` is one of `received | applied | failed |
> unsupported`. `applied` means honored-and-attempted; true "is the kiosk playing?"
> comes from its retained `status`, a different channel. Don't ask the ack a
> question only state can answer.

## The correlation id is also your idempotency key

Every command carries a unique id (`commandId`, a UUID). It does double duty, and
the second duty is the one people forget:

1. **Correlation** — the ack echoes it so the sender can match reply to request
   (the request/response pattern from lecture 13, which MQTT doesn't give you).
2. **Idempotency** — because QoS 1 is *at-least-once* (lecture 05), a command can
   be **delivered more than once** (a lost PUBACK triggers a retransmit; a
   persistent session replays a backlog on reconnect, lecture 07). The id is the
   natural dedup key: an executor that remembers handled ids can recognize a
   repeat and **not act twice**.

This is the elegant part: QoS 1 + an idempotency key gives you exactly-once
*effect* without paying for QoS 2's expensive handshake (lecture 05). You let
delivery be at-least-once, and make the *handler* idempotent on the id.

> **In Umka:** each executor keeps a small TTL'd cache of recently-handled
> `commandId`s and their terminal result. On a duplicate it **re-publishes the
> cached ack** (so the CMS still reconciles) but does **not** re-execute — no
> double restart, no double WoL burst. The id you already needed for correlation
> closes the duplication hole for free.

## Two-phase acks: telling "slow" apart from "dead"

A single terminal ack has a blind spot. The sender starts a timer; if no ack
arrives in N seconds, it declares a timeout. But a timeout conflates two very
different situations:

- The executor **never received** the command (offline, or a silent drop —
  lecture 10).
- The executor **received it and is still working** (a slow operation, or the
  command sat in a broker queue during a brief disconnect and arrived late).

You want to treat these differently — the first is an incident, the second is fine.
The fix is a **two-phase ack**:

```
executor receives & accepts command
        │
        ├──▶ ack  result:'received'      ("I have it, I'm on it")
        │            … does the work …
        └──▶ ack  result:'applied'|'failed'   (terminal outcome)
```

The sender treats `received` as a **liveness/progress signal that resets the
timeout clock**. Now "timeout" means specifically *"no `received` within N
seconds"* → genuinely unreachable. A slow-but-alive executor sends `received`
promptly and buys itself time for the terminal ack. (`received` is also the
natural home for long-running work — an OTA update can say "received," then report
progress out-of-band, then ack `applied`.)

> **In Umka:** executors emit `received` on accept, then the terminal result. The
> CMS records receipt and **resets the command's timeout deadline** on `received`,
> so a command that was queued for a briefly-offline supervisor and applied a
> little late no longer flaps to `timeout` and back. "Timeout" now reliably means
> "we never even heard a receipt."

## Don't execute stale commands

A persistent session (lecture 07) plus an unreliable link means a command can sit
in a broker queue and be **delivered much later** — minutes, hours, a day. For
some commands that's catastrophic: a `power: off` issued this morning, queued while
the machine was unreachable, and delivered tonight would shut down a machine
someone has since deliberately turned on.

The guard is simple and lives in the executor: the command envelope carries
`issuedAt`; if it's older than a freshness TTL, **don't execute** — ack a terminal
failure with a "stale" detail instead. The `received` deadline-reset above protects
*legitimately slow delivery*; the staleness guard drops *genuinely old intent*.

> **In Umka:** executors drop commands whose `issuedAt` is older than a ~2-minute
> TTL, acking `failed` with `detail: "stale: issued …"` rather than acting. A
> day-old queued power-off can no longer surprise a kiosk on reconnect. (MQTT 5's
> message-expiry, lecture 15, can do this at the broker too — but an `issuedAt`
> check needs no v5 and works today.)

## Reconciliation must be monotonic

The receiver of acks (here, the central service) updates a record per command.
Naïve "last write wins" is fragile: acks can arrive duplicated or out of order
(two QoS-1 deliveries; a late ack after you'd already marked a timeout; in a
fan-out, two executors acking the same id). If you blindly overwrite, a stale
`failed` can clobber a real `applied`, or a duplicate can resurrect a closed
command.

Make the state machine **monotonic**:

```
pending ──received──▶ pending (clock reset)
pending ──applied/failed/unsupported──▶ TERMINAL  (sticky)
timeout ──real terminal──▶ TERMINAL   (truth beats the timeout assumption)
TERMINAL ──any later ack──▶ ignore   (log if it conflicts)
```

Rules that matter: a real terminal is **sticky** (first one wins; a conflicting
later terminal is logged, not applied); a `timeout` is a *soft* terminal that a
genuine late ack is allowed to override (the real result beats your assumption);
`received` only advances a still-pending row.

> **In Umka:** the CMS applies exactly this. A duplicate or out-of-order ack can't
> flip a settled command; a late real ack correctly overrides a premature
> `timeout`; a conflicting terminal (the fan-out smell) is logged for
> investigation rather than silently winning.

## The gatekeeper owns the timeout

One more piece MQTT won't give you: **nobody tells the sender that an ack isn't
coming.** Absence is silent. So the component that issued the command must run its
own sweep — "any command still pending past its deadline → mark timeout" — on a
timer. This is the only way a never-answered command becomes visible instead of
sitting `pending` forever. Centralizing command-issuing in one gatekeeper service
(lecture 13) is what makes this timeout (and the audit trail, and the
reconciliation) live in exactly one place.

## Putting it together

```
CMS issues cmd ─┬─ write ActionLog(pending), commandId=UUID
                └─ PUBLISH commands/… {commandId, issuedAt, value}  (QoS1)
                                     │
   executor ─── dedup? ──hit──▶ re-ack cached terminal (no re-exec)
            └── stale? ──yes─▶ ack received, then failed(detail), don't run
            └── fresh ──▶ ack received ─▶ run ─▶ ack applied|failed(detail)
                                     │
   CMS reconciles by commandId (monotonic) ; received resets the deadline
   CMS sweep: still-pending past deadline → timeout (overridable by a late ack)
```

Every arrow is a deliberate choice from this chapter. None of it is given by MQTT —
it's the standard scaffolding you build on pub/sub whenever "fire and forget" isn't
good enough, and "did it actually happen?" needs an answer you can trust.

## Checklist for your own command/ack layer

- [ ] A unique **id** per command, echoed in the ack (correlation **and** dedup).
- [ ] An application **ack message** — never rely on QoS PUBACK for outcome.
- [ ] Be honest about `applied` = *received-and-attempted*; confirm real outcomes
      against device **state**, not the ack.
- [ ] **Idempotent handlers** keyed on the id (QoS 1 *will* deliver twice).
- [ ] **Two-phase** (`received` then terminal) so slow ≠ dead.
- [ ] A **staleness guard** (`issuedAt` TTL) for commands that must not act late.
- [ ] **Monotonic reconciliation** (sticky terminals; timeout overridable).
- [ ] A **timeout sweep** in the issuer — silence is never self-reporting.

## Lab

Simulate the full loop against the lab broker (appendix B). In one terminal be the
executor; in another, the issuer:

```bash
# Terminal 1 — executor: subscribe to commands, ack twice (received, then applied)
mosquitto_sub -h localhost -p 41883 -u kiosk -P "$PW" \
  -t 'umka/kiosks/kiosk-1/commands/+' -v
# (for each command you see, by hand:)
mosquitto_pub -h localhost -p 41883 -u kiosk -P "$PW" -t 'umka/kiosks/kiosk-1/ack' \
  -m '{"commandId":"<id>","source":"player","result":"received","timestamp":"..."}'
mosquitto_pub -h localhost -p 41883 -u kiosk -P "$PW" -t 'umka/kiosks/kiosk-1/ack' \
  -m '{"commandId":"<id>","source":"player","result":"applied","timestamp":"..."}'

# Terminal 2 — issuer: watch the ack channel, then send a command
mosquitto_sub -h localhost -p 41883 -u cms -P "$PW" -t 'umka/kiosks/kiosk-1/ack' -v
mosquitto_pub -h localhost -p 41883 -u cms -P "$PW" \
  -t 'umka/kiosks/kiosk-1/commands/volume' \
  -m '{"commandId":"c-1","issuedAt":"2030-01-01T00:00:00Z","value":50}'
```

Then send the *same* `commandId` twice and convince yourself a correct executor
acts once and re-acks; send one with an old `issuedAt` and watch it be refused.
Doing the ack dance by hand is the fastest way to feel why each piece exists.

---

Previous: [16 — Message storms](16-message-storms.md) ·
Back to the [syllabus](README.md)
