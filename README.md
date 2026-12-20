🇬🇧 English | [🇪🇸 Español](README-ES.md)

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/97606fdc-3ba8-4f1f-92f3-443d7e64434c" />

# jellypi

Media center for Raspberry Pi 4 with automatic TV show and movie downloading.

**Stack:** Jellyfin · Sonarr · Radarr · Prowlarr · qBittorrent · Seerr · Gluetun · Tailscale · FlareSolverr  
**Watch on TV:** Jellyfin app on Chromecast with Google TV  
**Add content:** Seerr from your phone or laptop  
**Remote access:** Tailscale — no open ports required  
**VPN:** Gluetun + PIA (OpenVPN) — all qBittorrent traffic goes through the VPN

---

## Required hardware

- Raspberry Pi 4 (4GB or 8GB)
- 32GB microSD — High Endurance recommended (Samsung PRO Endurance or SanDisk High Endurance)
- 2TB external USB HDD formatted as ext4
- Ethernet cable to router (recommended) or WiFi
- Powered USB hub if the HDD has no external power supply

---

## 1. Prepare the microSD

Use **Raspberry Pi Imager**: [raspberrypi.com/software](https://raspberrypi.com/software)

- **Device:** Raspberry Pi 4
- **OS:** Raspberry Pi OS Lite (64-bit) — under "Raspberry Pi OS (other)"
- **Storage:** your microSD

Open **Edit Settings** (⚙️) before flashing:

```
Hostname:   jellypi
Username:   pi
SSH:        Enable — Use password authentication
WiFi:       leave empty (use ethernet)
```

---

## 2. First SSH access

```bash
ssh pi@jellypi.local
```

If `jellypi.local` doesn't resolve, find the Pi's IP in your router.

`setup.sh` installs a jellyPi ASCII banner as `/etc/motd` (`motd.txt` + `motd-setup.sh`). It also restricts `sshd`'s `AcceptEnv` to `LANG`, so the `LC_*` variables sent by a Mac terminal (e.g. `LC_CTYPE=UTF-8`, which is not a valid locale) don't trigger `bash: warning: setlocale` on login. On an already-installed Pi: `sudo ./motd-setup.sh` (banner) and, for `AcceptEnv`, `sudo sed -i 's/^AcceptEnv LANG LC_\* /AcceptEnv LANG /' /etc/ssh/sshd_config && sudo sshd -t && sudo systemctl reload ssh`.

---

## 3. System setup

```bash
sudo apt install -y git
git clone https://github.com/serginator/jellyPi ~/jellypi
cd ~/jellypi
cp env.example .env
nano .env
```

Run the setup script as root — it formats the HDD, installs Docker and log2ram, configures qBittorrent, and sets up the download schedule. Use `lsblk` to identify your HDD device when prompted.

> ⚠️ Setup formats the HDD. Select the correct device.

```bash
sudo bash setup.sh
sudo reboot
```

---

## 4. Start the services

```bash
cd ~/jellypi
docker compose up -d
docker compose ps
```

First run downloads ~1.5GB of images.

Once Sonarr and Radarr are up, run `post-setup.sh` to read their auto-generated API keys into `.env` and wire up Telegram notifications and decluttarr in one go (needs `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` and `QBITTORRENT_PASSWORD` already set in `.env` — skips whichever isn't configured):

```bash
chmod +x ~/jellypi/post-setup.sh && ~/jellypi/post-setup.sh
```

---

## 5. Configure the services

Replace `jellypi.local` with the Pi's IP if the hostname doesn't resolve.

### qBittorrent — `http://jellypi.local:8080`

Default credentials: `admin` / `adminadmin`  
(Check the log if they don't work: `docker compose logs qbittorrent | grep password`)

`setup.sh` applies all settings automatically. To edit manually:

```bash
nano /mnt/storage/config/qbittorrent/qBittorrent/qBittorrent.conf
docker compose restart qbittorrent
```

**Applied limits:**

| Setting | Value |
|---------|-------|
| Global connections | 200 |
| Connections per torrent | 40 |
| Active downloads | 4 |
| Active uploads (seeds) | 1 |
| Max upload slots | 4 |
| Upload speed limit | 1200 KiB/s |
| Max ratio | 0.2 (pause on completion) |

> Raised from the original conservative limits (50/10 connections, 500 KiB/s upload) after adding Gluetun: the VPN tunnel appears as a single connection to the home router (instead of one per peer), so router conntrack saturation is no longer a concern.

**Cron jobs** (installed by `setup.sh`). `gluetun`, `qbittorrent` and `decluttarr` run all day, every day:

| Time | Days | Action |
|------|------|--------|
| `@reboot` | — | `decluttarr-after-boot.sh` — restart `decluttarr` once Sonarr, Radarr and qBittorrent answer (decluttarr checks them only at startup and never retries) |
| `08:05` | daily | Daily reboot |
| `04:00` | Sun | `docker image prune -f` — remove untagged images left behind by container updates |

If torrent traffic hurts WiFi calls during work hours, pause the torrents without stopping the containers: add `0 8 * * 1-5 ~/jellypi/qbt.sh stop` and `0 18 * * 1-5 ~/jellypi/qbt.sh start` to the crontab.

> `qbt.sh` authenticates via API on each call — qBittorrent 5.x ignores the localhost auth bypass. Update the password in the script if you change it in qBittorrent.

**Daily reboot**: `08:05` — clears any stuck state (memory leaks, hung sockets) unattended. All containers come back after the reboot (`unless-stopped`). Installed by `setup.sh` via a sudoers rule scoped to `NOPASSWD: /usr/sbin/reboot` only (nothing else) for the main user, so the cron job doesn't need a password. Check with `sudo cat /etc/sudoers.d/<user>-reboot` and `crontab -l`.

In **Tools → Options → Downloads**, set Default Save Path to `/data/torrents`.

The `tv` and `movies` categories are created automatically by Sonarr/Radarr. For anime, add category `sonarr-anime` manually with save path `/data/torrents/anime`.

**Block executable files** (fake/malware releases sometimes show up disguised as episodes before the real air date — Sonarr can't detect these since the name looks legit and the size isn't always small). `setup.sh` applies this automatically on fresh installs. To edit manually, in **Tools → Options → Downloads → Excluded file names**, add:

```
*.exe
*.scr
*.bat
*.cmd
*.com
*.msi
*.js
*.vbs
*.jar
*.ps1
*.zipx
```

> Known bug in qBittorrent 5.0.x where this filter doesn't apply (fixed in later releases) — check your version under Help → About if it doesn't seem to work.

If a fake torrent slips through, remove it from **Sonarr → Activity → Queue** (trash icon → check "Blocklist") instead of deleting it directly in qBittorrent — this blocklists that specific release so Sonarr doesn't grab it again, and immediately searches for another source. The episode stays monitored either way, so Sonarr will pick up the real release automatically once it airs.

### Sonarr — `http://jellypi.local:8989`

On first access: **Authentication Required → Disabled for Local Addresses**.

1. **Settings → Media Management → Root Folders:** add `/data/media/tv` and `/data/media/anime`
2. **Settings → Download Clients → + → qBittorrent:** Host `gluetun`, Port `8080`, Category `tv`
3. Copy the **API Key** from Settings → General

**Anime:**

- Set **Series Type = Anime** before saving — enables absolute numbering and correct Nyaa.si searches
- Use `/data/media/anime` as Root Folder
- If a series shows "No results found", use **Interactive Search** to diagnose
- Set **Monitored = No** on already-watched episodes to avoid re-downloading

**Custom Formats** (Settings → Custom Formats → +, Release Title condition, regex, case insensitive):

| Custom Format | Regex | Score |
|---|---|---|
| `Dub` | `english.?dub\|\[dub\]\|dubbed` | `-10000` |
| `Hardcoded Subs` | `dubbed\|hardcoded\|hard.?sub\|hcsub\|\bhs\b` | `-10000` |
| `Trusted Anime Groups` | `subsplease\|erai.raws\|kawaiika.raws` | `+100` |

**Global Release Profile** (Settings → Profiles → Release Profiles, no tags): `post-setup.sh` creates it with `Must Not Contain` = `English Dub`, `Dub]`, `SUBFRENCH` and `AV1` (rejects any release with those texts, case insensitive). `AV1` is blocked because the Pi 4 has no AV1 hardware decoding: transcoding it on the CPU runs below real time and playback stutters. To ignore another text, add it to `SONARR_IGNORED` in `post-setup.sh` and re-run it (idempotent).

Bazarr adds Spanish subtitles automatically — don't filter by "spanish" on Nyaa.

**Quality Definitions** (Settings → Quality) — set size limits for `Bluray-1080p`:

| Field | Value |
|---|---|
| Preferred | `50` MB/min |
| Max | `70` MB/min |

This keeps episodes under ~4 GB even for 60-minute episodes (70 MB/min × 60 min = 4.2 GB).

**Quality Profile** — enable `Bluray-1080p`, order from best to worst:

| Quality | Status |
|---|---|
| `Bluray-1080p` | ✅ |
| `WEB-DL-1080p` | ✅ |
| `WEBRip-1080p` | ✅ |
| `Remux-1080p` | ❌ |
| `Remux-2160p` | ❌ |
| `Bluray-2160p` | ❌ |

### Radarr — `http://jellypi.local:7878`

1. **Settings → Media Management → Root Folders:** add `/data/media/movies`
2. **Settings → Download Clients → + → qBittorrent:** Host `gluetun`, Port `8080`, Category `movies`
3. Copy the **API Key** from Settings → General

**Quality Definitions** (Settings → Quality) — set size limits for `Bluray-1080p`:

| Field | Value |
|---|---|
| Preferred | `80` MB/min |
| Max | `100` MB/min |

This caps BluRay encodes at ~12 GB for a 2-hour movie. Remux files (200+ MB/min) are rejected automatically.

**Quality Profile** — enable `Bluray-1080p`, disable oversized formats, order from best to worst:

| Quality | Status | Typical size |
|---|---|---|
| `Bluray-1080p` | ✅ | 4-12GB |
| `WEB-DL-1080p` | ✅ | 2-8GB |
| `WEBRip-1080p` | ✅ | 2-8GB |
| `Remux-1080p` | ❌ | 20-50GB |
| `Remux-2160p` | ❌ | 40-80GB |
| `Bluray-2160p` | ❌ | 40-80GB |

Radarr picks `Bluray-1080p` first when available; falls back to `WEB-DL-1080p`.

### Prowlarr — `http://jellypi.local:9696`

1. **Settings → Apps → + → Sonarr:** Prowlarr `http://prowlarr:9696`, Sonarr `http://sonarr:8989`, API Key
2. **Settings → Apps → + → Radarr:** Prowlarr `http://prowlarr:9696`, Radarr `http://radarr:7878`, API Key
3. **Indexers → + → Add Indexer**

Recommended indexers:

| Indexer | URL | For |
|---------|-----|-----|
| YTS | `https://yts.gg/` | Movies |
| The Pirate Bay | (first URL in list) | General |
| EZTV | (first URL in list) | TV Shows |
| Nyaa.si | `https://nyaa.si` | Anime |
| AnimeTosho | `https://animetosho.org` | Anime |

> 1337x is blocked at TCP level from Pi IPs — FlareSolverr cannot help. Nyaa.si and AnimeTosho have no aggressive Cloudflare.

**FlareSolverr** bypasses Cloudflare browser challenges for indexers that need it (e.g. EZTV):

1. **Settings → Indexers → Proxies → +** → FlareSolverr → Host `http://flaresolverr:8191` → tag `flaresolverr`
2. On each affected indexer, set the same tag `flaresolverr` in the **Tags** field

When adding Nyaa.si, verify **Settings → Apps → Sonarr → Sync Categories** includes anime categories (`Anime - English Translated`, `Anime - Raw`, etc.).

### Jellyfin — `http://jellypi.local:8096`

Add libraries in the first-run wizard:
- **Movies** → `/data/media/movies`
- **TV Shows** → `/data/media/tv`
- **Anime** → `/data/media/anime`

Hardware acceleration (Pi 4): **Dashboard → Playback → Transcoding → Video4Linux2 (V4L2)**

#### Live TV (free IPTV)

`iptv-setup.sh` configures Jellyfin's built-in Live TV with a free M3U
channel list and matching XMLTV EPG, both from
[TDTChannels](https://www.tdtchannels.com/) (Spanish free-to-air channels:
national generalistas — La 1, La 2, 24h... — plus every región's
autonómicas, and many local/international channels). Requires
`JELLYFIN_API_KEY` and `STORAGE` in `.env` (Dashboard → API Keys → +):

```bash
./iptv-setup.sh
```

TDTChannels' raw list includes several mirror URLs per channel under the
same id (so a naive import would show duplicated channels); the script
downloads it, keeps only the primary URL per channel, and writes the result
to a local file inside Jellyfin's config volume, which is what the tuner
points to. The M3U and EPG share the same channel-id scheme, so Jellyfin
matches them automatically — no custom name-matching needed, unlike a
first attempt with [iptv-org](https://github.com/iptv-org/iptv) +
[epgshare01](https://epgshare01.online/), which used incompatible id
schemes and had dead/DRM-protected streams for some RTVE channels (La 1 in
particular). Live TV streams are relayed as-is (no transcoding needed in
most cases), so the Pi handles playback comfortably; refreshing the full
guide the first time can take a few minutes since it processes a large
XMLTV file. Idempotent — safe to re-run any time to refresh the channel
list and guide.

The script also adds a second, independent M3U tuner, "Pluto TV España",
with the full Pluto TV Spain lineup (themed movie/series/anime channels...)
plus One Piece, filtered from the [iptv-org](https://github.com/iptv-org/iptv)
list by tvg-id (`@ES` / Pluto streams). No matching EPG — iptv-org/epg's
guide for these needs a scraper (a container + cron + manual channel↔site
mapping by name) instead of a static file, so it isn't wired in; these
channels show up in Jellyfin without program info.

**Why the base list wasn't switched to `iptv-org`
(`countries/es.m3u`/`languages/spa.m3u`)**: evaluated and discarded.
`languages/spa.m3u` doesn't work (mixes any Spanish-speaking country, not
just Spain). `countries/es.m3u` has fewer channels than TDTChannels (336 vs
442) and reproduces the same already-discarded La 1 problem (its URL still
returns 403 today). On top of that, its EPG would require the
[iptv-org/epg](https://github.com/iptv-org/epg) Docker container with
scheduled scraping and manual channel↔site name matching — exactly the
complexity TDTChannels avoids by sharing an id scheme between M3U and EPG.
Conclusion: TDTChannels remains the best base; iptv-org is only used for
the Pluto TV add-on, which doesn't compete with it.

#### Jellyfin plugins

Three plugins extend Jellyfin. To install them from scratch, add
`TMDB_API_KEY` to `.env` (free key at themoviedb.org) and run:

```bash
./jellyfin-plugins-setup.sh
```

The script adds the repositories, installs the three plugins via API, pre-writes
their configuration, and restarts Jellyfin. Fully automated, no manual steps.

| Plugin | Repository | Purpose |
|--------|------------|---------|
| **File Transformator** | iamparadox.dev | Rename/transform media files |
| **SeerrFin** | github.com/varunaditya-plus/SeerrFin | Embeds Seerr inside Jellyfin UI (search, requests, trending) |
| **Intro Skipper** | intro-skipper.org | Detects intros and credits in series and shows a "Skip" button (needs Jellyfin 12.0+; uses Jellyfin's ffmpeg, already in the image) |

Intro Skipper needs no configuration. It analyzes episodes with the scheduled
task **Detect and Analyze Media Segments** (Dashboard → Scheduled Tasks).
The analysis reads and processes the audio of every episode: on the whole
library it is heavy for the Pi. The script moves its daily run to 03:00
(the default, 00:00, collides with RomM's nightly scan). To run it by hand,
do it while Jellyfin is idle.

### Bazarr — `http://jellypi.local:6767`

1. **Settings → Providers → + → OpenSubtitles.com**
2. **Settings → Languages → + Add New Profile:** Spanish, Always — set as default for Series and Movies
3. **Settings → Sonarr:** host `sonarr`, port `8989`, API Key
4. **Settings → Radarr:** host `radarr`, port `7878`, API Key
5. **Settings → Jellyfin:** host `jellyfin`, port `8096`, API Key (Dashboard → API Keys → +)

### Seerr — `http://jellypi.local:5055`

1. Sign in with Jellyfin
2. Connect Sonarr (`http://sonarr:8989`) and Radarr (`http://radarr:7878`) with their API Keys

**Anime profile:** add a second Sonarr server in **Settings → Services → Sonarr → Add Sonarr Server** with the same config but Root Folder `/data/media/anime`, **Anime Series Type** on, and **Is Default for Anime** on.

> If you see ⚠️ on aired episodes after adding a series, click 🔍 on each to force a search — indexers may not be synced yet.

### Uptime Kuma — `http://jellypi.local:3001`

Choose SQLite on first run. Add one HTTP(s) monitor per service:

| Service | URL |
|---------|-----|
| Jellyfin | `http://jellyfin:8096` |
| Seerr | `http://seerr:5055` |
| Sonarr | `http://sonarr:8989` |
| Radarr | `http://radarr:7878` |
| Prowlarr | `http://prowlarr:9696` |
| qBittorrent | `http://gluetun:8080` |
| Bazarr | `http://bazarr:6767` |

> qBittorrent no longer stops on weekdays, so it needs no Uptime Kuma maintenance window. If you created the old `08:00 - 18:00` one, delete it.

### Homepage (dashboard) — `http://jellypi.local:3000`

A single page with a link + live stats for every service (queue sizes, disk space, now playing...), so you don't need to remember every port.

Run once Sonarr, Radarr and Prowlarr have started at least once:

```bash
chmod +x ~/jellypi/homepage-setup.sh && ~/jellypi/homepage-setup.sh
```

This reads the API keys already in `.env`/generated by Sonarr/Radarr/Prowlarr and writes `services.yaml`, `widgets.yaml` and `settings.yaml` into `$STORAGE/config/homepage`. Jellyfin, Seerr, Bazarr and Tailscale are added as plain links by default (their keys aren't auto-generated) — to get widgets for them too:

| Service | Where to get the key | `.env` variable(s) |
|---------|----------------------|---------------------|
| Jellyfin | Dashboard → API Keys → + | `JELLYFIN_API_KEY` |
| Seerr | Settings → General → API Key | `SEERR_API_KEY` |
| Bazarr | Settings → General → API Key | `BAZARR_API_KEY` |
| Tailscale | [Access token](https://login.tailscale.com/admin/settings/keys) + [device ID](https://login.tailscale.com/admin/machines) (select the Pi → Machine Details → ID) | `TAILSCALE_API_KEY` + `TAILSCALE_DEVICE_ID` |

The Jellyfin widget shows total movies/series/episodes and now playing — it can't split anime out separately since Jellyfin counts by item type across the whole server, not per-library. Bazarr shows missing episodes/movies counts.

Add whichever keys you want to `.env`, then re-run:

```bash
./homepage-setup.sh
docker compose restart homepage
```

(`docker compose up -d` isn't enough — like decluttarr, it won't pick up changes to a bind-mounted file without a real restart.)

#### Theme

Set `HOMEPAGE_THEME=cyberpunk` in `.env` for a neon/dark look (accent color + scanline overlay + glowing headings/links), then re-run `./homepage-setup.sh` and `docker compose restart homepage`. Leave it unset (or anything else) for the default look.

### RomM (optional) — `http://jellypi.local:8085`

ROM manager with covers, metadata and in-browser emulation (emulation runs on the client, not on the Pi). Opt-in via the `romm` compose profile: it only starts when `.env` has `COMPOSE_PROFILES=romm`.

ROMs live in `/mnt/storage/data/roms/<platform>/` and **each folder name must be RomM's platform slug** (`genesis`, `psx`, `tg16`, `sms`… — [list](https://docs.romm.app/latest/platforms/supported-platforms/)). Multi-disc games go in their own folder with the discs and an `.m3u`.

```bash
./romm-setup.sh          # generates secrets in .env, enables the profile, creates the dirs
docker compose up -d     # ~1-2 min the first time (MariaDB)
```

Unavoidable manual step (RomM has no API for it): open the web UI, create the admin user in the wizard and run the first scan. Recommended sources are ScreenScraper + RetroAchievements: create a free account on each and set `SCREENSCRAPER_USER`/`SCREENSCRAPER_PASSWORD` and `RETROACHIEVEMENTS_API_KEY` (retroachievements.org → Settings → Keys → Web API Key) in `.env` before `docker compose up -d`. Without accounts, metadata and covers still work through Hasheous; `IGDB_CLIENT_ID/SECRET` is optional. Then `./homepage-setup.sh` + `docker compose restart homepage` for the dashboard card. `backup.sh` excludes `resources` and `redis` (a Complete scan regenerates them). RomM + MariaDB RAM use is not measured on this Pi: check with `free -m`, and remove `COMPOSE_PROFILES=romm` if Jellyfin suffers.

### Portainer

Homepage has no way to restart/stop containers from its own cards (an acknowledged, out-of-scope limitation of the project) — **Portainer** (`http://jellypi.local:9000`) covers that, with its own card in Homepage's "System" section: container manager with start/stop/restart buttons, logs and a per-container console. On first boot, create the admin account from the browser (username/password of your choice).

Add to `.env` (optional, enables Homepage's widget with the running/stopped count):

```
# After creating the admin account in Portainer: Settings → API access tokens → Add
PORTAINER_API_KEY=
```

Then `docker compose up -d portainer` and, if you added `PORTAINER_API_KEY`, re-run `./homepage-setup.sh` + `docker compose restart homepage`.

> ⚠️ Gives full control over the Pi's Docker — equivalent to SSH access as `pi` (can stop/start any container). Only reachable from your LAN/Tailscale; never expose this port to the internet.

### Gluetun (VPN)

Routes all qBittorrent traffic through PIA. Tailscale and the rest of the stack are unaffected.

Add to `.env`:

```
PIA_USER=your_pia_username
PIA_PASSWORD=your_pia_password
PIA_SERVER_REGION=Netherlands
```

```bash
docker compose up -d gluetun
docker compose up -d qbittorrent
```

> Always restart qBittorrent after restarting Gluetun — it shares Gluetun's network namespace.  
> PIA only supports OpenVPN in Gluetun (not WireGuard).

Verify the VPN is active:

```bash
docker exec gluetun wget -qO- https://ipinfo.io/ip
```

Measure VPN speed:

```bash
docker exec gluetun wget -O /dev/null https://speed.cloudflare.com/__down?bytes=10000000 2>&1 | tail -1
```

Benchmark all configured regions and apply the fastest:

```bash
chmod +x ~/jellypi/pia-benchmark.sh && ~/jellypi/pia-benchmark.sh
```

The script comes with a preset list of low-latency regions in the `REGIONS` variable at the top of `pia-benchmark.sh`. Edit that variable to test different regions.

### Tailscale (remote access)

Add to `.env`:

```
TS_AUTHKEY=tskey-auth-xxxxxxxxxxxx
```

Generate the key at [tailscale.com/admin/settings/keys](https://tailscale.com/admin/settings/keys) — mark as **Reusable**.

```bash
docker compose up -d tailscale
docker exec tailscale tailscale status
```

The Pi appears as `jellypi` in [tailscale.com/admin/machines](https://tailscale.com/admin/machines) with a `100.x.x.x` IP. Use `http://100.x.x.x:<port>` to access services remotely.

### Decluttarr and Unpackerr (no UI)

Require these variables in `.env`:

```
SONARR_API_KEY=        # Settings → General → API Key in Sonarr
RADARR_API_KEY=        # Settings → General → API Key in Radarr
QBITTORRENT_PASSWORD=  # your qBittorrent password
PIA_USER=              # Private Internet Access username
PIA_PASSWORD=          # Private Internet Access password
```

`post-setup.sh` (see [step 4](#4-start-the-services)) fills in `SONARR_API_KEY`/`RADARR_API_KEY` automatically and configures decluttarr — the rest of this section only applies if you need to redo it manually.

Restrict `.env` permissions:

```bash
chmod 600 ~/jellypi/.env
```

- **Decluttarr** — removes stalled torrents and blocklists them in Sonarr/Radarr
- **Unpackerr** — extracts `.rar` files and notifies Sonarr/Radarr to import

Decluttarr v2+ dropped support for per-service environment variables — it now reads a mounted `config.yaml` instead. Run this once Sonarr/Radarr have started at least once and `.env` has the real API keys:

```bash
chmod +x ~/jellypi/decluttarr-setup.sh && ~/jellypi/decluttarr-setup.sh
docker compose restart decluttarr
```

Re-run it whenever the API keys or qBittorrent password in `.env` change.

### Diun + container update manager

Diun watches the registry of every service image; `update-containers.py` (cron) turns what Diun finds into Telegram approval messages and applies the updates. Nothing is updated without your approval, except same-version rebuilds (below). Reuses `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` from `.env`. Diun checks daily at 6am (`DIUN_WATCH_SCHEDULE`). Installed by `update-setup.sh` (called from `post-setup.sh` when the Telegram variables are set; safe to re-run).

**Diun: new versions only, no rebuild noise.** All services use `:latest`, and watching that tag by digest fires on every rebuild (base-image bumps, packaging tweaks) even when the app version is unchanged. So Diun does not watch `:latest`: `diun/images.yml` lists each image with a tag filter (`include_tags`) that matches only release tags (`version-<x>` for `lscr.io/linuxserver/*`, `vX.Y.Z` / `X.Y.Z` for the rest) and reports only tags it has never seen. Instead of notifying Telegram itself, Diun appends each new tag to a queue (`diun/notify.sh` → `/data/new-tags.txt` in the diun container).

- **New service → add an entry to `diun/images.yml`.** Images are not auto-discovered from the compose file. Diun re-reads the file on every scan; no restart needed.
- Diun is silent on its first scan **only if its database is empty**. With an existing database, a new entry (or the first deploy of this setup) queues every matching tag. `update-containers.py` treats a burst of more than 15 tags as a seeding scan: it drops them and sends one info message. It also ignores pre-release tags (`unstable`, `nightly`, `beta`, `rc`…) and proposes only the newest tag per service. The first scan takes several minutes (one manifest per matching tag).
- Docker Hub images are limited to the 3 newest tags (`max_tags`) to stay under Docker Hub's anonymous pull limit.

**New version → approval by Telegram.** `update-containers.py poll` runs every minute (cron) and, while a message is waiting for an answer, listens to Telegram for ~55 s. For each queued tag it sends a message with the version jump (patch / minor / MAJOR), risk keywords found in the release notes (breaking, deprecated, removed, migrate…), whether the notes mention security fixes, a link, and **✅ Actualizar / ⏭ Omitir** buttons. After you press ✅ (it reacts in 1-2 seconds, with an "Aprobada: actualizando…" toast):

1. Per-service config backup to `backups/auto/<service>-<date>.tar.gz` (last 2 kept). It does not use `sudo` (cron cannot): it reads the config dirs through a helper container, so root-owned dirs work too. Only the services being updated are stopped, not the whole stack like `backup.sh`.
2. Pull, recreate, and wait for the service's health check (Jellyfin takes ~5 min). `gluetun` always takes `qbittorrent` with it; `decluttarr` is restarted afterwards.
3. If the health check fails: previous image restored; for a version bump the previous config too (the failed one is kept as `<dir>.failed-<date>`). The Telegram report says what happened.
4. Services that were stopped by hand get the new image but stay stopped.

The risk keywords are a hint, **not a guarantee** that there are no breaking changes (Jellyfin 12 changed its auth header with no keyword in sight). The backup and the rollback are the safety net.

**Same-version rebuilds → automatic, Sunday 09:00.** Every linuxserver service is pinned to its `version-<app version>` tag with `<SERVICE>_TAG` in `.env` (e.g. `SONARR_TAG=version-4.0.20.3014`; `update-setup.sh` writes them from the running containers). That tag moves to the latest *rebuild of the same version*, so a pull can only bring base-image/security patches, never a new app version. `update-containers.py rebuilds` pulls them and, if anything changed, applies it with the same backup/health/rollback steps and reports on Telegram (silent when nothing changed). Sunday 09:00 is after the 08:05 reboot and the 04:00 image prune. Approving a version bump moves the pin. Other images (`gluetun`, `tailscale`, …) are not pinned: they only change through an approval.

Useful commands (on the Pi, in `~/jellypi`):
```bash
./update-containers.py status                     # running versions + pending approvals
./update-containers.py apply sonarr               # update now, no approval step
./update-containers.py rebuilds --quiet           # run the weekly job by hand, no Telegram
tail -f /mnt/storage/config/update-bot/update.log
```
Only the chat in `TELEGRAM_CHAT_ID` can press the buttons — keep it a private chat with the bot. Optional `GITHUB_TOKEN` in `.env` raises GitHub's anonymous rate limit (60 requests/hour) used to read release notes.

### Telegram notifications

Sonarr and Radarr notify content added to tracking and finished downloads (including upgrades) via their native Telegram integration — no custom bot needed. Uptime Kuma notifies check status changes the same way.

`post-setup.sh` (see [step 4](#4-start-the-services)) runs `telegram-setup.sh` automatically if `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` are already set in `.env` — the steps below are for the initial setup of those variables or to redo it manually.

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy the bot token
2. Message the bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` to find your `chat_id`
3. Add to `.env`:

```
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
```

4. Run the setup script from `~/jellypi` on the Pi to configure Sonarr and Radarr automatically:

```bash
chmod +x ~/jellypi/telegram-setup.sh && ~/jellypi/telegram-setup.sh
```


5. Configure Uptime Kuma manually (no simple REST API): Settings → Notifications → Add → **Telegram**, using the same Bot Token and Chat ID, then enable it on each monitor (or check "Apply on all existing monitors").

> Why Sonarr/Radarr instead of qBittorrent for download notifications: qBittorrent has no concept of "added to tracking" and its completion events only carry the raw torrent name, no series/movie metadata. Sonarr/Radarr notifications include title, season/episode or year, and quality.

---

## 6. Watch on Chromecast

Install the **Jellyfin** app from Google Play and add server `http://jellypi.local:8096`.

---

## Port reference

| Service      | Port |
|--------------|------|
| Jellyfin     | 8096 |
| Seerr        | 5055 |
| Sonarr       | 8989 |
| Radarr       | 7878 |
| Prowlarr     | 9696 |
| qBittorrent  | 8080 |
| Bazarr       | 6767 |
| Uptime Kuma  | 3001 |
| Homepage     | 3000 |
| Gluetun      | exposes qBittorrent's 8080 and 6881 |
| Tailscale    | access via `100.x.x.x` |
| FlareSolverr | 8191 |
| Portainer    | 9000 |
| RomM         | 8085 |

---

## Backup & restore

`backup.sh` stops all containers, tars the config dirs (excluding Jellyfin cache and metadata), then restarts. Run from `~/jellypi` on the Pi:

```bash
./backup.sh
# → backups/config-YYYYMMDD-HHMMSS.tar.gz
```

Copy the file off the Pi before reinstalling (scp, USB drive, etc.).

**Restore on a fresh install:**

```bash
git clone git@github.com:serginator/jellyPi.git ~/jellypi
cd ~/jellypi
cp /path/to/your/.env .env          # copy your real .env, not env.example
sudo bash setup.sh                  # formats HDD, installs Docker, system deps
docker compose up -d && sleep 30 && docker compose down   # let services initialize once
./restore.sh /path/to/backup.tar.gz # extracts config, wipes series/movie lists, starts up
```

After restore: Sonarr/Radarr have all your settings (quality profiles, custom formats, indexers, download clients) but no library. Re-add content via Seerr and scan libraries in Jellyfin.

---

## Clone the microSD

```bash
# On Mac, SD inserted as disk4:
sudo dd if=/dev/disk4 of=~/jellypi-backup.img bs=4m status=progress
# Restore:
sudo dd if=~/jellypi-backup.img of=/dev/disk4 bs=4m status=progress
```

---

## HDD structure

```
/mnt/storage/
├── data/
│   ├── torrents/
│   │   ├── movies/
│   │   ├── tv/
│   │   └── anime/          ← sonarr-anime category
│   └── media/
│       ├── movies/         ← Radarr (hardlink)
│       ├── tv/             ← Sonarr
│       └── anime/          ← Sonarr anime profile
├── config/
└── docker/
```
