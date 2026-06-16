# 08 — Last Will & Testament (LWT)

> **You'll be able to:** detect a crashed client automatically, and distinguish a
> graceful shutdown from an ungraceful death — the exact mechanism Umka uses to
> mark a kiosk offline.

The Last Will is MQTT's answer to a deceptively hard question: *how does anyone
find out a client died, when a dead client by definition can't tell you?*

## The problem

A subscriber goes silent. Did it gracefully leave, crash, lose power, or just go
quiet because nothing changed? Over plain pub/sub you can't tell — absence of
messages is ambiguous. Polling the client doesn't work; it's gone. You need the
**broker** — the one party still alive and watching the connection — to announce
the death on the client's behalf.

## How the will works

A client registers a **will message** in its CONNECT packet: a topic, payload,
QoS, and retain flag, set aside by the broker. The deal is:

> If this client disconnects **ungracefully** — TCP drops, keepalive expires, the
> machine dies — the broker **publishes the will** to the specified topic, as if
> the client had sent it. If the client disconnects **gracefully** (sends a
> DISCONNECT packet), the broker **discards the will** silently.

```
CONNECT(will: topic=.../system/heartbeat, payload={status:offline}, retain=true)
   │
   ├─ client crashes / cable pulled / keepalive times out
   │        └─▶ broker PUBLISHes the will → subscribers learn "offline"
   │
   └─ client sends DISCONNECT (clean exit)
            └─▶ broker DISCARDS the will → no message
```

That last line is the whole trick: **graceful exit = no will fired.** Which means
"the will fired" is a reliable signal for "this client died unexpectedly."

## When exactly does the will fire?

The broker fires the will on any **ungraceful** disconnect:

- TCP connection closed without a preceding DISCONNECT packet.
- **Keepalive timeout** — the client missed its ping window (lecture 09), so the
  broker declares it dead and fires the will. This is how a yanked power cord gets
  detected even though no FIN packet ever arrives.
- Protocol error / broker-initiated disconnect.

It does **not** fire when the client sends a proper DISCONNECT. In MQTT 5 you can
even attach a *delay* to the will or fire it on a clean disconnect, but in 3.1.1
(what Umka uses) it's strictly the binary above.

## The graceful-vs-crashed problem, and Umka's solution

Here's the subtlety that makes a real system robust. The will tells you a client
died *unexpectedly*. But often you also want to record a *deliberate* shutdown as
offline — and you want consumers to tell the two apart (a planned power-down is
not an incident; a crash is). The will alone can't do this, because on a graceful
exit it doesn't fire at all.

The pattern — and Umka implements it precisely — is to combine **the will** with
a **graceful offline publish on the same topic**:

> **In Umka:** the Sentinel (and Player) register their will on
> `umka/kiosks/{slug}/system/heartbeat`, retained, QoS 1:
>
> ```ts
> // sentinel/src/mqtt.ts — registered in CONNECT
> will: {
>   topic: topics.systemHeartbeat(slug),
>   payload: JSON.stringify({ kioskId: slug, instanceId, status: "offline",
>                             connectedAt: new Date().toISOString() }),
>   retain: true,
>   qos: 1,
> }
> ```
>
> And on a *clean* shutdown, before calling `client.endAsync()`, it publishes a
> graceful offline to the **same** topic with a distinguishing `graceful: true`:
>
> ```ts
> // On clean MQTT DISCONNECT the broker SUPPRESSES the will, so the retained
> // message on system/heartbeat will be THIS graceful payload — not the will.
> // On unexpected drop the broker fires the will (no graceful flag), so consumers
> // can distinguish the two cases purely by the `graceful` field.
> await client.publishAsync(topics.systemHeartbeat(slug),
>   JSON.stringify({ kioskId: slug, timestamp: ..., status: "offline", graceful: true }),
>   { qos: 1, retain: true })
> ```
>
> So the retained value on `system/heartbeat` is always one of three things, and
> the CMS reads it unambiguously:
>
> | Retained value on `system/heartbeat` | Means |
> |---|---|
> | live heartbeat, `status: online` | kiosk up and supervised |
> | `status: offline`, **`graceful: true`** | planned shutdown — not an incident |
> | `status: offline`, **no `graceful` flag** (the will) | crash / power loss — investigate |
>
> The CMS maps this in `prototype/cms/src/lib/mqtt.ts`: it parses the offline
> payload and sets `gracefulOffline: offline.data.graceful === true`. The dashboard
> can then show "powered off" differently from "lost connection." All of it falls
> out of one design choice: **will + same-topic graceful publish + retain.**

## Why retain on the will matters here

The will is published with `retain: true` on purpose. Without retain, the will
fires once and a dashboard that connects *after* the crash would never see it —
it'd just see silence again. With retain, the offline state is the topic's
last-known value, so any future subscriber immediately learns the kiosk is offline
(lecture 06). Will + retain together give you a durable "this client is currently
dead" flag, not just a one-shot funeral notice.

## Common mistakes

- **No will at all.** Then crash detection falls back to "we haven't heard a
  heartbeat in a while" timers in every consumer — more code, more lag, more bugs.
  Let the broker do it.
- **Will on a non-retained topic** when you need late subscribers to know. The
  death notice evaporates after one delivery.
- **Forgetting the graceful publish**, so every planned shutdown looks like a
  crash and pages someone. The `graceful` flag is what keeps the on-call quiet.
- **Will payload too detailed.** The will is *pre-registered at connect time* — it
  can't contain fresh data about *why* the client died (it didn't know yet). Keep
  it a simple "offline" marker; put forensics in `system/crash` events instead
  (which Umka does separately).

## Lab

```bash
# Terminal 1: watch the liveness topic
mosquitto_sub -h localhost -p 41883 -u guide-app -P "$PW" \
  -t 'umka/kiosks/+/system/heartbeat' -v

# Terminal 2: connect WITH a will, then kill it ungracefully (Ctrl-C / kill -9)
mosquitto_pub -h localhost -p 41883 -u kiosk -P "$PW" \
  --will-topic 'umka/kiosks/kiosk-1-1/system/heartbeat' \
  --will-payload '{"status":"offline"}' --will-retain --will-qos 1 \
  -t 'umka/kiosks/kiosk-1-1/system/heartbeat' \
  -m '{"status":"online"}' -q 1 -r
# Then hard-kill terminal 2's client (close its socket without DISCONNECT).
# Terminal 1 receives the will "offline" automatically after the keepalive window.
```

Do it again but disconnect cleanly — the will does *not* fire. That contrast is
the entire lecture in two runs.

---

Previous: [07 — Sessions and reconnection](07-sessions-and-reconnect.md) ·
Next: [09 — Keepalive and the connection lifecycle](09-keepalive-lifecycle.md)
