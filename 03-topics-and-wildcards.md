# 03 — Topics and wildcards

> **You'll be able to:** design a topic taxonomy, use `+` and `#` correctly, and
> read Umka's `umka/…` and `museum/…` topic trees fluently.

Topics are the routing system of MQTT. There is no other addressing mechanism —
get the topic design right and the system is legible; get it wrong and you'll be
fighting it forever, because topic structure is hard to change once dozens of
clients depend on it.

## Anatomy of a topic

A topic is a UTF-8 string split into **levels** by the forward slash `/`:

```
umka / kiosks / kiosk-1-1 / commands / playback
└┬─┘   └──┬──┘   └───┬───┘   └───┬──┘   └───┬───┘
 L0       L1        L2         L3         L4
```

Rules that actually bite:

- `/` is the level separator. `a/b` is two levels; `ab` is one.
- Topics are **case-sensitive**. `Status` ≠ `status`.
- A leading `/` creates an empty first level (`/a` = `["", "a"]`). Don't.
- Topics should **not** start with `$` — those are reserved for the broker
  (`$SYS/…`, see lecture 14). Never publish there.
- Avoid spaces and non-printables; stick to lowercase, digits, and `-`.
- Max length is 65,535 bytes, but keep them short — the full topic string is
  re-sent on the wire with *every* PUBLISH (unless you use MQTT 5 topic aliases),
  so a long topic is a per-message tax.

You do not create or register topics. A topic "exists" only as a string attached
to a message or a retained value. (Lecture 02.)

## Designing a topic hierarchy

The hierarchy is your domain model on the wire. Good design follows a few
principles:

- **General to specific, left to right.** `namespace / entity-type / entity-id /
  aspect`. This lets subscribers filter at the right granularity with wildcards.
- **Put identifiers in the topic, not the payload,** when you'll want to subscribe
  per-entity. You can't wildcard-match on payload contents — only on topic levels.
- **One concern per topic.** Don't multiplex "status" and "commands" onto one
  topic and disambiguate in the payload; you lose the ability to apply different
  QoS, retain, and ACL rules to each.
- **Stable names.** Renaming a topic level is a fleet-wide breaking change.

> **In Umka:** the taxonomy is defined in one place — `protocol/src/topics.ts` in
> the `@umka/protocol` package — as functions, never hand-typed strings. That's
> deliberate: a typo'd topic doesn't error, it just silently routes nowhere
> (lecture 10). Two top-level namespaces:
>
> ```
> umka/kiosks/{slug}/...      ← the kiosk fleet
> museum/{museumId}/iot/...   ← museum IoT devices (lights, etc.)
> ```
>
> The kiosk tree, in full:
>
> ```
> umka/kiosks/{slug}/status                  ← Player: current state   (retained)
> umka/kiosks/{slug}/heartbeat               ← Player: liveness ping
> umka/kiosks/{slug}/system/heartbeat        ← Sentinel: supervisor state (retained)
> umka/kiosks/{slug}/system/crash            ← Sentinel: crash event
> umka/kiosks/{slug}/system/logs             ← Sentinel/Player: log chunks
> umka/kiosks/{slug}/system/update-status    ← update progress
> umka/kiosks/{slug}/commands/app            ← CMS → kiosk: app control
> umka/kiosks/{slug}/commands/playback       ← CMS → kiosk: play/pause/seek
> umka/kiosks/{slug}/commands/volume         ← CMS → kiosk: volume
> umka/kiosks/{slug}/commands/locale         ← CMS → kiosk: language
> umka/kiosks/{slug}/commands/loop           ← CMS → kiosk: loop mode
> umka/kiosks/{slug}/commands/lock           ← CMS → kiosk: hall freeze
> umka/kiosks/{slug}/commands/power          ← CMS → Sentinel: shutdown/reboot
> umka/kiosks/{slug}/wol                      ← CMS → wol-relay: wake-on-LAN
> umka/kiosks/{slug}/ack                      ← any executor → CMS: command ack
> ```
>
> Read it left to right and the design intent is obvious: everything is namespaced
> under `umka`, scoped to one kiosk by `{slug}`, then split into **outbound
> telemetry** (`status`, `heartbeat`, `system/*`), **inbound commands**
> (`commands/*`), and a **correlation channel** (`ack`). The `slug` (e.g.
> `kiosk-1-1`, `pisateli`) is the kiosk's stable identity — it appears in the
> topic precisely so the CMS can address one kiosk and the dashboard can wildcard
> across all of them.

