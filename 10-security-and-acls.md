# 10 — Security: auth, ACLs, and the silent drop

> **You'll be able to:** write a mosquitto ACL, reason about MQTT's security
> layers, and debug the single most baffling MQTT bug — "my publish succeeded but
> nothing arrived."

MQTT security has three independent layers. Confusing them — or skipping one —
causes both vulnerabilities and maddening "it works on my machine" bugs. The
layers are **transport encryption**, **authentication**, and **authorization
(ACLs)**.

## Layer 1 — transport encryption (TLS)

Plain MQTT is **cleartext over TCP**. Anyone on the network path can read every
payload and steal credentials. TLS (MQTT-over-TLS, conventionally port 8883;
WebSocket-over-TLS for browsers) encrypts the byte stream. MQTT itself doesn't do
crypto — it leans on TLS, exactly as it leans on TCP for reliability.

> **In Umka:** kiosk traffic runs on a trusted internal network (venue LAN / VPN)
> rather than the public internet, so transport security is scoped to that
> boundary. The principle to carry away matters more than any one deployment's
> choice: TLS (port 8883 for TCP, WSS for browsers) is governed by the **trust
> boundary**. The moment a broker can be reached from an untrusted network, a TLS
> listener plus certificate management is the first task, not an afterthought —
> treat "where can this broker be reached from?" as the question that decides it.

## Layer 2 — authentication (who are you?)

The broker decides whether to accept a CONNECT at all. Options range from
anonymous (anyone connects) to username/password to client-certificate auth. With
a password file, the broker checks credentials against hashed entries and accepts
or rejects via CONNACK.

> **In Umka:** anonymous is **off** — `allow_anonymous false` in
> `mosquitto.conf`. Every client must present a username/password, checked against
> a `password_file`. There is **one username per role**, not per device:
> `kiosk`, `guide-app`, `cms`, `wol-relay`, `modbus-bridge`, `light-simulator`
> (dev), `healthcheck`. Passwords come from environment variables
> (`MQTT_KIOSK_PASSWORD`, etc.) injected by docker-compose, never committed. So
> "who are you" resolves to a *role*, and the next layer constrains what that role
> may do.

A consequence worth noting: because all kiosks share the `kiosk` username, the ACL
can't distinguish kiosk-1-1 from pisateli by *identity* — it constrains them by
*topic pattern* instead (next section). That's a common MQTT design: coarse auth,
fine-grained authorization via topic ACLs.

## Layer 3 — authorization (what may you do?)

Authentication says you're *a* valid client; **authorization** says *which topics*
you may publish/subscribe to. In mosquitto this is the **ACL file**: per-user
`topic read`, `topic write`, or `topic readwrite` rules, with `+`/`#` wildcards.
Default is deny — if no rule grants it, it's forbidden.

> **In Umka:** `prototype/mosquitto/acl.conf` is the authorization model in full.
> A representative slice:
>
> ```
> user kiosk
> topic write umka/kiosks/+/system/heartbeat
> topic write umka/kiosks/+/status
> topic write umka/kiosks/+/heartbeat
> topic read  umka/kiosks/+/commands/#
> topic write umka/kiosks/+/ack
>
> user guide-app
> topic read  umka/kiosks/#
> topic read  museum/#
> topic write umka/kiosks/+/commands/#
>
> user cms
> topic read  umka/kiosks/#
> topic read  museum/#
> topic write umka/kiosks/+/commands/#
> topic write umka/kiosks/+/wol
> topic write museum/+/iot/+/command
>
> user modbus-bridge
> topic write museum/+/iot/+/status
> topic read  museum/+/iot/+/command
> topic write museum/+/iot/+/ack
> ```
>
> Read it as a capability matrix. The `kiosk` role can *write* its own telemetry
> and *read* commands aimed at it — but cannot publish commands to other kiosks.
> Least privilege here bounds each role to its own slice: a misbehaving client
> affects only its own telemetry, not its neighbours. The `cms` role is the only
> one that may write `commands/*`, `wol`, and IoT `command` topics — authority is
> centralized exactly where the audit log lives. This is least-privilege expressed
> in topic patterns.

