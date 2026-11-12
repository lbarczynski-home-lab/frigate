# Frigate NVR

> Version: `0.18.0` | Image: `ghcr.io/blakeblackshear/frigate:0.18.0` | Upstream: https://github.com/blakeblackshear/frigate

Self-hosted Network Video Recorder (NVR) running on `ha.vm.xbhl.intranet`, providing `go2rtc` RTSP/WebRTC camera restreaming, ONVIF camera control, CPU audio event detection, MQTT telemetry for Home Assistant, and alert/detection event recording backed by QNAP NAS NFSv4 storage.

## Service Overview

| Property | Value |
| :--- | :--- |
| **Domain** | `https://frigate.ha.intranet.xbhl.online` |
| **Primary Node** | `ha.vm.xbhl.intranet` (Proxmox VM — Docker Compose) |
| **Deploy Path** | `/opt/containers/frigate` |
| **Ingress Strategy** | Direct (`traefik` external `proxy` network, `frigate-router` on `websecure` -> `:8971`, plus host ports `5000`, `8554`, `8555/tcp`, `8555/udp`) |
| **Topology Archetype** | Standalone Application |
| **Authentication** | Authelia `forwardAuth` (`authelia@file` Traefik middleware + `proxy.header_map` `Remote-User` / `Remote-Groups` in `src/config.yaml`; internal `auth.enabled: false`) |
| **Ecosystem** | Tracked by What's Up Docker (WUD), protected by Authelia `forwardAuth` (`authelia@file`, no OIDC client), and integrated with Home Assistant + MQTT on `ha.vm.xbhl.intranet`; not registered in Gatus or Homepage |

## Architecture & Communication

```mermaid
flowchart LR
    Browser["Browser Clients"] -->|"HTTPS (frigate.ha.intranet.xbhl.online)"| Traefik["Traefik Reverse Proxy (proxy network)"]
    Traefik <-->|"forwardAuth"| Authelia["Authelia (authelia@file)"]
    Traefik -->|"HTTP :8971 (Remote-User / Remote-Groups)"| Frigate["Frigate NVR Container (frigate)"]
    HA["Home Assistant (network_mode: host)"] -->|"HTTP :5000 / RTSP :8554 / WebRTC :8555 (127.0.0.1)"| Frigate
    Camera["Tapo C260 Bedroom Camera (10.21.255.191)"] <-->|"RTSP :554 & ONVIF :2020"| Frigate
    Frigate <-->|"MQTT (ha network)"| MQTT["MQTT Broker (ha.vm.xbhl.intranet)"]
    Frigate <-->|"Read/Write (/config) & Read-Only (/config/config.yaml)"| ConfigVol["Local Named Volume (config) & Compose Config"]
    Frigate <-->|"NFSv4 rw (/media/frigate)"| NAS["QNAP NAS (nas.srv.xbhl.intranet:/share/NFSv=4/RemoteStorage/Monitoring)"]
```

- **Container, Ingress & Host Ports (`src/docker-compose.yml`)**: Single `frigate` container (`shm_size: "256mb"`, `stop_grace_period: 30s`, `restart: unless-stopped`, native upstream image `HEALTHCHECK`) attached to external Docker networks `ha` and `proxy`. External browser access routes through Traefik `websecure` router `frigate-router` (`Host(\`frigate.ha.intranet.xbhl.online\`)`, `middlewares=authelia@file`) to container port `8971`. Host ports `5000:5000` (internal HTTP API), `8554:8554` (`go2rtc` RTSP restream), `8555:8555/tcp`, and `8555:8555/udp` (WebRTC) are published so host-networked Home Assistant (`network_mode: host` on `ha.vm.xbhl.intranet`) can connect over `127.0.0.1`.
- **Reverse Proxy Header Auth & TLS (`src/config.yaml`)**: Disables internal TLS (`tls.enabled: false`) and built-in login (`auth.enabled: false`), mapping `authelia@file` identity headers via `proxy.header_map` (`user: Remote-User`, `role: Remote-Groups`, `default_role: admin`).
- **Camera Ingest, `go2rtc` & Hardware Acceleration Posture (`src/config.yaml`)**: Ingests `tapo_c260_bedroom` via RTSP TCP (`:554/stream1` 4K H.265, `:554/stream2` 720p H.264, plus `ffmpeg`-transcoded H.264/AAC live view `tapo_c260_bedroom_4k_h264`) and ONVIF (`:2020`), restreamed locally through `go2rtc` (`rtsp://127.0.0.1:8554/...` with `preset-rtsp-restream`). `ha.vm.xbhl.intranet` passes through no NVIDIA GPU or Coral TPU hardware—video object detection is disabled (`detect.enabled: false`), while CPU audio detection (`audio.enabled: true` for `crying` and `bark`), MQTT event publishing (`{FRIGATE_MQTT_HOST}`), 3-day `alerts`/`detections` recording retention (`mode: all`), and 3-day snapshot retention (`retain.default: 3`) are enabled.
- **Storage & Configuration Mounts (`src/docker-compose.yml`)**:
  - Compose `configs:` mounts `src/config.yaml` (`frigate_config_yaml`) read-only (`0444`) at `/config/config.yaml`.
  - Local named volume `config` (`driver: local`) persists the SQLite database and runtime state at `/config`.
  - NFSv4 named volume `storage` (`driver: local`, `type: nfs`, `o: "addr=nas.srv.xbhl.intranet,rw,soft,timeo=100,nolock"`, `device: ":/share/NFSv=4/RemoteStorage/Monitoring"`) mounts QNAP NAS media storage at `/media/frigate`.
  - In-memory `tmpfs` (`size: 1000000000` / 1 GB) backs segment cache at `/tmp/cache`.
