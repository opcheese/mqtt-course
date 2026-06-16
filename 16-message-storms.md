# 16 — Message storms: accumulation, floods, and fragile downstreams

> **You'll be able to:** recognize every way MQTT concentrates a burst of messages
> onto one unlucky consumer, decide whether each can happen in Umka, and choose the
> right defense — especially when the consumer is a fragile device that dies under
> load.

This chapter is the dark mirror of lecture 01. MQTT was built for a satellite
uplink that was slow, costly, and *intermittent*. Intermittency is the gift that
keeps on taking: every time a link drops and recovers, **messages that piled up
during the gap can arrive all at once**. If something downstream can't drink from
a firehose, that reconnect is when it drowns.

Umka has a perfect victim for this: a **Modbus light controller**. It's a small
industrial device on the end of the `modbus-bridge`. Hit it with too many requests
too fast and it stops responding — or, in the failure you described, you let
commands accumulate while it's disconnected, reconnect it, and it dies instantly
under the backlog. So: *can that actually happen in Umka? In MQTT generally? What
else looks like this?* Let's work it out from the mechanisms.

## First principle: MQTT concentrates, it doesn't smooth

A broker's whole job (lecture 04) is fan-out and delivery. Nothing in the protocol
**paces** delivery to a consumer's tolerance. If 500 messages are ready for you —
because they queued while you were away, or because a publisher went berserk, or
because a wildcard matched 500 retained topics — the broker hands them over as fast
as your connection drains. **Rate limiting, if you want it, is your job, on one
side or the other.** Hold that; every defense in this chapter is a way to put
pacing back in somewhere.

## The mechanisms that cause storms

There are exactly six ways a storm forms. Learn them as named shapes; every real
incident is one (or a cascade of several).

### Storm 1 — the persistent-session backlog (the "satellite" classic)

A `clean:false` subscriber with a QoS ≥ 1 subscription goes offline. The broker
**queues every matching message** for it (lecture 07). The subscriber returns and
the broker **dumps the entire backlog at once**. This is *exactly* the
accumulate-then-flood pattern: a day offline → a day of messages in one burst.

> **In Umka — can it hit the Modbus controller? No, by design.** The modbus-bridge
> connects with **`clean_session=True`** (the paho default — `paho.Client(client_id=…)`
> never sets it false) and subscribes to `museum/+/iot/+/command` at **QoS 0**
> (`client.subscribe(topic)` with no QoS argument). Both choices independently kill
> backlog accumulation: a clean session means the broker keeps **no** queue for the
> bridge while it's offline, and QoS 0 is never queued anyway (lecture 07 table). So
> commands published while the bridge/controller is down are simply **dropped, not
> stored** — there is no pile to flood on reconnect. For a device that dies under a
> backlog, *dropping is the safer failure*, and the bridge is configured for it.
>
> **Where it *can* happen in Umka: the Sentinel.** The Sentinel is the one client
> with `clean:false` + QoS 1 (lecture 07) — deliberately, so a `power:off` survives
> a blip. A Sentinel offline for a long time returns to *every* queued command in
> order. Its downstream (the OS / Player) tolerates this — commands are idempotent
> and few — so the consequence is mild. But it is the genuine Umka instance of
> Storm 1, and if we ever pointed a `clean:false`+QoS1 subscription at a *fragile*
> device, we'd have rebuilt the exact bug you're worried about.

**The lesson:** `clean:false` + QoS ≥ 1 is the accumulate-then-flood switch. Turn
it on only where the consumer can take the flood. For fragile downstreams, prefer
`clean:true` + QoS 0 and accept that messages sent during an outage are lost — that
is usually what you *want* for a controller that can't survive the catch-up.

### Storm 2 — the retained-message thundering herd

Subscribe to a wildcard that matches many **retained** topics (lecture 06) and the
broker delivers **all** of those retained messages immediately after SUBACK — a
burst proportional to the number of matching topics. With one retained value per
device × hundreds of devices, a single `#` subscribe can detonate a few hundred
messages in your lap.

