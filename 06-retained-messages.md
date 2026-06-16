# 06 — Retained messages

> **You'll be able to:** use the "last known state" pattern, explain exactly what
> a new subscriber sees, and avoid the stale-retained-message trap that bites
> real fleets.

Retained messages solve one specific problem: **a subscriber that joins late
should not have to wait for the next publish to learn the current state.**

## The problem without retain

Topics have no memory by default. If the Player publishes `status: playing` and
*then* a dashboard subscribes, the dashboard sees nothing until the *next* status
change — which might be minutes away. The dashboard would show "unknown" for a
kiosk that's perfectly fine, just quiet. Polling would fix it, but polling is the
request/response habit we're trying to escape.

## What retain does

Set the **retain flag** on a PUBLISH and the broker stores that message as the
**one** retained message for that exact topic (replacing any previous retained
message there). From then on, **every new subscriber** whose filter matches that
topic receives the retained message immediately after SUBACK — flagged as
retained so they can tell it might be old.

```
1. Player ──PUBLISH(.../status, retain=true, "playing")──▶ broker   [stored]
2. … time passes, no further publishes …
3. dashboard ──SUBSCRIBE(umka/kiosks/+/status)──▶ broker
4. dashboard ◀── PUBLISH(.../status, retained=1, "playing") ── broker  (immediately)
```

Crucial details:

- **One retained message per topic.** Not a log, not a history — the *latest*
  only. A new publish with retain overwrites it.
- Retained is **per exact topic**, but it's delivered to **wildcard** subscribers
  too: subscribing to `umka/kiosks/+/status` gets you the retained message of
  *every* kiosk's status topic that has one.
- Existing subscribers are **not** re-sent the retained message; retain only
  affects *future* subscribers (and reconnecting ones).
- **Clearing a retained message:** publish a **zero-byte payload** with retain set
  to that topic. This deletes the stored value. (An empty payload is the documented
  "delete retained" signal.)

## The "last known state" pattern

Retain turns a topic into a self-describing current-value register. Any client can
subscribe and instantly know the latest, no coordination needed. This is the
canonical use: device state, configuration, online/offline status — anything where
"what is it *right now*" matters more than the stream of changes.

> **In Umka:** two topics are retained, and they're exactly the "current state"
> ones:
>
> - **`umka/kiosks/{slug}/status`** (QoS 0, retain) — the Player's latest state
>   (`playing`/`idle`/etc., current content, volume, locale). When the guide-app
>   or CMS (re)connects and subscribes to `umka/kiosks/+/status`, it immediately
>   gets every kiosk's last status without waiting. The dashboard paints the fleet
>   correctly the instant it loads.
> - **`umka/kiosks/{slug}/system/heartbeat`** (QoS 1, retain) — the Sentinel's
>   supervisor state, *including the online/offline flag*. This one does double
>   duty with the Last Will (lecture 08): the retained value on this topic is
>   either the live "online" heartbeat, a graceful "offline" message, or the LWT
>   "offline" message — whichever was last. A fresh subscriber learns the kiosk's
>   liveness from the retained message alone.
>
> Everything else is **not** retained on purpose — `commands/*`, `ack`,
> `system/crash`, `system/logs`, `heartbeat`. You do *not* want a new subscriber
> replaying an old command or a week-old crash. Events are transient; state is
> retained. That dividing line is the design rule.

## The traps (these are real, learned-in-production)

### Trap 1 — stale retained state looks live

A retained message has **no built-in freshness.** If a kiosk published
`status: playing` and then its machine was unplugged for three days, a dashboard
subscribing today *still* receives `playing` — three days stale — flagged as
retained but otherwise indistinguishable from a fresh value if you ignore the
flag.

**The cure:** put a `timestamp` in every retained payload and have consumers judge
freshness themselves. Never treat a retained value as "now" without checking when
it was produced.

> **In Umka:** every status/heartbeat payload carries an ISO-8601 `timestamp` and
> `uptime` for exactly this reason. The liveness story doesn't rely on the
> retained status being fresh — it relies on the Last Will + the
> graceful/ungraceful `system/heartbeat` distinction (lecture 08) to actively flip
> a kiosk to offline. Retain gives the *last* value; the will gives the *truth
> about the connection*.

### Trap 2 — retained messages accumulate

One retained message per topic, but with `umka/kiosks/{slug}/...` you have many
topics × many kiosks. At fleet scale this is real memory in the broker.

> **In Umka:** mosquitto runs with `persistence false`, so retained messages live
> in RAM and are **discarded on broker restart**. That's a deliberate trade: we
> don't want stale retained state surviving a broker bounce, and clients
> re-publish their state quickly after reconnect anyway. The consequence to
> remember: **after a broker restart, the dashboard is briefly blank** until each
> kiosk re-publishes — that's expected, not a bug.

### Trap 3 — forgetting retain on a "current value" topic

If a topic is genuinely a current-value register and you forget retain, everything
works *while everyone stays connected* and then mysteriously "loses state" after a
reconnect or a new client joins. The symptom is intermittent and timing-dependent,
which makes it nasty to debug. Rule of thumb: **if a late subscriber needs to know
this value, it must be retained.**

## Retained vs. persistent session vs. queued messages

Three different mechanisms people conflate. Keep them straight:

| Mechanism | What it preserves | For whom |
|---|---|---|
| **Retained message** | The *latest* message on a topic | *Any* future subscriber |
| **Persistent session** (`clean:false`) | Subscriptions + queued QoS>0 msgs | *That specific* clientId on reconnect |
| **QoS 1/2 queue** | Undelivered messages for an offline subscriber | *That session* |

Retain is about *topics and future readers*; sessions are about *one client across
a disconnect*. Lecture 07 is entirely about the second column.

## Lab

```bash
# Publish a retained value, then disconnect.
mosquitto_pub -h localhost -p 41883 -u kiosk -P "$PW" -r \
  -t 'umka/kiosks/kiosk-1-1/status' -m '{"state":"playing","timestamp":"..."}'

# Now subscribe AFTER the fact — you still get it immediately:
mosquitto_sub -h localhost -p 41883 -u guide-app -P "$PW" \
  -t 'umka/kiosks/+/status' -v          # ← "playing" arrives at once

# Clear it with an empty retained payload:
mosquitto_pub -h localhost -p 41883 -u kiosk -P "$PW" -r -n \
  -t 'umka/kiosks/kiosk-1-1/status'      # ← -n = null message; retained value deleted
```

Subscribe again after clearing — nothing arrives until the next publish. That
empty-payload-deletes-retain behavior is worth seeing once so it's not surprising
in production.

---

Previous: [05 — Quality of Service](05-qos.md) ·
Next: [07 — Sessions, clientId, reconnection](07-sessions-and-reconnect.md)
