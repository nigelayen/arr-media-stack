<img src="https://www.plex.tv/wp-content/themes/plex/assets/img/plex-logo.svg" alt="plex_logo" width="200"/>

# A Docker hosted Plex media stack
The Docker Compose configuration of the media stack in my homelab: requests, movie and TV automation, Usenet downloads, subtitles, transcoding, metadata and Plex streaming.

# Architecture Overview
```
                 ┌───────────────┐
                 │     Seerr     │
                 │ Requests UI   │
                 └──────┬────────┘
                        │
                        ▼
         ┌────────────────────────────┐
         │     Sonarr / Radarr        │
         │ TV & Movie Automation      │
         └───────────┬────────────────┘
                     │
                     ▼
            ┌────────────────┐
            │    Prowlarr    │
            │ Index Manager  │
            └────────┬───────┘
                     │
                     ▼
              ┌────────────┐
              │  SABnzbd   │
              │ Downloader │
              └─────┬──────┘
                    │
                    ▼
          ┌───────────────────┐
          │  Media Libraries  │
          │ Movies / TV       │
          └───────┬───────────┘
                  │
     ┌────────────┼─────────────┐
     ▼            ▼             ▼
┌────────┐  ┌──────────┐  ┌─────────┐
│ Plex   │  │ Bazarr   │  │ Tdarr   │
│ Stream │  │ Subtitles│  │ Transcode
└────────┘  └──────────┘  └─────────┘
                  │
                  ▼
            ┌──────────┐
            │ Kometa   │
            │ Metadata │
            └──────────┘
```

# Overall Configuration

The whole stack is one Compose file, running on a single Linux host.

| Area | Configuration |
|---|---|
| Networking | A `media-network` bridge network. Plex uses host networking. Seerr is on the project default network. |
| Storage | App config under `CONFIG_PATH`, libraries under `MEDIA_PATH`, and downloads, transcode cache and Plex data on `SSD_PATH` |
| Hardware transcoding | Intel Quick Sync through `/dev/dri`, using the `iHD` driver |
| Security | Every container sets `no-new-privileges:true` |
| Priority under memory pressure | Plex is protected; Tdarr, Tdarr Node, Bazarr and Kometa are stopped first |
| Restart | `unless-stopped`, except Sonarr and Radarr (`always`) |
| Image versions | `latest` tags |
| Settings and secrets | Supplied through `.env` |

# Containers