> **In Umka — yes in principle, but it floods the robust side, not the fragile
> one.** The bridge publishes device status with **`retain=True`**
> (`mqtt.publish(..., retain=True)`), so `museum/{museumId}/iot/{deviceId}/status`
> is retained per device. When the **CMS or guide-app** subscribes to
> `museum/+/iot/+/status`, the broker dumps every device's retained status at once.
> But the victims here are the CMS (Node, writes to a DB) and the guide-app
> (browser) — both perfectly happy to parse a burst of JSON. The **Modbus
> controller never subscribes to anything**; it's downstream of the bridge, not an
> MQTT client. So the retained flood can't reach it. The "if we retain… it dies"
> worry is real for MQTT in general, but in our topology retain only ever floods
> code that can take it.

**The lesson:** retain is a current-value convenience that turns into a herd at
scale. Keep fragile devices *behind* a bridge, never directly subscribed to a
wildcard of retained topics.

### Storm 3 — the reconnect / thundering-herd storm

Something knocks **many clients** offline at once — a broker restart, a network
partition, a Wi-Fi AP reboot — and they **all reconnect and re-subscribe at the
same instant**. The broker faces a synchronized spike of CONNECT + SUBSCRIBE +
(for each) a retained-message dump (Storm 2 ×N). Even robust systems wobble here.

> **In Umka — yes, at fleet scale.** After a mosquitto restart (and remember
> `persistence false` — lecture 06), every kiosk's Sentinel and Player reconnect on
> their 5 s `reconnectPeriod` and re-subscribe, and the CMS re-subscribes to its
> long wildcard list and takes a retained dump as kiosks re-publish. With a handful
> of venues this is a shrug; at hundreds of kiosks the synchronized reconnect is a
> real spike. The fixed 5 s reconnect period actually makes it *worse* — everyone
> retries on the same cadence, in lockstep.

**The lesson:** add **jitter** to reconnect (randomize the backoff) so a fleet
recovers as a spread-out trickle, not a synchronized wall. We don't today; it's the
cheapest hardening available if the fleet grows.

### Storm 4 — the feedback loop (self-amplifying storm)

A client publishes *in response to* a message it also receives, and the response
triggers another message, and… the system feeds itself. This is the nastiest
because it has no external cause — it's a design flaw that turns one message into
infinite messages. Classic shape: a status update triggers a command that changes
state that publishes a status update that triggers a command…

> **In Umka — structurally avoided, but worth guarding.** We separate **command**
> topics (`.../command`) from **status** topics (`.../status`) — different topics,
> different directions (lecture 03/13). The bridge reads commands and writes Modbus;
> it publishes status from *polling the device*, not from receiving a command. So
> there's no direct echo: a command doesn't publish a status that re-issues the
> command. The danger zone would be CMS automation ("if status=off, send on") that
> fights the device's real state — that's an application-level loop MQTT can't see.
> If you ever write a rule that *reacts to status by sending a command*, you are one
> bug away from Storm 4, and the controller is the thing that pays.

**The lesson:** never let a consumer act on its own echo. Distinct command/status
topics (we have them) and, in MQTT 5, the `No Local` subscription option
(lecture 15) are the structural guards.

### Storm 5 — the publish-rate runaway

A publisher with no throttle — a sensor in a tight loop, a bug publishing
per-frame, a poller with `update_rate: 0` — floods a topic. Fan-out then multiplies
it across every subscriber.

> **In Umka — guarded at the source.** The bridge's poller is paced by a **min-heap
> scheduler** with a per-device `update_rate` (default **2 s**) and an
> **`inter_message_gap_ms`** (default **50 ms**) `time.sleep` between consecutive
> Modbus operations. So the bridge can't tight-loop the controller during normal
> polling, and it can't tight-loop MQTT with status either. The Player/Sentinel
> heartbeats are fixed at 10 s. Nobody publishes per-frame. The runaway risk is a
> *misconfiguration* (`update_rate: 0`) or a code bug removing the gap — which is
> why those two numbers are the load-bearing constants to protect in review.

