# streamiso-packaging

Install [StreamISO](https://github.com/getstreamiso/streamiso) with Docker Compose. The compose file runs the
official images; nothing is built or installed on the machine besides Docker.

| Service | Image | Source |
|---|---|---|
| `catalog` | `ghcr.io/getstreamiso/streamiso` | [streamiso](https://github.com/getstreamiso/streamiso) (with [streamiso-web](https://github.com/getstreamiso/streamiso-web) inside) |
| `player` | `ghcr.io/getstreamiso/streamiso-player` | [streamiso-player](https://github.com/getstreamiso/streamiso-player) |

## Install

Requirements: Docker with Compose v2, and a folder of DVD, Blu-ray or audio CD images.

```sh
git clone https://github.com/getstreamiso/streamiso-packaging.git streamiso
cd streamiso
make env                     # asks for each setting and writes .env
docker compose pull && docker compose up -d
```

Then open `http://SERVER_IP:8080`. Without `make` (it needs a POSIX shell: Linux, macOS, WSL or Git Bash), copy
`.env.example` to `.env`, keep every line, and set at least `SERVER_IP`, one of the media folders and the two
passwords.

The settings are described in `.env.example` and in the
[configuration section](https://github.com/getstreamiso/streamiso#configuration-env) of StreamISO's README, which
also covers [Windows](https://github.com/getstreamiso/streamiso#running-on-windows), the
[TV apps](https://github.com/getstreamiso/streamiso#apps) and
[watching from another network](https://github.com/getstreamiso/streamiso#watching-from-another-network-tailscale).

## Update

```sh
git pull
make env                     # adds any new setting; the current values stay the defaults
docker compose pull && docker compose up -d
```

`STREAMISO_VERSION` in `.env` picks the image tag: a version, or `master` (the default until the first release)
for the latest build.

## Files

| File | What it is |
|---|---|
| `docker-compose.yml` | The two services, their ports and volumes |
| `.env.example` | Every setting with its default |
| `Makefile` | `make env`: writes `.env` with defaults detected on this machine (IP, Tailscale, free ports, media folders, CPU threads, locale, random passwords) |

`data/` (library edits, covers, caches) and `state/` (playback state) are created next to the compose file.