| Container | Purpose | Host port |
|---|---|---|
| [Seerr](#seerr) | Media request management for Plex users. | 5055 |
| [Sonarr](#sonarr) | TV show management and automation. | 7989 |
| [Radarr](#radarr) | Movie management and automation. | 7878 |
| [Prowlarr](#prowlarr) | Usenet indexer management for Sonarr and Radarr. | 9696 |
| [SABnzbd](#sabnzbd) | Usenet download client, with downloads on the SSD. | 8085 |
| [Bazarr](#bazarr) | Subtitle management for movies and TV. | 6767 |
| [Profilarr](#profilarr) | Quality profile management for Sonarr and Radarr. | 6868 |
| [Plex](#plex) | Media streaming server with Intel Quick Sync transcoding. | 32400 (host network) |
| [Tdarr](#tdarr) | Library analysis and transcoding server, with an internal node. | 8265 |
| [Tdarr Node](#tdarr-node) | Additional transcoding worker for Tdarr. | none |
| [Kometa](#kometa) | Plex metadata, collections and overlays, run daily at 03:30. | none |
| [UMTK](#umtk) | Upcoming movies and TV shows for Kometa, scheduled daily at 02:00. | 2120 |
| [Tautulli](#tautulli) | Plex monitoring and analytics. | 8111 |

## Seerr

Media request management for Plex users. Debug logging is on. The config path is fixed and does not follow `CONFIG_PATH`.

GitHub: [Seerr](https://github.com/seerr-team/seerr)

| Setting | Value |
|---|---|
| Image | `ghcr.io/seerr-team/seerr:latest` |
| Network | `project default` |
| Ports (host:container) | `5055:5055` |
| Volumes | `/opt/docker/seerr/config:/app/config` |
| Environment | `LOG_LEVEL=debug`<br>`TZ=${TZ}` |
| Restart policy | `unless-stopped` |
| Init process | enabled |
| Health check | public settings API, every 15s, 3 retries |

## Sonarr

TV show management and automation.

GitHub: [Sonarr](https://github.com/Sonarr/Sonarr), [LinuxServer.io image](https://github.com/linuxserver/docker-sonarr)

| Setting | Value |
|---|---|
| Image | `linuxserver/sonarr:latest` |
| Network | `media-network` |
| Ports (host:container) | `7989:8989` |
| Volumes | `${CONFIG_PATH}/sonarr:/config`<br>`${SSD_PATH}/downloads:/downloads`<br>`${MEDIA_PATH}/TV:/tv` |
| Environment | `PUID=${PUID}`<br>`PGID=${PGID}`<br>`TZ=${TZ}` |
| Restart policy | `always` |

## Radarr

Movie management and automation.

GitHub: [Radarr](https://github.com/Radarr/Radarr), [LinuxServer.io image](https://github.com/linuxserver/docker-radarr)

| Setting | Value |
|---|---|
| Image | `linuxserver/radarr:latest` |
| Network | `media-network` |
| Ports (host:container) | `7878:7878` |
| Volumes | `${CONFIG_PATH}/radarr:/config`<br>`${SSD_PATH}/downloads:/downloads`<br>`${MEDIA_PATH}/Movies:/movies` |
| Environment | `PUID=${PUID}`<br>`PGID=${PGID}`<br>`TZ=${TZ}` |
| Restart policy | `always` |

## Prowlarr

Usenet indexer management for Sonarr and Radarr.

GitHub: [Prowlarr](https://github.com/Prowlarr/Prowlarr), [LinuxServer.io image](https://github.com/linuxserver/docker-prowlarr)

| Setting | Value |
|---|---|
| Image | `lscr.io/linuxserver/prowlarr:latest` |
| Network | `media-network` |
| Ports (host:container) | `9696:9696` |
| Volumes | `${CONFIG_PATH}/prowlarr/data:/config` |
| Environment | `PUID=${PUID}`<br>`PGID=${PGID}`<br>`TZ=${TZ}` |
| Restart policy | `unless-stopped` |

## SABnzbd

Usenet download client, with downloads on the SSD. IPv6 is off. Gotify settings are passed in for notifications.

GitHub: [SABnzbd](https://github.com/sabnzbd/sabnzbd), [LinuxServer.io image](https://github.com/linuxserver/docker-sabnzbd)

| Setting | Value |
|---|---|
| Image | `lscr.io/linuxserver/sabnzbd:latest` |
| Network | `media-network` |
| Ports (host:container) | `8085:8080` |
| Volumes | `${SSD_PATH}/downloads:/downloads`<br>`${CONFIG_PATH}/sabnzbd/config:/config` |
| Environment | `PUID=${PUID}`<br>`PGID=${PGID}`<br>`TZ=${TZ}`<br>`HAS_IPV6=false`<br>`GOTIFY_URL=${GOTIFY_URL}`<br>`GOTIFY_TOKEN=${GOTIFY_TOKEN}`<br>`GOTIFY_INCLUDE_SAB_ENV=true`<br>`GOTIFY_SAB_ENV_KEYS=SAB_FINAL_NAME,SAB_CAT,SAB_STATUS,SAB_FAIL_MSG,SAB_BYTES,SAB_BYTES_DOWNLOADED,SAB_DOWNLOAD_TIME,SAB_PRIORITY,SAB_GROUP,SAB_NZO_ID,SAB_NOTIFICATION_PARAMETERS` |
| Restart policy | `unless-stopped` |

## Bazarr

Subtitle management for movies and TV.

GitHub: [Bazarr](https://github.com/morpheus65535/bazarr), [LinuxServer.io image](https://github.com/linuxserver/docker-bazarr)

| Setting | Value |
|---|---|
| Image | `lscr.io/linuxserver/bazarr:latest` |
| Network | `media-network` |
| Ports (host:container) | `6767:6767` |
| Volumes | `${CONFIG_PATH}/bazarr/config:/config`<br>`${MEDIA_PATH}/Movies:/movies`<br>`${MEDIA_PATH}/TV:/tv` |
| Environment | `PUID=${PUID}`<br>`PGID=${PGID}`<br>`TZ=${TZ}` |
| OOM score | 500 |
| Restart policy | `unless-stopped` |

## Profilarr

Quality profile management for Sonarr and Radarr.

GitHub: [Profilarr](https://github.com/Dictionarry-Hub/profilarr)

| Setting | Value |
|---|---|
| Image | `ghcr.io/dictionarry-hub/profilarr:latest` |
| Network | `media-network` |
| Ports (host:container) | `6868:6868` |
| Volumes | `${CONFIG_PATH}/profilarr:/config` |
| Environment | `TZ=${TZ}`<br>`PUID=${PUID}`<br>`PGID=${PGID}`<br>`UMASK=022`<br>`ORIGIN=${PROFILARR_ORIGIN}` |
| Restart policy | `unless-stopped` |

## Plex

Media streaming server with Intel Quick Sync transcoding. Plex Media Server itself is not open source. Uses Google DNS and the public release channel.

GitHub: [LinuxServer.io image](https://github.com/linuxserver/docker-plex)

| Setting | Value |
|---|---|
| Image | `lscr.io/linuxserver/plex:latest` |
| Network | host |
| Volumes | `${SSD_PATH}/plexms/config:/config`<br>`${MEDIA_PATH}/Movies:/movies`<br>`${MEDIA_PATH}/TV:/tv` |
| Environment | `PUID=${PUID}`<br>`PGID=${PGID}`<br>`TZ=${TZ}`<br>`PLEX_CLAIM=${PLEX_CLAIM}`<br>`LIBVA_DRIVER_NAME=iHD`<br>`VERSION=public` |
| Devices | `/dev/dri/renderD128:/dev/dri/renderD128` |
| DNS | `8.8.8.8`<br>`8.8.4.4` |
| Memory | 4G limit, 1G reserved |
| OOM score | -100 |
| Restart policy | `unless-stopped` |

## Tdarr

Library analysis and transcoding server, with an internal node. Authentication is on. Only the web UI port is published; the node connects over `media-network`.

GitHub: [Tdarr](https://github.com/HaveAGitGat/Tdarr)

| Setting | Value |
|---|---|
| Image | `ghcr.io/haveagitgat/tdarr:latest` |
| Network | `media-network` |
| Ports (host:container) | `8265:8265` |
| Volumes | `${CONFIG_PATH}/tdarr/server:/app/server`<br>`${CONFIG_PATH}/tdarr/configs:/app/configs`<br>`${CONFIG_PATH}/tdarr/logs:/app/logs`<br>`${MEDIA_PATH}:/media`<br>`${SSD_PATH}/transcode_cache:/temp` |
| Environment | `TZ=${TZ}`<br>`PUID=${PUID}`<br>`PGID=${PGID}`<br>`UMASK_SET=002`<br>`serverIP=0.0.0.0`<br>`serverPort=8266`<br>`webUIPort=8265`<br>`internalNode=true`<br>`inContainer=true`<br>`ffmpegVersion=7`<br>`nodeName=TdarrServer`<br>`auth=true`<br>`openBrowser=true`<br>`maxLogSizeMB=10`<br>`LIBVA_DRIVER_NAME=iHD`<br>`CHOWN_ON_STARTUP=false` |
| Devices | `/dev/dri:/dev/dri` |
| Memory | 6G limit, 2G reserved |
| OOM score | 500 |
| Restart policy | `unless-stopped` |

## Tdarr Node

Additional transcoding worker for Tdarr. Mapped node: it sees the same `/media` and `/temp` paths as the server. Starts after `tdarr`.

GitHub: [Tdarr](https://github.com/HaveAGitGat/Tdarr)

| Setting | Value |
|---|---|
| Image | `ghcr.io/haveagitgat/tdarr_node:latest` |
| Network | `media-network` |
| Volumes | `${CONFIG_PATH}/tdarr/configs:/app/configs`<br>`${CONFIG_PATH}/tdarr/logs:/app/logs`<br>`${MEDIA_PATH}:/media`<br>`${SSD_PATH}/transcode_cache:/temp` |
| Environment | `TZ=${TZ}`<br>`PUID=${PUID}`<br>`PGID=${PGID}`<br>`UMASK_SET=002`<br>`nodeName=TdarrNode1`<br>`serverIP=tdarr`<br>`serverPort=8266`<br>`inContainer=true`<br>`ffmpegVersion=7`<br>`nodeType=mapped`<br>`priority=-1`<br>`maxLogSizeMB=10`<br>`pollInterval=2000`<br>`startPaused=false`<br>`LIBVA_DRIVER_NAME=iHD`<br>`CHOWN_ON_STARTUP=false`<br>`apiKey=${TDARR_API_KEY}` |
| Devices | `/dev/dri:/dev/dri` |
| Memory | 6G limit, 2G reserved |
| OOM score | 500 |
| Restart policy | `unless-stopped` |

## Kometa

Plex metadata, collections and overlays, run daily at 03:30.

GitHub: [Kometa](https://github.com/Kometa-Team/Kometa), [LinuxServer.io image](https://github.com/linuxserver/docker-kometa)

| Setting | Value |
|---|---|
| Image | `lscr.io/linuxserver/kometa:latest` |
| Network | `media-network` |
| Volumes | `${CONFIG_PATH}/kometa/config:/config:rw` |
| Environment | `PUID=${PUID}`<br>`PGID=${PGID}`<br>`TZ=${TZ}`<br>`KOMETA_CONFIG=/config/config.yml`<br>`KOMETA_RUN=False`<br>`KOMETA_TIME=03:30` |
| OOM score | 500 |
| Restart policy | `unless-stopped` |

## UMTK

Upcoming movies and TV shows for Kometa, scheduled daily at 02:00. Writes into the Kometa config folder.

GitHub: [UMTK](https://github.com/netplexflix/Upcoming-Movies-TV-Shows-for-Kometa)

| Setting | Value |
|---|---|
| Image | `netplexflix/umtk:latest` |
| Network | `media-network` |
| Ports (host:container) | `2120:2120` |
| Volumes | `${CONFIG_PATH}/umtk/config:/app/config`<br>`${CONFIG_PATH}/umtk/video:/video`<br>`${CONFIG_PATH}/kometa/config:/app/kometa`<br>`${MEDIA_PATH}/umtk/movies:/umtkmovies`<br>`${MEDIA_PATH}/umtk/tv:/umtktv` |
| Environment | `CRON=0 2 * * *`<br>`DOCKER=true`<br>`TZ=${TZ}`<br>`PUID=${PUID}`<br>`PGID=${PGID}` |
| Extra hosts | `host.docker.internal:host-gateway` |
| Restart policy | `unless-stopped` |

## Tautulli

Plex monitoring and analytics.

GitHub: [Tautulli](https://github.com/Tautulli/Tautulli)

| Setting | Value |
|---|---|
| Image | `ghcr.io/tautulli/tautulli:latest` |
| Network | `media-network` |
| Ports (host:container) | `8111:8181` |
| Volumes | `${CONFIG_PATH}/tautulli:/config` |
| Environment | `PUID=${PUID}`<br>`PGID=${PGID}`<br>`TZ=${TZ}` |
| Restart policy | `unless-stopped` |

# Repository Layout

| File | Purpose |
|---|---|
| `docker-compose.yaml` | All services, ports, volumes and resource limits |
| `.env.example` | Every variable the compose file needs |

This repository holds the container definitions only. Application settings and data are not tracked because they contain keys and tokens (see [Restore or configure the apps](#5-restore-or-configure-the-apps)).

# Recreate the Stack

## 1. Prepare the host

- Linux with Docker Engine and the Compose plugin
- Intel iGPU enabled in the BIOS (Plex and Tdarr use Quick Sync; `/dev/dri/renderD128` must exist)
- A media volume, and an SSD volume for downloads, transcode cache and Plex data

## 2. Clone and configure

```bash
git clone https://github.com/nigelayen/arr-media-stack.git
cd arr-media-stack
cp .env.example .env
chmod 600 .env
```

Fill in `.env`.

## 3. Create the folders

Create them before the first start, otherwise Docker creates them owned by root. This changes ownership of the listed folders only, not their contents.

```bash
set -a; . ./.env; set +a

dirs=(
  "$CONFIG_PATH"/{bazarr/config,kometa/config,tautulli,sabnzbd/config,prowlarr/data,profilarr,sonarr,radarr}
  "$CONFIG_PATH"/tdarr/{server,configs,logs}
  "$CONFIG_PATH"/umtk/{config,video}
  /opt/docker/seerr/config
  "$SSD_PATH"/{downloads,transcode_cache,plexms/config}
  "$MEDIA_PATH"/{Movies,TV,umtk/movies,umtk/tv}
)
sudo mkdir -p "${dirs[@]}"
sudo chown "$PUID:$PGID" "${dirs[@]}"
```

Seerr's path is fixed at `/opt/docker/seerr/config` whatever `CONFIG_PATH` is, and its image runs as user 1000.

If you have backups, restore them into these folders now, keeping file ownership.

## 4. Start

```bash
docker compose config -q
docker compose up -d
docker compose logs -f
```

## 5. Restore or configure the apps

With a backup of `CONFIG_PATH`, `/opt/docker/seerr` and `SSD_PATH/plexms`, the apps come back configured. Without one, set up each app in its web UI and connect them as follows.

Services on `media-network` reach each other by service name and container port. Seerr is not on that network and Plex uses host networking, so use the host's address and published port to reach Plex, or to reach anything from Seerr.

| From | To | Address |
|---|---|---|
| Sonarr, Radarr | SABnzbd | `sabnzbd:8080` |
| Prowlarr | Sonarr | `sonarr:8989` |
| Prowlarr | Radarr | `radarr:7878` |
| Bazarr, Profilarr | Sonarr, Radarr | `sonarr:8989`, `radarr:7878` |
| Seerr | Sonarr, Radarr, Plex | `<host>:7989`, `<host>:7878`, `<host>:32400` |
| Tautulli, Kometa | Plex | `<host>:32400` |

- **SABnzbd:** add `sabnzbd` to the host whitelist, or Sonarr and Radarr are refused. Set download folders under `/downloads`. Gotify notification scripts are not included in this repository.
- **Sonarr, Radarr:** root folders are `/tv` and `/movies`.
- **Tdarr:** create an API key in the web UI, put it in `.env` as `TDARR_API_KEY`, then run `docker compose up -d tdarr-node`. Libraries are under `/media`, the cache is `/temp`.
- **Kometa:** needs `config.yml` in `CONFIG_PATH/kometa/config` ([documentation](https://kometa.wiki)).
- **UMTK:** needs its configuration in `CONFIG_PATH/umtk/config`.

# Maintenance

Update one service at a time. Recreating Plex drops active streams, and recreating Tdarr or SABnzbd interrupts running jobs.

```bash
docker compose pull <service>
docker compose up -d <service>
```

Images use the `latest` tag, so a rebuild gets current versions, which may not match an older backup.

# Security

Keep these ports off the public internet. Use a VPN or an authenticating reverse proxy for remote access, and enable authentication in each app.

# Disclaimer
This project is intended for educational and personal media management purposes only. Users are responsible for complying with local laws and service terms.