**The lesson:** every publisher needs a defined maximum rate. The bridge encodes
two — the scheduler interval and the inter-message gap. Treat them as a safety
interlock, not a tuning preference.

### Storm 6 — the QoS retransmit / slow-consumer congestion collapse

A QoS 1/2 consumer is **slow** (or fragile and stalling). It doesn't PUBACK in
time, so the broker **retransmits** with the DUP flag (lecture 05). The retransmits
add load, making the consumer slower, causing more retransmits — a feedback storm
*made of the reliability mechanism itself*. This is congestion collapse.

> **In Umka — sidestepped on the fragile path.** Because the bridge subscribes at
> **QoS 0**, there's no PUBACK, no retransmit, no DUP loop to the controller's
> ingress at all. The QoS-1 paths (commands to Sentinel, acks, system events) point
> at robust Node/Python consumers that PUBACK promptly. So Storm 6 has no fragile
> target in our system. Had the bridge subscribed at QoS 1, a controller stalling
> mid-burst could have triggered exactly this retransmit spiral — another reason the
> QoS 0 choice is correct here, not lazy.

**The lesson:** QoS ≥ 1 against a slow/fragile consumer can self-amplify. QoS 0
against a fragile consumer is often the *more robust* choice — counterintuitively,
the weaker delivery guarantee is the safer one, because it removes the retry loop.

## The honest residual risk in Umka

Defenses 1, 2, 5, 6 above mean the controller is well protected against
*accumulated* and *retransmitted* floods. But there is one real gap, and a good
engineer names it:

