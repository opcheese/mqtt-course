# 07 — Sessions, clientId, and reconnection

> **You'll be able to:** reason about `clean` sessions, predict what survives a
> disconnect, and avoid the duplicate-clientId footgun.

This lecture is where "my message disappeared" mysteries get solved. The key
realization from lecture 02: a **TCP connection** and an **MQTT session** are
different lifetimes. The session is the broker's memory of a client; it can
outlive the socket.

## clientId: the session's name

Every client presents a **clientId** in its CONNECT packet. It is the identity the
broker uses to find "this client's session." Two hard rules:

1. **clientId must be unique across the broker.** If a second client connects with
   a clientId that's already connected, the broker **disconnects the first one**
   (the spec mandates this — newest wins). This is not load-balancing; it's a
   takeover.
2. clientId is how a reconnecting client says "resume *my* session" — so for
   persistent sessions it must be **stable** across reconnects, not random.

> **In Umka (footgun):** look at how clientIds are built and you can read the
> intent:
> ```ts
> // Sentinel — STABLE: tied to machine + install hash, so the SAME session resumes
> clientId: `sentinel-${slug}-${instanceId}`
> // Player — fresh per launch
> clientId: `kiosk-${slug}-${Date.now()}`
> // guide-app — random, ephemeral
> clientId: `guide-app-${Math.random().toString(16).slice(2,10)}`
> ```
> The Sentinel's id is stable on purpose (it wants its persistent session back —
> see below). The guide-app's is random because each browser tab is a throwaway
> reader. **Danger:** if two processes ever share a clientId — e.g. two Sentinels
> accidentally configured with the same slug+instanceId, or a stale Player that
> didn't die racing a new one — they will fight, each kicking the other off in a
> reconnect loop. A kiosk that "flaps" online/offline every few seconds is the
> classic symptom. Always make sure one machine = one clientId per role.

## The clean session flag

CONNECT carries a flag (called *clean session* in MQTT 3.1.1, *clean start* +
session-expiry in MQTT 5) that decides whether the broker keeps state for this
clientId after disconnect.

### `clean: true` — ephemeral session

"Don't remember me." On connect, any prior session for this clientId is discarded
and a fresh one starts. On disconnect, the session and anything queued for it is
thrown away. Subscriptions do **not** survive a reconnect — you must re-subscribe
every time.

- Simple, stateless, no broker memory to leak.
- A message published to your topic *while you're disconnected* is **gone** —
  there's no session to queue it in.
- Right for clients that always have fresh state on reconnect and can tolerate
  missing whatever happened while away.

### `clean: false` — persistent session

"Remember me." The broker keeps this clientId's **subscriptions** and **queues
QoS 1/2 messages** that arrive while the client is disconnected, then delivers
them on reconnect. CONNACK's `sessionPresent` flag tells the client whether the
broker actually had a prior session waiting.

- The broker holds state on your behalf — including a growing queue if you stay
  away too long.
- Messages published while you were offline are **delivered when you return**
  (for QoS > 0, matching your retained subscriptions).
- Right for clients that must not miss commands during a brief outage.

> **In Umka:** this distinction is load-bearing.
>
> - **Sentinel → `clean: false`.** A `power: off` or `app: restart` command
>   published while the Sentinel is briefly disconnected (Wi-Fi blip, update) must
>   **not** be lost. With a persistent session + QoS 1 subscription, the broker
>   queues it and delivers on reconnect. Combined with the stable clientId, the
>   Sentinel reliably resumes its exact session. This is the one client where we
>   pay for persistence.
> - **Player, guide-app, CMS → `clean: true`.** They can afford it because:
>   commands to them are idempotent (replaying is harmless), their live state
>   (`status`, heartbeats) is **retained** so it's fresh on reconnect (lecture 06),
>   and a genuinely missed command gets retried by the operator. Statelessness is
>   simpler and avoids broker-side queue growth across many browser tabs.
>
> Read that as a design pattern: **use `clean:false` only where losing an
> in-flight message is unacceptable and the message isn't otherwise recoverable.**
> Everywhere else, `clean:true` + retained state + idempotency is simpler and just
> as correct.

## What survives a disconnect — the table

| Thing | `clean: true` | `clean: false` |
|---|---|---|
| Subscriptions after reconnect | ❌ re-subscribe | ✅ restored |
| QoS 1/2 messages sent while offline | ❌ lost | ✅ queued & delivered |
| QoS 0 messages sent while offline | ❌ lost | ❌ lost (never queued) |
| Retained messages | ✅ delivered on each new SUBSCRIBE | ⚠️ only on a *new* SUBSCRIBE — not on reconnect alone |
| The will, on ungraceful drop | ✅ fires | ✅ fires |

Two things to notice. **QoS 0 is never queued** regardless of session type (no
ack, nothing to hold). And the retained-message row has a subtlety: retained
delivery is triggered by the **SUBSCRIBE act**, not by reconnecting. A `clean:true`
client re-subscribes on every reconnect, so it gets retained messages each time. A
resumed `clean:false` session keeps its subscriptions server-side and does **not**
re-subscribe — so it is *not* re-sent retained messages on reconnect; it only gets
them if it issues a fresh SUBSCRIBE. Retain is a topic-level mechanism, but it
fires on subscribe, not on connect.

## Reconnection in practice

Real clients drop constantly; libraries reconnect automatically. Two parameters
matter:

- **reconnectPeriod** — how long the client library waits before retrying after a
  drop. Too low and a flapping network becomes a connect storm; too high and
  recovery is sluggish.
- **What you do in the `connect`/`reconnect` handler** — with `clean:true` you
  must **re-subscribe** here, every time, or you'll reconnect and silently receive
  nothing.

> **In Umka:** all clients use `reconnectPeriod: 5000` (5 s) and re-subscribe in
> their connect handler. A common self-inflicted bug class is "the client
> reconnected but stopped receiving" — almost always a missing re-subscribe after
> a `clean:true` reconnect. If a dashboard goes deaf after a network blip, check
> the reconnect handler first.

## A subtle interaction: persistent session + offline too long

A `clean:false` client that stays away for a long time makes the broker queue an
unbounded (or capped, depending on broker config) pile of QoS>0 messages. On
reconnect it gets a flood. For commands this is usually fine (you *want* the
queued power-off), but be aware it exists — a Sentinel offline for a day comes
back to every command issued in that day, in order. If that's undesirable, cap the
queue or use message/session expiry (MQTT 5, lecture 15).

---

Previous: [06 — Retained messages](06-retained-messages.md) ·
Next: [08 — Last Will & Testament](08-last-will-and-testament.md)
