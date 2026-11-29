# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Docker Compose definition of a Plex media stack. It is `docker-compose.yaml`, `.env.example` and a rebuild guide in `README.md`; there is no build, lint or test suite.

## Commands

```bash
docker compose config -q            # validate; needs a .env (copy .env.example)
docker compose up -d <service>      # recreate one service
docker compose logs -f <service>
docker compose pull <service>       # update, followed by up -d <service>
```

## This repo is public

It tracks the media stack's configuration only. Never commit secrets, real domains, IP addresses, usernames or host hardening notes: put the value in `.env` (gitignored) as a `${VAR}`, and add a placeholder to `.env.example`.

## Repo versus production

The live Compose file is edited on the homelab host, so compare before changing this copy, and do not copy this file over it. Access the host read-only: no `.env`, container environment variables or application data.

On the host, a bare `docker compose up -d` can recreate Plex and drop active streams, and recreating Tdarr or SABnzbd interrupts running jobs. Name the services.

## Architecture

Request flow: Seerr → Sonarr/Radarr → Prowlarr (indexers) → SABnzbd → media library, consumed by Plex, Bazarr, Tdarr and Kometa. Tautulli monitors Plex.

Couplings that span services:

- **Networking:** services join the `media-network` bridge and reach each other by service name on the container port, not the published host port (e.g. Sonarr is 8989 inside, 7989 on the host). Exceptions: `plex` uses host networking, and `seerr` declares no network, so it lands on the project default network and cannot resolve the other services by name.
- **Shared paths:** SABnzbd, Sonarr and Radarr all mount `${SSD_PATH}/downloads` at `/downloads`; changing one mount breaks imports. Library mount points differ by service: `/movies` and `/tv` for Plex, Bazarr and the arr apps, `/media` for Tdarr.
- **Tdarr:** `tdarr` (with an internal node) and `tdarr-node` must see identical `/media` and `/temp` paths (`nodeType=mapped`).
- **UMTK and Kometa:** UMTK writes into Kometa's config directory and into `${MEDIA_PATH}/umtk`.
- **Config locations:** mostly under `${CONFIG_PATH}`, but Seerr hardcodes `/opt/docker/seerr/config` and Plex keeps its config under `${SSD_PATH}/plexms`. The subfolder layout varies per service (`/config`, `/data` or none), so changing a path orphans existing app data.
- **Hardware transcoding:** Intel Quick Sync via `/dev/dri` with `LIBVA_DRIVER_NAME=iHD`. Plex maps only `renderD128`; both Tdarr services map the whole directory.
- **Resource priority:** Plex is protected (`oom_score_adj: -100`); Tdarr, Bazarr and Kometa are sacrificed first (`500`).

With compose changes, keep `.env.example` and the README's container sections, folder list and app connection table in step.