## Wildcards: subscribing to many topics at once

You publish to **exactly one** topic, always fully specified — no wildcards in a
PUBLISH, ever. But you **subscribe** with a **topic filter** that can contain
wildcards to match many topics. Two wildcard characters:

### `+` — single-level wildcard

Matches exactly one level, any value, at that position:

```
filter:  umka/kiosks/+/status

matches: umka/kiosks/kiosk-1-1/status
         umka/kiosks/pisateli/status
NOT:     umka/kiosks/kiosk-1-1/system/heartbeat   (different/extra levels)
         umka/kiosks/status                        (+ must match one level)
```

`+` is "any one kiosk." This is how a dashboard watches the **whole fleet** with a
single subscription.

> **In Umka:** the guide-app and CMS both subscribe to fleet-wide filters:
> `umka/kiosks/+/status`, `umka/kiosks/+/heartbeat`,
> `umka/kiosks/+/system/heartbeat`, and `museum/+/iot/+/status`. One subscription,
> every kiosk. When you onboard a new kiosk with a new slug, the dashboard picks it
> up automatically — no code change — because `+` already matches it. That's the
> payoff of putting the id in the topic.

### `#` — multi-level wildcard

Matches that level **and everything below it**. Must be the **last** character of
the filter:

```
filter:  umka/kiosks/kiosk-1-1/#

matches: umka/kiosks/kiosk-1-1/status
         umka/kiosks/kiosk-1-1/commands/playback
         umka/kiosks/kiosk-1-1/system/heartbeat
         umka/kiosks/kiosk-1-1            (the parent level itself, edge case)
```

`umka/kiosks/#` matches every kiosk topic of every kiosk. `#` alone matches
*everything on the broker* — useful for debugging (lecture 14), dangerous in
production code (you'll receive firehoses you didn't plan for).

> **In Umka (gotcha):** the kiosk ACL grants `topic read
> umka/kiosks/+/commands/#` to the `kiosk` user — the `#` lets one grant cover
> `commands/app`, `commands/playback`, `commands/power`, and any future command
> sub-topic. Convenient, but it also means an ACL `#` is a broad grant; lecture 10
> covers why we still enumerate writes explicitly instead of `#`-ing them.

### Wildcard rules summary

| | `+` | `#` |
|---|---|---|
| Matches | exactly one level | this level and all below |
| Position | anywhere | last level only |
| Use in PUBLISH | ❌ never | ❌ never |
| Use in SUBSCRIBE | ✅ | ✅ |
| Example | `umka/kiosks/+/status` | `umka/kiosks/kiosk-1-1/#` |

## A design smell to avoid

If you find yourself wanting to subscribe and then `if (payload.type === 'status')`
to filter, your topic design is too coarse — the discriminator belongs in the
topic so the **broker** filters for you, in C, instead of every subscriber
filtering in JS after the fact. Conversely, if a subscriber needs three sibling
topics, that's what `+`/`#` are for; don't open three subscriptions when one
filter covers them.

## Lab

With a local broker (appendix B), in one terminal:

```bash
mosquitto_sub -h localhost -p 41883 -u guide-app -P "$PW" \
  -t 'umka/kiosks/+/status' -v
```

In another, publish as two different kiosks and watch both arrive on the one
subscription:

```bash
mosquitto_pub -h localhost -p 41883 -u kiosk -P "$PW" \
  -t 'umka/kiosks/kiosk-1-1/status' -m '{"state":"playing"}'
mosquitto_pub -h localhost -p 41883 -u kiosk -P "$PW" \
  -t 'umka/kiosks/pisateli/status' -m '{"state":"idle"}'
```

Then change the subscriber's filter to `umka/kiosks/kiosk-1-1/#` and publish to
`.../status` and `.../heartbeat` — both arrive. Switch back to `+/status` and only
status does. That muscle memory is worth more than any diagram.

---

Previous: [02 — The mental model](02-mental-model.md) ·
Next: [04 — Publish / subscribe mechanics](04-pub-sub-mechanics.md)
