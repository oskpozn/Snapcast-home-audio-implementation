# Snapcast Home Audio Implementation

Complete multi-room home audio setup built around **Snapserver**, **Docker Compose** stacks for the central server and **ARM64 SBC receivers** (Radxa Rock 2A, Raspberry Pi, Orange Pi), and custom **ESP32 Wi-Fi receivers** ([ESP32-S3](https://github.com/oskpozn/paretoamp-S3N8R16) and [ESP32-WROVER 4 MB](https://github.com/oskpozn/paretoamp-wrover-4mb)).

Every room stays sample-accurate synced via **Snapcast (`44100:16:2` PCM)** while still allowing direct per-room casting over **AirPlay**, **Spotify Connect**, **DLNA/UPnP**, or **Mopidy/Iris**.

---

## System Architecture

```mermaid
flowchart LR
    subgraph SOURCES["Audio Inputs"]
        WEB["Snapweb UI / Librespot"]
        SPOT["Spotify App -> Spotifyd"]
        AP["Apple Device -> AirPlay"]
        IRIS["Iris / MPD / TuneIn / Local Files -> Mopidy"]
        DIRECT["Direct Room Casting (AirPlay / Spotify Connect / DLNA)"]
    end

    subgraph SERVER["Home Audio Server (./server)"]
        direction TB
        F1["/tmp/spotifyFifo"]
        F2["/tmp/snapfifo-airplay"]
        F3["/tmp/snapfifo (44.1kHz S16LE)"]
        SNAP["Snapserver (:1704 PCM / :1780 Snapweb)\nmeta:///Snapweb/Spotify/AirPlay/Mopidy?name=Auto"]
        WEB --> SNAP
        SPOT --> F1 --> SNAP
        AP --> F2 --> SNAP
        IRIS --> F3 --> SNAP
    end

    subgraph CLIENTS["Synced Rooms & Direct Receivers"]
        S3["ESP32-S3 Nodes\nSnapclient + Auto-Switch (AirPlay 1 / Spotify / DLNA)\nUDA1334A + EC11 Encoder"]
        WR["ESP32-WROVER 4 MB Nodes\nSnapclient + Auto-Switch (AirPlay 1 / Spotify)\nUDA1334A + EC11 Encoder"]
        ARM["ARM64 SBCs (./client-arm64: Radxa Rock 2A)\nSnapclient + Mopidy + Spotifyd + AirPlay + DLNA\nShared ALSA dmix"]
        RPI["Raspberry Pi / Clones\nSnapclient (or full ALSA dmix stack)"]
    end

    SNAP -->|"TCP :1704 PCM"| S3
    SNAP -->|"TCP :1704 PCM"| WR
    SNAP -->|"TCP :1704 PCM"| ARM
    SNAP -->|"TCP :1704 PCM"| RPI

    DIRECT -.->|"In-Place Takeover (8s Grace)"| S3
    DIRECT -.->|"In-Place Takeover (8s Grace)"| WR
    DIRECT -.->|"Mixed via ALSA dmix"| ARM
    DIRECT -.->|"Mixed via ALSA dmix"| RPI
```

---

## Repository Layout

| Path | Target Hardware | Purpose |
| --- | --- | --- |
| [`server/`](server) | x86_64 Linux / Home Server | Central `snapserver`, `snapweb`, `mopidy` + Iris (`:6680`), `shairport-sync`, and `spotifyd` |
| [Snapcast-home-audio-implementation-QNAP](https://github.com/oskpozn/Snapcast-home-audio-implementation-QNAP) | QNAP NAS (Container Station) | `snapserver` (`MixedAudio`), `mopidy` + Iris (`:6680`), `myMPD` (`:6681`), `airplay`, local USB `snapclient` |
| [`client-arm64/`](client-arm64) / [snapclient-stack-arm64-radxa-rock-2a](https://github.com/oskpozn/snapclient-stack-arm64-radxa-rock-2a) | Radxa Rock 2A / ARM64 SBCs (Docker) | Local multi-protocol ALSA/PipeWire stack: `snapclient`, `mopidy`, `spotifyd`, `shairport-sync`, `gmediarender` |
| [snapclient-stack-arm64-orangepi-baremetal-dietpi](https://github.com/oskpozn/snapclient-stack-arm64-orangepi-baremetal-dietpi) | Orange Pi / DietPi (Bare-Metal) | Native DietPi services + shared ALSA `dmix`/`hwmixer`/`softvol` (`/etc/asound.conf`) + `sendspin-go` |
| [paretoamp-S3N8R16](https://github.com/oskpozn/paretoamp-S3N8R16) | ESP32-S3 (`16 MB` Flash / `8 MB` Octal PSRAM) | Firmware: Snapclient + Auto-Switch (**AirPlay 1**, **Spotify Connect**, **DLNA**) + UDA1334A + EC11 |
| [paretoamp-wrover-4mb](https://github.com/oskpozn/paretoamp-wrover-4mb) | ESP32-WROVER (`4 MB` Flash / `4 MB` PSRAM) | Firmware: Snapclient + Auto-Switch (**AirPlay 1**, **Spotify Connect**; manual DLNA mode) + UDA1334A + EC11 |

---

## Step 1 — Deploy the Central Snapserver Stack (`server/`)

Everything uses relative paths and shared `./data/pipes:/tmp` FIFOs so `git clone` → `docker compose up` works out of the box.

```sh
git clone https://github.com/oskpozn/Snapcast-home-audio-implementation.git
cd Snapcast-home-audio-implementation/server
cp .env.example .env
# Optional: edit .env (TZ, AIRPLAY_NAME, MUSIC_DIR) or configs/mopidy.conf
docker compose up -d --build
```

### Services Started
- **Snapserver + Snapweb UI:** `http://<SERVER_IP>:1780/` (streams on TCP `:1704`, JSON-RPC `:1705`, auto-switching `meta:///Snapweb/Spotify/AirPlay/Mopidy?name=Auto` in `44100:16:2` `pcm`).
- **Mopidy + Iris Web UI:** `http://<SERVER_IP>:6680/iris` and MPD `:6600` (local files, TuneIn, RadioBrowser, plus optional Spotify plugin on `amd64`).
- **AirPlay (`shairport-sync`):** advertises as `${AIRPLAY_NAME}` (`Serwer`) and pipes to `/tmp/snapfifo-airplay`.
- **Spotifyd:** built from [`server/spotifyd_docker/Dockerfile`](server/spotifyd_docker/Dockerfile) and pipes Zeroconf Spotify Connect audio to `/tmp/spotifyFifo`.

> [!NOTE]
> - `server/configs/snapserver.conf` sets `codec = pcm`, `sampleformat = 44100:16:2`, `buffer = 1000`, `chunk_ms = 40` (use `chunk_ms = 20` if ESP32 receivers ever report buffer underruns).
> - If you want Mopidy's `[spotify]` browser integration (in addition to `spotifyd` Zeroconf), set `enabled = true` and add your `client_id` / `client_secret` in [`server/configs/mopidy.conf`](server/configs/mopidy.conf). Note that `gst-plugin-spotify` in `docker-compose.yml` installs the `amd64` `.deb` on `x86_64` hosts and skips cleanly on other architectures.

---

## Step 2 — Deploy ARM64 SBC Client (`client-arm64/` — Radxa Rock 2A)

On the ARM64 room node, multiple containers (`snapclient`, `mopidy`, `spotifyd`, `gmediarender`, `shairport-sync`) output simultaneously to the same soundcard using **ALSA `dmix`**.

1. Find your ALSA `dmix:` device on the SBC:
   ```sh
   aplay -L | grep -A2 dmix
   ```
   On Radxa Rock 2A (`rk3528acodec`), this is `dmix:CARD=rk3528acodec,DEV=0`.
2. Clone the dedicated ARM64 client repository (or use `client-arm64/` in this repo) and start the client stack:
   ```sh
   git clone https://github.com/oskpozn/snapclient-stack-arm64-radxa-rock-2a.git
   cd snapclient-stack-arm64-radxa-rock-2a
   cp .env.example .env
   # Edit .env: set SNAPSERVER_IP=<SERVER_IP>, SOUNDCARD_DEVICE, FRIENDLY_NAME
   # If changing SOUNDCARD_DEVICE from rk3528acodec, also update:
   #   configs/spotifyd.conf and configs/shairport-sync.conf
   docker compose up -d --build
   ```

---

## Step 3 — Raspberry Pi / SBC Clones (`Orange Pi`, `Banana Pi`, `DietPi`)

### A. Lightweight Snapclient-Only YAML (Raspberry Pi Zero / 3 / 4 / 5)

If the Raspberry Pi only needs to act as a multi-room Snapclient receiver (also available in [`client-arm64/docker-compose.snapclient-only.yml`](client-arm64/docker-compose.snapclient-only.yml)):

```yaml
services:
  snapclient:
    image: saiyato/snapclient:latest
    container_name: snapclient
    privileged: true
    ipc: host
    user: "0:0"
    network_mode: host
    devices:
      - /dev/snd:/dev/snd
    command:
      - "-h"
      - "192.168.0.152"            # Replace with your Snapserver IP
      - "--player"
      - "alsa:buffer_time=80"
      - "--soundcard"
      - "default"                  # Run `aplay -L` on the Pi (e.g. sysdefault:CARD=sndrpihifiberry)
    restart: unless-stopped
```

### B. Full Multi-Protocol Raspberry Pi / Clone YAML (Snapclient + AirPlay + Spotify Connect + DLNA)

To run all protocols concurrently on a Raspberry Pi or Pi clone (without `Device or resource busy` ALSA errors):

1. Check your DAC card index with `aplay -l`, then create `/etc/asound.conf` using [`client-arm64/configs/asound.conf.rpi-example`](client-arm64/configs/asound.conf.rpi-example) (update `pcm "hw:0,0"` and `card 0` if your HAT/USB DAC is `card 1`):
   ```sh
   sudo cp client-arm64/configs/asound.conf.rpi-example /etc/asound.conf
   speaker-test -D plug:dmixer -c 2 -t wav   # Ctrl+C once confirmed
   ```
2. Set `SOUNDCARD_DEVICE=plug:dmixer` in `.env` and matching `plug:dmixer` in `configs/spotifyd.conf` & `configs/shairport-sync.conf`, or save this self-contained `docker-compose.yml` on the Pi:

```yaml
services:
  snapclient:
    image: saiyato/snapclient:latest
    container_name: snapclient
    privileged: true
    ipc: host
    user: "0:0"
    network_mode: host
    devices:
      - /dev/snd:/dev/snd
    volumes:
      - /etc/asound.conf:/etc/asound.conf:ro
    command: ["-h", "${SNAPSERVER_IP:-192.168.0.152}", "--sampleformat", "48000:32:*", "--soundcard", "${SOUNDCARD_DEVICE:-plug:dmixer}"]
    restart: unless-stopped

  shairport-sync:
    image: mikebrady/shairport-sync:latest
    container_name: shairport-sync
    network_mode: host
    ipc: host
    devices:
      - /dev/snd:/dev/snd
    volumes:
      - /etc/asound.conf:/etc/asound.conf:ro
    command: ["-a", "${FRIENDLY_NAME:-RaspberryPi}", "-o", "alsa", "--", "-d", "${SOUNDCARD_DEVICE:-plug:dmixer}"]
    restart: unless-stopped

  gmediarender:
    image: drjp81/gmediarender:latest
    container_name: gmediarender
    network_mode: host
    ipc: host
    devices:
      - /dev/snd:/dev/snd
    volumes:
      - /etc/asound.conf:/etc/asound.conf:ro
    command: >
      -u 0128c543-c251-401a-95d5-d0dec29aeac4
      --gstout-audiosink=alsasink
      --gstout-audiodevice=${SOUNDCARD_DEVICE:-plug:dmixer}
      -f ${FRIENDLY_NAME:-RaspberryPi}
      --logfile stdout
    restart: unless-stopped

  spotifyd:
    build:
      context: ./spotifyd_docker
      dockerfile: Dockerfile
    container_name: spotifyd
    network_mode: host
    ipc: host
    devices:
      - /dev/snd:/dev/snd
    volumes:
      - /etc/asound.conf:/etc/asound.conf:ro
    command: ["--backend", "alsa", "--device", "${SOUNDCARD_DEVICE:-plug:dmixer}"]
    restart: unless-stopped
```

---

## Step 4 — Deploy ESP32 Wi-Fi Receivers

Wire each ESP32 board to a **UDA1334A** I2S DAC and **EC11** rotary encoder (master volume + click mute), flash the pre-compiled `.bin` at `0x0` (or build from source via PlatformIO), join **`Geelen-Audio`** (`http://192.168.4.1/`) to save Wi-Fi, and set your Snapserver IP (`<SERVER_IP>:1704`):

- **ESP32-S3 (`16 MB` Flash / `8 MB` Octal PSRAM):**
  - Repository & Firmware: **[oskpozn/paretoamp-S3N8R16](https://github.com/oskpozn/paretoamp-S3N8R16)**
  - In-place Auto-Switch between **Snapclient ↔ AirPlay 1 ↔ Spotify Connect ↔ DLNA**, plus USB Audio & Web UI 10-band EQ.
- **ESP32-WROVER (`4 MB` Flash / `4 MB` PSRAM):**
  - Repository & Firmware: **[oskpozn/paretoamp-wrover-4mb](https://github.com/oskpozn/paretoamp-wrover-4mb)**
  - In-place Auto-Switch between **Snapclient ↔ AirPlay 1 ↔ Spotify Connect** (DLNA runs as a separate manual Web UI mode to preserve DRAM), plus Bluetooth A2DP & Web UI 10-band EQ.

---

## Ports & Network Requirements

All services except `mopidy` use `network_mode: host` so **mDNS / Zeroconf** (`_spotify-connect._tcp`, `_raop._tcp`, SSDP) works across the LAN.

| Port | Protocol | Service |
| --- | --- | --- |
| `1704` | TCP | Snapserver audio stream |
| `1705` | TCP | Snapserver JSON-RPC control |
| `1780` | TCP / WebSocket | Snapweb UI |
| `6680` | TCP | Mopidy / Iris Web UI (`/iris`) |
| `6600` | TCP | Mopidy MPD server |
| `5353` | UDP (multicast) | mDNS / Zeroconf (`spotifyd`, `shairport-sync`) |
| `5000` | TCP | AirPlay RTSP |
| `1900` | UDP (multicast) | DLNA / UPnP SSDP (`gmediarender`) |

---

## Troubleshooting

- **Snapclient stutters on ESP32:** Ensure `server/configs/snapserver.conf` uses `codec = pcm`, `sampleformat = 44100:16:2`, `buffer = 1000`, and try `chunk_ms = 20`.
- **Docker container says `Device or resource busy` on Radxa / Raspberry Pi:** One of the containers is opening `hw:` exclusively instead of `dmix`. Verify `SOUNDCARD_DEVICE` in `.env` (plus `configs/spotifyd.conf` and `configs/shairport-sync.conf`) points to a `dmix:` or `plug:dmixer` device, and check `ipc: host` is set on every service.
- **Spotify Connect or AirPlay not visible in apps:** Confirm `network_mode: host` is active and UDP port `5353` (mDNS) is open in your host firewall (`ufw allow 5353/udp`, `1704/tcp`, `1780/tcp`).
- **FIFO permission / missing pipe on server:** Both `mopidy`, `airplay`, `spotifyd`, and `snapserver` must mount the same `./data/pipes:/tmp` directory (`server/docker-compose.yml` configures this automatically).
