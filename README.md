# streamiso-packaging

Install [StreamISO](https://github.com/getstreamiso/streamiso) with Docker Compose. The compose file runs the
official images, which StreamISO's CI publishes: **StreamISO's source code is not needed**, and nothing is built or
installed on the machine besides Docker.

| Service | Image | Source |
|---|---|---|
| `catalog` | `ghcr.io/getstreamiso/streamiso` | [streamiso](https://github.com/getstreamiso/streamiso) (the library, the web page and the API) |
| `player` | `ghcr.io/getstreamiso/streamiso-player` | [streamiso-player](https://github.com/getstreamiso/streamiso-player) (libVLC, streamed over WebRTC and HLS) |

## Install

Requirements: Docker with Compose v2, and a folder of DVD, Blu-ray or audio CD images.

```sh
git clone https://github.com/getstreamiso/streamiso-packaging.git streamiso
cd streamiso
make env                     # asks for each setting and writes .env
docker compose pull && docker compose up -d
```

Without `make` (it needs a POSIX shell: Linux, macOS, WSL or Git Bash), copy `.env.example` to `.env`, keep every
line, and set at least `SERVER_IP` and `MEDIA_DIR`.

Without `git`, download these files instead of cloning them:

```sh
mkdir streamiso && cd streamiso
curl -fsSL https://github.com/getstreamiso/streamiso-packaging/archive/refs/heads/master.tar.gz | tar xz --strip-components=1
```

Then open `http://SERVER_IP:8080`. The first time, a short setup makes the administrator's account and the
libraries (the folders inside `MEDIA_DIR`, and of which kind); the rest (TMDB, video quality, how many sessions,
DVD languages, other
users, scheduled tasks) is in the app, under Account. StreamISO's README covers
[Windows](https://github.com/getstreamiso/streamiso#running-on-windows), the
[TV apps](https://github.com/getstreamiso/streamiso#apps) and
[watching from another network](https://github.com/getstreamiso/streamiso#watching-from-another-network-tailscale).

## Settings (`.env`)

| Setting | What it is |
|---|---|
| `SERVER_IP` | The IP browsers and TVs reach the server at; several separated by commas (e.g. LAN IP,Tailscale IP) |
| `MEDIA_DIR` | The folder with the disc images, seen read-only at `/media` |
| `TZ` | The time zone of the scheduled tasks' times of day (e.g. `America/Sao_Paulo`) |
| `CATALOG_PORT`, `PLAYER_PORT` | The library's port (8080) and the player's (8081). UDP 52000-52100 (video) and 7360 (apps finding the server) are fixed |
| `COMPOSE_PROFILES` | `dlna` also runs the `dlna` service: TVs find the server in their own player (Linux only, see [DLNA](https://github.com/getstreamiso/streamiso#dlna)) |
| `STREAMISO_VERSION` | The image tag: a version (`0.8.0`), `latest` (the newest version, the default) or `master` (the newest build, before it is released) |

## Graphics chip

On a Linux server with an Intel graphics chip, the player encodes the video on it, with far less CPU. The compose file
already hands it over, and a server without one works the same on the CPU. An installation from before this gets it with
the update below. StreamISO's README says [what it needs and how to check it](https://github.com/getstreamiso/streamiso#graphics-chip).

## Update

```sh
git pull
make env                     # adds any new setting; the current values stay the defaults
docker compose pull && docker compose up -d
```

Installed without `git`? Run the `curl` line above again in the same folder instead of `git pull`: `.env` and `data/`
stay as they are.

To choose when a new version comes in, set `STREAMISO_VERSION` to one (`0.8.1`) instead of `latest`. To go back, set the
one from before and update again; if the database says it is newer, restore the backup made before (Account > Backups).

## Files

| File | What it is |
|---|---|
| `docker-compose.yml` | The services, their ports and volumes (`dlna` only with its profile) |
| `.env.example` | Every setting with its default |
| `Makefile` | `make env`: writes `.env` with defaults detected on this machine (IP, Tailscale, free ports, time zone, media folder) |

`data/` (the database with accounts and edits, covers, backups) is created next to the compose file.
