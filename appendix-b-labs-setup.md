# Appendix B — Labs setup

The labs in lectures 03, 05, 06, 08, 10, 14, and 16 need a running broker and the
`mosquitto_pub` / `mosquitto_sub` CLIs. Below is a self-contained throwaway broker
you can break freely — it mirrors the course's running example (the kiosk-fleet
topics and roles) so every lab command works verbatim.

## Install the client tools

```bash
# Debian/Ubuntu
sudo apt-get install -y mosquitto-clients
# macOS
brew install mosquitto
```

This gives you `mosquitto_pub` and `mosquitto_sub`. You do **not** need the broker
package installed locally if you run the broker in Docker (below).

## A throwaway course broker

All the files below live under a `lab/` directory in this repo.

**`lab/docker-compose.yml`:**

```yaml
services:
  mosquitto:
    image: eclipse-mosquitto:2
    container_name: mqtt-course-broker
    ports:
      - "41883:1883"
      - "49001:9001"
    volumes:
      - ./mosquitto.conf:/mosquitto/config/mosquitto.conf
      - ./acl.conf:/mosquitto/config/acl.conf
      - ./passwd:/mosquitto/config/passwd
```

**`lab/mosquitto.conf`:**

```
listener 1883
protocol mqtt
listener 9001
protocol websockets
allow_anonymous false
password_file /mosquitto/config/passwd
acl_file /mosquitto/config/acl.conf
persistence false
```

**`lab/acl.conf`** — the roles used in the labs (the silent-drop lab in lecture 10
needs `kiosk` *without* command-write and `cms` *with* it):

```
user kiosk
topic write umka/kiosks/+/status
topic write umka/kiosks/+/heartbeat
topic write umka/kiosks/+/system/heartbeat
topic write umka/kiosks/+/ack
topic read  umka/kiosks/+/commands/#

user guide-app
topic read  umka/kiosks/#
topic read  museum/#

user cms
topic readwrite umka/kiosks/#
topic readwrite museum/#
topic read  $SYS/#
```

**Create the password file** (one-time; replace the passwords as you like):

```bash
cd lab
docker run --rm -it -v "$PWD":/work eclipse-mosquitto:2 \
  mosquitto_passwd -c -b /work/passwd kiosk    kioskpw
docker run --rm -it -v "$PWD":/work eclipse-mosquitto:2 \
  mosquitto_passwd     -b /work/passwd guide-app guidepw
docker run --rm -it -v "$PWD":/work eclipse-mosquitto:2 \
  mosquitto_passwd     -b /work/passwd cms      cmspw
```

**Run it:**

```bash
cd lab
docker compose up -d
```

**Set the passwords the labs expect:**

```bash
export PW=kioskpw     # for -u kiosk commands; use guidepw / cmspw for those roles
```

Now every lab command in the lectures works as written against
`-h localhost -p 41883`.

## Smoke test (do this before the first lab)

Two terminals:

```bash
# Terminal 1 — subscribe to everything as cms
mosquitto_sub -h localhost -p 41883 -u cms -P cmspw -t '#' -v

# Terminal 2 — publish a status as kiosk
mosquitto_pub -h localhost -p 41883 -u kiosk -P kioskpw \
  -t 'umka/kiosks/kiosk-1-1/status' -m '{"state":"playing"}'
```

Terminal 1 should print `umka/kiosks/kiosk-1-1/status {"state":"playing"}`. If it
does, you're ready. If it doesn't, you've just reproduced lecture 14's first
debugging step — check the role, the ACL, and the topic string, in that order.

## Recommended lab order

Do them in lecture order; each builds intuition for the next:

1. **Lecture 03** — wildcards: one `+/status` subscription catching multiple kiosks.
2. **Lecture 06** — retain: publish `-r`, subscribe *after*, see it arrive; clear with `-n`.
3. **Lecture 08** — will: `--will-*` flags, then ungraceful vs graceful disconnect.
4. **Lecture 10** — the silent drop: publish a command as `kiosk` (dropped) vs `cms` (delivered).
5. **Lecture 14** — `$SYS/#` health and `mosquitto_sub -t '#'` as your everyday debugger.

## Teardown

```bash
cd lab && docker compose down
```

Because the broker runs `persistence false`, nothing survives — the same posture
discussed in lecture 06. Spin it up again whenever you want to experiment.
