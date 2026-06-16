# 01 — Why MQTT exists

> **You'll be able to:** explain publish/subscribe versus request/response, say
> what problem the broker solves, and judge when MQTT is the right tool.

## The problem MQTT was born for

MQTT was invented in 1999 by IBM and Arcom for a genuinely hard setting: sensors
on an oil pipeline in the desert, talking over a satellite link that was slow,
expensive per byte, and frequently down. The constraints shaped everything:

- **Tiny overhead.** A control packet can be 2 bytes. You do not pay an HTTP
  header tax on every reading.
- **Survive a flaky network.** Clients drop and reconnect constantly; the
  protocol assumes this rather than treating it as an error.
- **Many-to-many, decoupled.** A new dashboard should be able to start listening
  to a sensor without the sensor knowing or caring.

Those same constraints describe a museum kiosk fleet on venue Wi-Fi remarkably
well — which is why we use MQTT, not because it's trendy.

## Request/response vs publish/subscribe

The web you know is **request/response**. A client asks a specific server a
question and blocks for the answer:

```
guide-app  ──── GET /kiosks/kiosk-1-1/status ───▶  CMS
guide-app  ◀─── 200 {state: "playing"} ──────────  CMS
```

Two properties define it: the client must **know the address** of the server,
and the client must **initiate**. To learn about a change, the client has to ask
again (poll). If ten dashboards want live status, the server gets hammered with
ten polling loops, and freshness is bounded by the poll interval.

**Publish/subscribe** inverts this. Nobody addresses anybody. A publisher sends a
message tagged with a **topic** to a **broker**. Subscribers tell the broker
which topics they care about. The broker fans each message out to every matching
subscriber:

```
                         ┌─────────────┐
   kiosk-1-1 ──publish──▶│             │──▶ guide-app   (subscribed to status)
   "playing"  status     │   BROKER    │──▶ CMS         (subscribed to status)
                         │ (mosquitto) │──▶ logger      (subscribed to status)
                         └─────────────┘
```

The publisher does not know who — or whether anyone — is listening. The
subscribers do not know who is publishing. They are **decoupled in space** (no
addresses), **decoupled in time** (a subscriber can join later and, with retained
messages, still get the last value), and **decoupled in synchronization** (nobody
blocks waiting). Adding the eleventh dashboard costs the publisher nothing.

This is the single most important idea in the course. Most MQTT mistakes are
really request/response habits smuggled into a pub/sub world (see lecture 12).

## What the broker actually does

The broker is the only server in the system. Clients never talk to each other
directly — every message goes through it. Its job is small and well-defined:

1. **Accept connections** and authenticate them.
2. **Track subscriptions** — who wants which topics.
3. **Route messages** — for each PUBLISH, find matching subscribers and deliver.
4. **Honor delivery guarantees** — QoS, retained messages, queued sessions, wills.

That's it. The broker holds no business logic. It does not know what "playing"
means or that `kiosk-1-1` is a museum exhibit. It moves tagged bytes from
publishers to subscribers according to a handful of rules. Keeping the broker
dumb is *why* it scales to thousands of clients on modest hardware.

> **In Umka:** our broker is `eclipse-mosquitto:2`, deployed via
> `prototype/docker-compose.yml`. Servers (CMS, Sentinel, modbus-bridge, WoL
> relay) connect over native MQTT on host port **41883**; browsers (guide-app)
> connect over WebSocket on host port **49001**. Same broker, two listeners. The
> broker has zero knowledge of kiosks, content, or commands — all of that meaning
> lives in topic names and JSON payloads defined by `@umka/protocol`.

## When MQTT is the right tool

MQTT shines when **state changes are pushed, not pulled**, and the network is
imperfect:

- Telemetry from many devices to many consumers (sensors, kiosks, vehicles).
- Live state that should reach dashboards within a second of changing.
- Commands to devices that may be briefly offline.
- Low-bandwidth or high-latency links where HTTP overhead hurts.
- A dynamic set of consumers that come and go (open a dashboard, close it).

## When it is the wrong tool

Reach for something else when:

- You need a **request with a guaranteed, correlated reply** — that's HTTP/RPC.
  You *can* bolt request/response onto MQTT (lecture 13) but you're swimming
  upstream.
- You're moving **large blobs** (video, big files). MQTT payloads work up to
  256 MB in theory, but the broker buffers them in memory and fans them out;
  it's the wrong pipe. Send a URL over MQTT, fetch the blob over HTTP.
- You need **transactions, joins, or queries over history.** MQTT is a
  message mover, not a database. It has no "give me yesterday's readings."
- You need **strict, total ordering across topics** or exactly-once business
  semantics end to end. MQTT gives you per-client, per-topic ordering and
  at-most/at-least/exactly-once *delivery* — not application-level idempotency
  (lecture 05 and 12 unpack this carefully).

> **In Umka:** notice how we respect these lines. Content media is **never** sent
> over MQTT — the Player gets a small JSON pointer and downloads media over HTTP.
> Operators don't publish commands from the browser; the guide-app calls REST on
> the CMS (a real request/response with auth and an audit log), and only *then*
> does the CMS publish to MQTT. We use MQTT for what it's good at — pushing live
> state and fire-and-forget commands — and HTTP for everything request-shaped.

## The one-sentence summary

MQTT is a lightweight publish/subscribe protocol where a dumb central broker
decouples publishers from subscribers in space, time, and synchronization — ideal
for pushing live state across unreliable networks, and a poor fit for queries,
big payloads, and correlated request/response.

---

Next: [02 — The mental model: clients, broker, messages](02-mental-model.md)
