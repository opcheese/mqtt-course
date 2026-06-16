# 09 — Keepalive and the connection lifecycle

> **You'll be able to:** tune keepalive sensibly, and explain why a client can
> look connected to TCP while the broker already considers it dead (and vice
> versa).

The will (lecture 08) only fires when the broker *knows* a client died. But TCP is
treacherous: a yanked Ethernet cable or a crashed machine often produces **no**
FIN packet — the socket just goes quiet. Without a separate mechanism, the broker
would hold a dead connection open forever, never firing the will. **Keepalive** is
that mechanism.

## The half-open connection problem

TCP only notices a peer is gone when it tries to send and gets no ACK — which
might be never if neither side sends. A "half-open" connection (one side dead, the
other believing it's alive) can persist for a very long time. For an MQTT broker
tracking thousands of clients, that's both a resource leak and, worse, a
correctness problem: a kiosk could be unplugged and the dashboard would still show
it online because the will never fired.

## How keepalive works

At CONNECT the client declares a **keepalive interval** in seconds. The contract:

> The client promises to send *some* packet at least once every keepalive period.
> If it has nothing else to send, it sends a **PINGREQ**; the broker replies
> **PINGRESP**. If the broker hears **nothing** from a client for **1.5 ×
> keepalive**, it declares the client dead, closes the connection, and **fires the
> will.**

```
client ──(any packet, or PINGREQ)──▶ broker     every ≤ keepalive seconds
client ◀──────── PINGRESP ──────────┤
        … silence for > 1.5×keepalive …
                                     └─▶ broker: declare dead, fire will
```

Notes that matter:

- *Any* packet resets the timer — a PUBLISH counts. PINGREQ is just the
  keep-alive-when-idle filler.
- Keepalive is **client→broker** liveness. It is what converts "machine vanished
  silently" into "will fires after ~1.5× keepalive."
- `0` disables keepalive (broker never times the client out on silence). Almost
  never what you want.

> **In Umka:** the modbus-bridge (Python `paho`) connects with
> `keepalive=60`. The `mqtt.js` clients use the library default keepalive
> (60 s) unless overridden. So a kiosk whose machine is unplugged is declared dead
> by the broker within ~90 seconds (1.5 × 60), at which point its will fires and
> the kiosk flips offline on the dashboard — without any consumer running its own
> timeout loop. If we needed faster detection we'd lower keepalive; we accept ~90 s
> because museum kiosks aren't safety-critical and a shorter interval means more
> ping traffic across the fleet.

## Choosing a keepalive value

It's a trade-off between **detection latency** and **overhead/robustness**:

- **Lower** (e.g. 10–30 s): the broker notices death faster (1.5× that), so the
  will fires sooner and dashboards update quickly. Cost: more PINGREQ traffic, and
  on a janky network a brief stall can trip a false "dead" → reconnect churn.
- **Higher** (e.g. 60–300 s): less traffic, more tolerant of network hiccups, but
  a real death takes longer to detect.

Rule of thumb: set keepalive to the longest delay you can tolerate before
"offline" should appear, divided by 1.5. For sub-second detection MQTT is the
wrong layer — use an application heartbeat (which Umka *also* has; see below).

## Two heartbeats: protocol keepalive vs. application heartbeat

Don't confuse MQTT keepalive with an application-level heartbeat message. They
operate at different layers and answer different questions:

| | MQTT keepalive (PINGREQ) | Application heartbeat (a PUBLISH) |
|---|---|---|
| Layer | Protocol | Your payload on a topic |
| Answers | "Is the TCP/MQTT connection alive?" | "Is the app logic healthy?" |
| Seen by | Only the broker | Any subscriber |
| Triggers | Will, on timeout | Your own watchdog logic |

A client can be perfectly *connected* (keepalive pings flowing) while its
application is wedged — the renderer froze, the event loop is blocked — and still
answering pings from a background thread. Keepalive won't catch that; only an
*application* heartbeat will.

> **In Umka:** we run **both**, deliberately:
>
> - **MQTT keepalive** detects the connection dying (cable, power, crash) → fires
>   the will → kiosk shows offline.
> - **Application heartbeat** on `umka/kiosks/{slug}/heartbeat` (Player → every
>   10 s, QoS 0) is what the **Sentinel** watches to detect a *wedged but
>   connected* Player. If the Player's app heartbeat stops while its MQTT
>   connection is fine, the Sentinel's watchdog restarts the Player. This is
>   exactly the renderer-freeze failure mode in the venue logs: the process stays
>   "connected" but stops rendering, so `renderTickAgeMs` climbs and the watchdog
>   fires on the *application* heartbeat — keepalive alone would never have caught
>   it.
>
> The lesson generalizes: **protocol liveness ≠ application liveness.** If you care
> whether the *work* is happening, you need an application heartbeat in addition to
> keepalive.

## The full connection lifecycle, end to end

Putting lectures 04–09 together:

```
1. TCP/WebSocket connect
2. CONNECT (clientId, clean, keepalive, creds, will)  →  CONNACK
3. SUBSCRIBE → SUBACK   (+ retained messages delivered)
4. … PUBLISH both ways; PINGREQ/PINGRESP when idle …
5a. Graceful end:  DISCONNECT → broker discards will → TCP close
5b. Ungraceful end: silence > 1.5×keepalive (or TCP reset)
                    → broker fires will → TCP close
6. Reconnect: back to step 1, with sessionPresent telling you if state survived
```

Every box in that diagram is something you can observe in a packet capture
(lecture 14). When a kiosk misbehaves, you locate which step it's stuck on.

---

Previous: [08 — Last Will & Testament](08-last-will-and-testament.md) ·
Next: [10 — Security: auth, ACLs, and the silent drop](10-security-and-acls.md)