> **The command path bypasses the inter-message gap.** Poll reads go through the
> paced `_run` loop (scheduler + `inter_message_gap_ms`). But a **CMS command**
> arrives on the paho network thread and its callback writes to Modbus
> **immediately**, under `_modbus_lock` but **without** the inter-message sleep:
>
> ```python
> # bridge.py — the command callback runs on the MQTT thread and writes at once
> def _apply(action, value):
>     with gw._modbus_lock:                 # serialized vs polls — good
>         ...
>         gw._modbus.write_register(...)    # but NOT spaced by inter_message_gap_ms
> ```
>
> The `_modbus_lock` guarantees commands and polls never *overlap* (no concurrent
> requests to the fragile device — a genuine protection). But it does **not** pace a
> *burst of commands*. If an operator mashes buttons, or a script publishes 100
> commands in a second (all QoS 0, all delivered live, none queued — so Storm 1
> doesn't apply), the bridge fires 100 back-to-back Modbus writes as fast as the
> lock cycles. That is a live-command storm the gap was meant to prevent, and it's
> the one way the controller could still be overrun. It needs no disconnect to
> trigger — just a fast enough publisher.

So the precise answer to your question: **the accumulate-while-offline-then-flood
death cannot happen to the Modbus controller** (clean session + QoS 0 = nothing
accumulates), **but a live burst of commands can still overrun it**, because the
command path skips the pacing the poll path has.

## Solutions — putting pacing back in

A menu, roughly in order of how directly each addresses a fragile downstream:

**Throttle at the egress to the device (the real fix for our residual risk).**
Route command writes through the *same* paced path as polls, or add a token bucket
/ minimum-interval on Modbus writes, so no burst — accumulated or live — can exceed
the controller's tolerated rate. The device's safe rate is a hard physical limit;
enforce it at the last hop you control, not upstream where bursts can still form.

**Coalesce / last-value-wins.** If 100 "set brightness" commands arrive, the device
only needs the **last** one. Debounce: collect for a short window, apply the final
value, drop the intermediates. For a position/level/setpoint, intermediate values
are pure waste — dropping them is *correct*, not lossy. (This is the same
latest-wins idea as the seek `seq` in lecture 13, applied to protect a device
instead of order playback.)

**Choose clean-session + QoS 0 for fragile paths.** Make "nothing accumulates" a
design rule, as the bridge does. A controller that can't survive catch-up should
never have a broker hoarding messages on its behalf.

**Message expiry (MQTT 5).** If you *must* use a persistent queue, set a
Message Expiry Interval so a reconnect replays only *recent* messages, not a day's
worth (lecture 15). This is the v5 feature with the clearest Umka payoff (for the
Sentinel's queue), precisely because it defuses Storm 1.

**Bound the broker's queues.** Cap `max_queued_messages` / `max_queued_bytes` per
session and pick a drop policy (drop-oldest for telemetry). An unbounded persistent
session is also a broker-OOM risk, not just a downstream one.

**Reconnect jitter / backoff.** Randomize `reconnectPeriod` so a fleet recovering
from Storm 3 trickles back instead of stampeding. Cheap, high-leverage at scale.

**Circuit breaker.** When the device starts erroring, **stop sending and back
off** rather than hammering a struggling thing harder (which is what a naive retry
does — and what turns a hiccup into a death). The bridge already throttles *Modbus
reconnects* (`_last_reconnect_at >= 2.0`); the Sentinel carries a circuit-breaker
concept in its heartbeat. Extend the same instinct to command writes.

**Break feedback loops by construction.** Distinct command vs status topics (we
have them); never act on your own echo; MQTT 5 `No Local` if you must subscribe to
a topic you publish.

**Idempotency + dedup.** So that whatever duplicates *do* slip through (QoS 1
retries, double-clicks) collapse to one device write. `commandId` (lecture 13) is
the key; the device write should be safe to repeat.

## The decision table

| Storm | Mechanism | Hits the Modbus controller in Umka? | Primary defense |
|---|---|---|---|
| 1 Backlog flood | `clean:false`+QoS≥1, offline→dump | **No** (bridge is clean+QoS0); yes for Sentinel (mild) | clean+QoS0 on fragile paths; MQTT5 message expiry |
| 2 Retained herd | wildcard matches N retained topics | **No** (floods CMS/guide-app, not the device) | keep device behind a bridge |
| 3 Reconnect herd | many clients reconnect in lockstep | Indirectly (broker spike) | reconnect jitter/backoff |
| 4 Feedback loop | act on your own echo | **No** (separate command/status topics) — unless CMS automation creates one | distinct topics, No-Local, no act-on-echo |
| 5 Publish runaway | unthrottled publisher | **No** (scheduler + `inter_message_gap_ms`) — unless misconfigured | enforced max publish rate |
| 6 Retransmit spiral | QoS≥1 to a slow consumer | **No** (bridge is QoS0) | QoS0 for fragile; circuit breaker |
| — Live command burst | fast publisher → command callback skips the gap | **Yes** — the real residual risk | egress throttle + coalescing on the write path |

## Lab — reproduce the live-command burst safely

Against the lab broker (appendix B), watch how the *broker* never paces you — the
firehose is real:

```bash
# Terminal 1 — be the "fragile device": subscribe and just count arrivals
mosquitto_sub -h localhost -p 41883 -u cms -P cmspw \
  -t 'museum/demo/iot/light-1/command' -v

# Terminal 2 — be a button-masher: 200 commands as fast as the loop runs
for i in $(seq 1 200); do
  mosquitto_pub -h localhost -p 41883 -u cms -P cmspw \
    -t 'museum/demo/iot/light-1/command' \
    -m "{\"commandId\":\"c$i\",\"value\":{\"action\":\"toggle\"}}"
done
```

Terminal 1 receives all 200 in a tight burst — the broker did nothing to slow them.
Now imagine each one is a Modbus write to a device that tolerates 20/second. *That*
is the storm, and it needs no disconnect to happen. Then picture the fix: a
coalescing throttle on the consumer side that collapses the 200 toggles into the
final state and paces the writes. The broker won't pace for you — so you pace at the
edge that touches the fragile thing.

---

Previous: [15 — MQTT 5.0](15-mqtt-5.md) ·
Next: [17 — Acknowledgements: delivery vs. outcome](17-acknowledgements.md)

*Companion reading: this chapter draws on persistent sessions (07), retained
messages (06), QoS (05), and the patterns in 13. It's the practical payoff of
understanding those mechanisms — they're also the storm vectors.*