- **CI/CD Pipeline, Network Preconfiguration & DinD Test Behavior (`.gitlab-ci.yml`)**:
  - Deploys via the shared `home-lab/automations/docker-compose-service-deployment` component (`vm-hostname: ha.vm.xbhl.intranet`, `container-location: /opt/containers/frigate`, `cloudflare-dns-strategy: "direct"`, `delete-existing-container-files: true`).
  - `.preconfigure-run-script` creates/verifies the external `ha` bridge network via `.base:docker:network:ensure` before exporting `NETWORK_NAME="proxy"` for the base deployment script.
  - `setup:generate-build-artifacts` copies `src/.env` to `$BUILD_ARTIFACTS_DIR` and `sed`-injects `MQTT_HOSTNAME`, `MQTT_USERNAME`, `MQTT_PASSWORD`, and `TAPO_C260_BEDROOM_PASSWORD`.
  - `test:frigate:docker-compose` starts Frigate inside privileged DinD and mounts the live `nas.srv.xbhl.intranet:/share/NFSv=4/RemoteStorage/Monitoring` NFSv4 share (`rw`) while connecting to MQTT and camera streams during healthcheck verification.

## Required GitLab CI/CD Variables

### Project Variables (`home-lab/home-automation/frigate`)

No Category A auto-generated secrets are used. External camera credentials (Category B) configured on the project:

| Variable | Category | Masked | Protected | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `TAPO_C260_BEDROOM_PASSWORD` | Category B | Yes | No | RTSP and ONVIF password for `tapo_c260_bedroom`, injected into `$BUILD_ARTIFACTS_DIR/.env` by `setup:generate-build-artifacts` (`FRIGATE_TAPO_C260_BEDROOM_PASSWORD`) |

> **Note on unused project variables**: `TAPO_C260_BEDROOM_HOSTNAME` and `TAPO_C260_BEDROOM_USERNAME` also exist as unmasked project CI/CD variables on `home-lab/home-automation/frigate`, but `.gitlab-ci.yml` does not substitute them—`src/.env` hardcodes `TAPO_C260_BEDROOM_HOSTNAME=10.21.255.191` and `TAPO_C260_BEDROOM_USERNAME=z43_t1`.

### Inherited Subgroup & Group Variables

| Variable | Scope | Masked | Purpose |
| :--- | :--- | :--- | :--- |
| `MQTT_HOSTNAME` | `home-lab/home-automation` subgroup | No | MQTT broker hostname injected into `.env` (`FRIGATE_MQTT_HOST`) |
| `MQTT_USERNAME` | `home-lab/home-automation` subgroup | No | MQTT broker username injected into `.env` (`FRIGATE_MQTT_USER`) |
| `MQTT_PASSWORD` | `home-lab/home-automation` subgroup | Yes | MQTT broker password injected into `.env` (`FRIGATE_MQTT_PASSWORD`) |
| `SSH_USER` | `home-lab` group | No | SSH username for deployment on `ha.vm.xbhl.intranet` |
| `SSH_PRIVATE_KEY` | `home-lab` group | Yes | SSH private key for `ha.vm.xbhl.intranet` |
| `CLOUDFLARE_ZONE_ID` | `home-lab` group | Yes | Cloudflare Zone ID for DNS record management |
| `CLOUDFLARE_DNS_API_TOKEN` | `home-lab` group | Yes | Cloudflare API token for `frigate.ha.intranet.xbhl.online` (`direct` strategy) |

## Upgrades & Maintenance

- **Upstream & Wrapper Sources**: Official `ghcr.io/blakeblackshear/frigate` image tracked via `wud.link.template`; consult [Frigate Configuration Reference](https://docs.frigate.video/configuration/advanced/reference/) for `src/config.yaml` schema migrations across minor releases.
- **Version & Flavor Constraints**: Locked to bare `X.Y.Z` stable releases via `wud.tag.include=^\d+\.\d+\.\d+$$`, excluding `-beta`/`-rc` pre-releases and GPU/NPU flavors (`-tensorrt`, `-rocm`, `-rk`) because `ha.vm.xbhl.intranet` passes through no hardware accelerators.
- **Intentional Choices (Do Not Propose)**: Host ports `5000` (HTTP API), `8554` (go2rtc RTSP), and `8555/tcp+udp` (WebRTC) are intentionally published for host-networked Home Assistant on `ha.vm.xbhl.intranet` (`127.0.0.1`). In `src/config.yaml`, `tls.enabled: false` and `auth.enabled: false` (`proxy.header_map` `Remote-User`/`Remote-Groups`) are required for Traefik `:8971` HTTP forwarding behind `authelia@file`, and `detect.enabled: false` is intentional on this CPU-only VM.
- **Upgrade & CI Gotchas**: `src/config.yaml` is mounted read-only via Compose `configs:` (`/config/config.yaml`) and `/opt/containers/frigate` is wiped on deploy (`delete-existing-container-files: true`), so Frigate cannot auto-migrate its config at runtime—update `src/config.yaml` in Git. `setup:generate-build-artifacts` only `sed`-injects `MQTT_HOSTNAME`, `MQTT_USERNAME`, `MQTT_PASSWORD`, and `TAPO_C260_BEDROOM_PASSWORD` into `src/.env` (`TAPO_C260_BEDROOM_HOSTNAME` and `TAPO_C260_BEDROOM_USERNAME` are hardcoded in `src/.env`, ignoring the eponymous GitLab project variables); `.preconfigure-run-script` uses the `v2.1.0` env-var `.base:docker:network:ensure` pattern to create external network `ha` and must be refactored to `ensure_docker_network "ha" "bridge"` when bumping the CI component to `v2.1.1+`.