## The silent drop — MQTT's most baffling bug

Here is the bug that costs hours if you don't know it:

> When a client publishes to a topic it lacks ACL **write** permission for, in
> MQTT 3.1.1 mosquitto **silently drops the message.** The publishing client gets
> **no error.** `client.publish()` succeeds, the callback fires clean, the
> `PUBACK` may even come back — and the message simply never routes to any
> subscriber. From the publisher's side everything looks perfect.

This is by design (the 3.1.1 protocol has no "authorization denied" response for
PUBLISH), and it's a trap precisely because the failure is invisible at the source.
The symptom appears far away: a subscriber that never receives, or a command that
times out.

> **In Umka (this exact bug, documented):** this was hit on the Epic B / M-6 crash
> path and is a standing gotcha in our memory. **Add a new `@umka/protocol` topic,
> and you must add a matching `topic write` grant in `acl.conf` for whichever role
> publishes it — or the broker silently drops every message on it.** The publisher
> logs success; subscribers get nothing; the operator sees a 30 s command
> `timeout`. Checklist when adding a topic:
>
> 1. Add the topic function to `protocol/src/topics.ts`.
> 2. Add `topic write <pattern>` for the publishing role in `acl.conf`.
> 3. Add `topic read <pattern>` for each consuming role.
> 4. Reload the broker — **and read the next gotcha about *how* to reload.**

## The ACL reload trap (bind-mount + SIGHUP)

> **In Umka (second gotcha):** mosquitto reloads its ACL on `SIGHUP`. But the
> `acl.conf` is **bind-mounted** into the container, and a SIGHUP can reload the
> **stale inode** — the old file content — even after you've edited the file on the
> host. The cure that actually works is a **full container restart**, not a SIGHUP.
> If you edit the ACL, grant looks correct, and messages *still* vanish, you're
> probably reloading stale content. Restart the broker container and re-test.

## A debugging recipe for "nothing arrived"

When a message doesn't reach a subscriber, check in this order — it's almost always
one of these, and they're ordered by how often they're the culprit:

1. **ACL write grant** for the publishing role on that exact topic? (silent drop)
2. **ACL read grant** for the subscribing role on a matching filter?
3. **Topic string typo** — publisher and subscriber filters actually match?
   (Typos route nowhere, no error.)
4. **QoS 0 + subscriber was momentarily disconnected** — message never queued?
5. **clientId collision** kicking your subscriber offline mid-stream? (lecture 07)
6. **Broker reloaded stale ACL** (the bind-mount trap) — restart and retest.

Notice three of six failure modes are **silent** (1, 3, 4). That's the defining
characteristic of MQTT debugging: success at the publisher tells you almost
nothing. You verify by **observing at the broker** with a wildcard subscription
(lecture 14), not by trusting publish callbacks.

## Lab

Prove the silent drop to yourself — it's the most valuable five minutes in the
course:

```bash
# As 'kiosk', try to publish a COMMAND (kiosk has no write grant on commands/*):
mosquitto_pub -h localhost -p 41883 -u kiosk -P "$PW" \
  -t 'umka/kiosks/kiosk-1-1/commands/power' -m '{"value":"off"}'
# ↑ exits 0, no error. Meanwhile a subscriber on commands/# receives NOTHING.

# Now publish the same as 'cms' (which HAS the grant) — it arrives.
mosquitto_pub -h localhost -p 41883 -u cms -P "$PW" \
  -t 'umka/kiosks/kiosk-1-1/commands/power' -m '{"value":"off"}'
```

Same command, same topic, different role → silent drop vs. delivery, with **no
difference visible at the publisher.** Once you've seen this, you'll never forget
to check the ACL first.

---

Previous: [09 — Keepalive and the connection lifecycle](09-keepalive-lifecycle.md) ·
Next: [11 — The wire protocol, byte by byte](11-wire-protocol-deep-dive.md)
