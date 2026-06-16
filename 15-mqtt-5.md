# 15 — MQTT 5.0 and why we mostly don't use it (deep dive)

> **Optional.** Read when you're evaluating whether a v5 feature earns its
> complexity.
>
> **You'll be able to:** name the major MQTT 5.0 additions, map each to a problem
> we solved by hand in 3.1.1, and decide when upgrading is worth it.

MQTT 5.0 (2019) is not a redesign — it's 3.1.1 plus a set of features that
formalize patterns people were already building by hand. Crucially, **everything
in this course so far is 3.1.1**, which is what Umka runs. This lecture exists so
you can recognize what v5 would buy you, because almost every v5 feature
corresponds to something we hand-rolled.

## The headline additions

### Reason codes and properties on every ack

In 3.1.1, a CONNACK/PUBACK/SUBACK is essentially success/fail with little detail —
and PUBLISH has **no** authorization-failure response at all (the root of the
silent drop, lecture 10). MQTT 5 adds **reason codes** and human-readable reason
strings to acks, and a general **properties** mechanism on most packets.

- **What it fixes:** the silent drop becomes *less* silent — a v5 broker can return
  a `Not authorized` reason code on a denied PUBLISH (broker-dependent). The
  publisher can finally learn it was rejected.
- **Umka relevance:** this is the most tempting v5 feature for us, because the
  silent ACL drop (lecture 10/14) is our most expensive recurring bug. We mitigate
  it instead with the **ack pattern** (lecture 13) — a command that's dropped
  surfaces as a `timeout`. v5 reason codes would catch it *earlier*, at publish
  time, but wouldn't replace the end-to-end ack (which also proves *execution*, not
  just *routing*).

### Request/Response: `Response Topic` + `Correlation Data`

v5 adds first-class properties for the request/response pattern: a publisher can
attach a **Response Topic** and **Correlation Data** to a request, and the
responder echoes them.

- **What it fixes:** standardizes pattern 1 from lecture 13 so you don't reinvent
  the convention.
- **Umka relevance:** we built this by hand — `commandId` is correlation data,
  the `ack` topic is the response topic. v5 would let us move those from the JSON
  payload into protocol properties. Net benefit: marginal. Our payload-level
  version is explicit, debuggable with `mosquitto_sub -v`, and already shipped.

### Message and session expiry

v5 lets a publisher set a **Message Expiry Interval** (drop this message if not
delivered within N seconds) and a **Session Expiry Interval** (how long to keep a
disconnected persistent session before discarding it).

- **What it fixes:** the lecture 7 problem of a `clean:false` client returning
  after a long absence to a *flood* of stale queued commands. Message expiry would
  drop the ones too old to matter; session expiry bounds how long state is kept.
- **Umka relevance:** genuinely useful for the Sentinel's persistent session. A
  power command queued for a day is probably stale; message expiry would discard
  it. Today we accept the flood (it's ordered and the commands are idempotent).
  This is the v5 feature with the clearest Umka payoff if we ever upgrade.

### Shared subscriptions (load balancing)

A `$share/<group>/<filter>` subscription lets **multiple** clients in a group split
the messages — each message goes to *one* member, round-robin, instead of all of
them. This turns pub/sub into a work queue.

- **What it fixes:** scaling a *consumer* horizontally (e.g., three ingestion
  workers sharing the telemetry firehose).
- **Umka relevance:** none today — we have a single CMS consumer. If telemetry
  volume ever outgrew one ingester, shared subscriptions would be the clean way to
  scale it. Worth knowing the door exists.

### Topic aliases

v5 lets a client map a short integer **alias** to a long topic for the duration of
a connection, so repeated publishes to a long topic don't resend the full string.

- **What it fixes:** bandwidth on high-frequency publishes to long topic names.
- **Umka relevance:** negligible — our topics are short and our rates are low (a
  heartbeat every 10 s). This matters for constrained, high-rate IoT, not museum
  kiosks.

### Other niceties

- **`No Local`** subscription option — don't deliver a client its own publishes
  (lecture 4's self-echo problem), now a flag instead of a manual tag-and-ignore.
- **`Retain As Published`** and **retain-handling** options — finer control over
  retained-message delivery on subscribe.
- **Will delay interval** — delay the will so a brief reconnect doesn't trigger a
  false "offline" (refines lecture 8).
- **Server-side `Subscription Identifiers`**, flow control (receive maximum), and
  enhanced auth (challenge/response, e.g. SCRAM/Kerberos).

## The decision: when is v5 worth it?

MQTT 5 is strictly more capable and broadly supported (mosquitto, EMQX, HiveMQ all
speak it; `mqtt.js` and `paho` support it). But it's also more surface area —
more properties to set correctly, more behavior to reason about. The question is
never "is v5 better" (it is) but "does a v5 feature solve a problem we actually
have, more cheaply than our current workaround?"

> **In Umka, the honest scorecard:**
>
> | v5 feature | Problem it solves for us | Verdict |
> |---|---|---|
> | Message/session expiry | Sentinel's stale-command flood after long offline | **Best case for upgrading** — but tolerable today |
> | Reason codes on PUBLISH | The silent ACL drop | Nice, but the ack pattern already catches it end-to-end |
> | Response topic / correlation data | request/response | We have `commandId` + `ack`; marginal gain |
> | Will delay | false-offline on brief reconnect | Minor refinement; keepalive tuning suffices |
> | Shared subscriptions | scale ingestion past one CMS | Not needed at current scale |
> | Topic aliases | bandwidth on long/high-rate topics | Irrelevant at our rates |
>
> Conclusion: nothing forces an upgrade *today*. The patterns we built on 3.1.1
> (ack-based command confirmation, idempotency via `commandId`, will + graceful
> flag) cover the gaps v5 would fill. The day we'd seriously revisit this is if the
> Sentinel's queued-command flood or consumer scaling became real operational
> pain — *those* are the features that would pay for the migration. This is YAGNI
> applied to a protocol version: adopt v5 when a specific feature earns its
> complexity, not because it's newer.

## The meta-lesson

Notice the pattern across this whole table: **most v5 features are formalizations
of things you can — and we did — build on 3.1.1.** That's a useful lens for any
"should we adopt the new version" call. List the features, map each to a problem
you actually have and how you currently solve it, and upgrade only where the
built-in beats your workaround by enough to justify the migration. The protocol
version is a tool, not a goal.

---

Previous: [14 — Operating and debugging MQTT](14-operating-and-debugging.md) ·
Next: [16 — Message storms](16-message-storms.md)
