# Frigate NVR

> Version: `0.18.0` | Image: `ghcr.io/blakeblackshear/frigate:0.18.0` | Upstream: https://github.com/blakeblackshear/frigate

Self-hosted Network Video Recorder (NVR) providing RTSP/WebRTC camera restreaming, ONVIF camera control, audio event classification, Home Assistant MQTT telemetry, and event-driven alert recording.

## Overview

| Property | Value |
| :--- | :--- |
| **Domain** | `https://frigate.ha.intranet.xbhl.online` |
| **Node** | `ha.vm.xbhl.intranet` |
| **Ingress** | Direct via Traefik (`proxy` network -> `:8971`), plus host ports `5000`, `8554`, `8555/tcp+udp` |
| **Authentication** | Authelia `forwardAuth` (`authelia@file` header auth via `Remote-User` / `Remote-Groups`) |
| **Ecosystem** | WUD tracked, Authelia `forwardAuth`, integrated with Home Assistant & MQTT (not in Gatus/Homepage) |

## Architecture & Key Decisions

```mermaid
flowchart LR
    Camera["IP Cameras (RTSP / ONVIF)"] <-->|"RTSP :554 & ONVIF :2020"| Frigate["Frigate NVR (go2rtc)"]
    Browser["Browser"] -->|"HTTPS"| Traefik["Traefik"]
    Traefik <-->|"forwardAuth"| Authelia["Authelia"]
    Traefik -->|"HTTP :8971 (Remote-User)"| Frigate
    Frigate <-->|"MQTT"| MQTT["MQTT Broker"]
    HA["Home Assistant (host network)"] <-->|"HTTP :5000 / RTSP :8554 / WebRTC :8555"| Frigate
```

- **Event-Driven Recording Only**: Retains 3 days of `alerts` and `detections` clips plus snapshots without continuous 24/7 stream recording, minimizing NAS write amplification.
- **CPU-Only Compute Posture**: `ha.vm.xbhl.intranet` passes through no GPU or Coral TPU accelerator, so video object detection is disabled (`detect.enabled: false`) while lightweight CPU audio classification (`crying`, `bark`) runs on ingested streams.
- **`go2rtc` Restreaming, Proxy Auth & Home Assistant Integration**: Ingests camera RTSP/ONVIF feeds once into embedded `go2rtc` (with H.265-to-H.264 live view transcoding), publishes telemetry over the `ha` network to MQTT, exposes localhost API/RTSP/WebRTC ports (`5000`, `8554`, `8555`) for host-networked Home Assistant, and delegates UI login to Traefik `authelia@file` headers (`tls.enabled: false`, `auth.enabled: false`).
- **QNAP NAS Recording Backend**: Writes retained event clips and snapshots to QNAP NAS over NFSv4 while staging active segment assembly in RAM (`tmpfs`) and locking `src/config.yaml` read-only via Compose `configs:`.

### External Credentials

- **Camera RTSP/ONVIF Credentials**: Requires the physical camera account password (`TAPO_C260_BEDROOM_PASSWORD` project CI/CD variable) alongside the static camera endpoint configured in the repository.
- **MQTT Broker Credentials**: Consumes shared `home-lab/home-automation` subgroup broker credentials (`MQTT_HOSTNAME`, `MQTT_USERNAME`, `MQTT_PASSWORD`) for Home Assistant telemetry.

## Upgrades & Maintenance

- **Upstream & Wrapper Sources**: Official `ghcr.io/blakeblackshear/frigate` image; consult the [Frigate Configuration Reference](https://docs.frigate.video/configuration/advanced/reference/) for `src/config.yaml` schema migrations across minor releases.
- **Version & Flavor Constraints**: Pinned to bare `X.Y.Z` stable tags (`wud.tag.include=^\d+\.\d+\.\d+$$`), excluding `-beta`/`-rc` pre-releases and GPU/NPU flavors (`-tensorrt`, `-rocm`, `-rk`) on this CPU-only VM.
- **Intentional Choices (Do Not Propose)**: Keep host ports `5000`, `8554`, and `8555/tcp+udp` published for host-networked Home Assistant (`127.0.0.1`), keep `tls.enabled: false` and `auth.enabled: false` for Traefik `authelia@file` header auth, and keep `detect.enabled: false` while no hardware accelerator is attached.
- **Upgrade & CI Gotchas**: Because `src/config.yaml` is mounted read-only via Compose `configs:`, Frigate cannot auto-migrate its config at runtime—apply schema updates directly in Git; recalculate `shm_size` when adding high-resolution streams, and note that CI DinD healthcheck verification mounts the live QNAP NFSv4 share and connects to live camera/MQTT endpoints.
