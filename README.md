# Wyze Cam Outdoor (WVOD1) Docker Bridge Analysis

**A technically valuable failed experiment documenting the hardware limitations of battery-powered Wyze cameras**

---

## Executive Summary

This repository documents a thorough investigation into converting a **Wyze Cam Outdoor (WVOD1)** into a 24×7 RTSP/ONVIF camera for integration with a Reolink NVR. After extensive testing and troubleshooting, we conclusively determined that **WVOD1 hardware and firmware do not support persistent third-party streaming connections**.

**Key Finding:** This is a hardware/firmware limitation, not a configuration issue.

---

## Project Goal

Convert a Wyze Cam Outdoor (WVOD1) into a continuous RTSP streaming source that could be ingested by a Reolink NVR for 24×7 recording and monitoring.

### Desired Outcome
- 24×7 RTSP stream availability
- Integration with third-party NVR (Reolink)
- Reliable stream connectivity
- ONVIF compatibility (secondary goal)

### Actual Outcome
- ❌ RTSP streams never activated
- ❌ HLS streams never activated
- ❌ P2P connection timeouts
- ❌ Hardware/firmware limitations prevent this use case

---

## Environment

| Component | Details |
|-----------|---------|
| **Host OS** | Windows 11 |
| **Docker Runtime** | Docker Desktop (WSL2 backend) |
| **Camera Model** | Wyze Cam Outdoor (WVOD1) |
| **Firmware** | Battery-optimized, locked bootloader |
| **Bridge Software** | docker-wyze-bridge v2.10.3 |
| **Streaming Backend** | MediaMTX (embedded) |
| **Testing Tools** | VLC, curl, browser (HLS) |

---

## Architecture Overview

```
┌─────────────────┐
│  Wyze Cloud API │
│   (Auth/Disco)  │
└────────┬────────┘
         │
         ├─────────> Docker Container (wyze-bridge)
         │           ├── MediaMTX (RTSP/HLS server)
         │           ├── P2P Tunnel Client (tutk/IOTC)
         │           └── Web UI (port 5000)
         │
         └─────────> WVOD1 Camera (P2P connection attempt)
                     └── IOTC_ER_TIMEOUT ❌

Expected flow:
Camera → P2P tunnel → Bridge → RTSP → NVR

Actual result:
Camera × (rejected/timeout) × Bridge
```

See [docs/architecture.md](docs/architecture.md) for detailed technical breakdown.

---

## Steps to Reproduce

### Initial Setup

1. Copy `.env.example` to `.env` and fill in your credentials:
   ```bash
   cp .env.example .env
   # Edit .env with your Wyze account details and API credentials
   ```

2. Start the bridge:
   ```bash
   docker compose up -d --force-recreate
   ```

3. Access the Web UI:
   ```
   http://localhost:5000
   ```

4. Check logs for P2P connection attempts:
   ```bash
   # Show last 80 lines of logs
   docker logs -n 80 wyze-bridge

   # Show last 200 lines of logs
   docker logs -n 200 wyze-bridge

   # Follow logs in real-time (like tail -f)
   docker logs -f wyze-bridge
   ```

5. Stop the bridge:
   ```bash
   docker compose down
   ```

### Docker Logs Commands Explained

| Command | Description | Use Case |
|---------|-------------|----------|
| `docker logs -n 80 wyze-bridge` | Shows the last 80 lines of logs | Quick check of recent activity |
| `docker logs -n 200 wyze-bridge` | Shows the last 200 lines of logs | More comprehensive recent history |
| `docker logs -f wyze-bridge` | Follows logs in real-time | Active monitoring and debugging |

**Expected result with WVOD1:** All attempts will show `IOTC_ER_TIMEOUT (-13)` errors

---

## Configuration

### Docker Compose

The exact configuration used in this experiment:

```yaml
services:
  wyze-bridge:
    image: mrlt8/wyze-bridge:latest
    container_name: wyze-bridge
    restart: unless-stopped
    ports:
      - "5000:5000"   # Web UI
      - "8554:8554"   # RTSP
      - "8888:8888"   # HLS
    environment:
      WYZE_EMAIL: ${WYZE_EMAIL}
      WYZE_PASSWORD: ${WYZE_PASSWORD}
      API_ID: ${API_ID}
      API_KEY: ${API_KEY}
      RTSP_API: "yes"
      WB_AUTH: "false"
      WB_ON_DEMAND: "false"
      WB_KEEPALIVE: "true"
      WB_POLL: "60"
```

See [docker-compose.yml](docker-compose.yml) and [.env.example](.env.example) for the complete configuration.

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `WYZE_EMAIL` | Wyze account email |
| `WYZE_PASSWORD` | Wyze account password |
| `API_ID` | Developer API credentials |
| `API_KEY` | Developer API credentials |
| `WB_ON_DEMAND` | Disabled to force continuous connection |
| `WB_KEEPALIVE` | Enabled for persistent tunnel |

---

## What Worked ✅

- Docker container startup and health checks
- Wyze Cloud API authentication
- Camera discovery via API
- MediaMTX server initialization
- Web UI accessibility (port 5000)
- Camera metadata retrieval
- Still image snapshots
- **Official Wyze app live streaming** (works perfectly)

### Web UI Status

The wyze-bridge Web UI (`http://localhost:5000`) shows:
- **Detected cameras:** 1 camera found (WyzeCam)
- **Camera status:** Online, last snapshot visible
- **Controls available:** Camera settings, snapshot button
- **Streams tab:** No active streams (P2P connection failed)
- **Bridge version:** v2.10.3
- **Auth status:** WebUI auth is disabled (for testing)

Despite successful camera detection and snapshot capability, no streaming paths become active due to P2P connection failure.

---

## What Failed ❌

### RTSP Stream

```bash
$ vlc rtsp://localhost:8554/wvod1
# Connection timeout after 30s
```

**Log excerpt:**
```
[WVOD1] Timed out connecting to WyzeCam
[WVOD1] IOTC_ER_TIMEOUT (-13)
[WVOD1] Retrying in 15 seconds...
```

### HLS Stream

```bash
$ curl http://localhost:8888/wvod1/stream.m3u8
# 404 Not Found - stream never started
```

### RTMP Stream

```bash
# Stream path never became active in MediaMTX
```

---

## Root Cause Analysis

### The Fundamental Problem

**Wyze Cam Outdoor (WVOD1) uses battery-first firmware that actively restricts third-party streaming connections.**

#### Evidence

1. **Successful API authentication** → Rules out credential issues
2. **Successful camera discovery** → Rules out network/firewall issues
3. **Successful Wyze app streaming** → Rules out camera hardware failure
4. **Persistent `IOTC_ER_TIMEOUT`** → Indicates P2P tunnel rejection
5. **No stream activation** → MediaMTX never received video data

#### Why This Happens

| Design Decision | Impact |
|-----------------|--------|
| Battery-powered design | Minimizes active radio time |
| Secure boot + locked firmware | Prevents custom firmware |
| Wyze app prioritization | Only accepts first-party P2P sessions |
| P2P session limits | Rejects external tunnel clients |
| Power management | Aggressive sleep/wake cycles |

### Technical Deep Dive

The WVOD1 uses TUTK/IOTC (P2P-Org) protocol for streaming:

```
1. Client requests P2P session
2. Camera evaluates session request
3. If not from Wyze app → REJECT or TIMEOUT
4. If battery low → REJECT
5. If already streaming → REJECT
```

**wyze-bridge acts as a P2P client**, but the WVOD1 firmware treats it as unauthorized.

See [logs/](logs/) directory for actual error logs from testing.

---

## Troubleshooting Attempts

We systematically eliminated all potential configuration issues:

| Hypothesis | Test | Result |
|------------|------|--------|
| Wrong credentials | Regenerated API keys | Still failed ❌ |
| Network firewall | Disabled Windows Firewall | Still failed ❌ |
| Docker networking | Used host mode | Still failed ❌ |
| On-demand mode | Disabled (`WB_ON_DEMAND=false`) | Still failed ❌ |
| Keepalive settings | Enabled (`WB_KEEPALIVE=true`) | Still failed ❌ |
| Camera firmware | Checked for updates | Already latest ❌ |
| Different bridge version | Tried v2.9.x and v2.10.x | Still failed ❌ |

**Conclusion:** No configuration change can overcome the hardware limitation.

See [docs/troubleshooting.md](docs/troubleshooting.md) for the complete debugging timeline.

---

## Why This Experiment Has Value

### For Home Lab Builders
- Saves time investigating dead-end solutions
- Clarifies which Wyze models work with bridges
- Provides working Docker configuration templates

### For IoT Tinkerers
- Documents P2P protocol behavior
- Explains TUTK/IOTC limitations
- Shows proper debugging methodology

### For Security Researchers
- Demonstrates firmware lockdown on battery cameras
- Maps P2P session rejection patterns
- Identifies API vs. streaming authentication differences

### For Anyone Trying NVR Integration
- Confirms WVOD1 is not suitable
- Suggests better alternatives
- Prevents wasted hardware purchases

---

## Lessons Learned

1. **Battery cameras are fundamentally different**
   - Designed for event recording, not continuous streaming
   - Firmware actively prevents 24×7 connections

2. **API access ≠ streaming access**
   - Cloud API works fine
   - P2P tunnel is separately restricted

3. **Not all Wyze cameras are equal**
   - Plug-in models (V3, V4, Pan) work with wyze-bridge
   - Battery models (WVOD1, V3 Pro) do not

4. **wyze-bridge works correctly**
   - The tool is well-designed and widely used
   - The limitation is camera-side, not bridge-side
   - No configuration changes can override firmware restrictions

---

## Recommended Alternatives

### If You Already Own a WVOD1
- Use it with the official Wyze app for event recording
- Accept the 5-minute recording limit
- Do not expect NVR integration

### If You Need 24×7 Streaming
Replace with one of these:

| Option | Pros | Cons |
|--------|------|------|
| **Wyze Cam V3** | Works with wyze-bridge, cheap ($30) | Requires power cable |
| **Wyze Cam V4** | Better image quality, works with bridge | Requires power cable |
| **Native ONVIF camera** | Direct NVR support, no bridge needed | More expensive ($50-200) |
| **Reolink POE camera** | Fully compatible with Reolink NVR | Most expensive, requires Ethernet |

**Recommended:** Buy a Wyze Cam V3 ($30) and use wyze-bridge, or invest in a proper ONVIF camera.

---

## Conclusions

This experiment conclusively demonstrates that:

1. **WVOD1 cannot be used for continuous streaming** due to hardware/firmware limitations
2. **No amount of configuration can solve this** - it's a design constraint
3. **The investigation methodology was sound** - all reasonable options were tested
4. **Third-party tools are not at fault** - wyze-bridge works correctly with compatible cameras

This project is archived as a **reference for others attempting similar integrations**.

See [docs/conclusions.md](docs/conclusions.md) for detailed analysis and future considerations.

---

## Repository Structure

```
.
├── README.md                       # This file
├── docker-compose.yml              # Exact configuration used
├── .env.example                    # Environment variable template
├── logs/                           # Actual error logs from testing
└── docs/
    ├── architecture.md             # System design and P2P protocol details
    ├── troubleshooting.md          # Complete debugging timeline
    └── conclusions.md              # Findings, recommendations, future work
```

---

## Contributing

This repository documents a completed investigation. However, if you have:
- Discovered a workaround for WVOD1 streaming
- Found new firmware that enables third-party P2P
- Tested other battery-powered Wyze models

Please open an issue to share your findings with the community.

---

## License

This repository is provided as-is for educational purposes. Configuration examples are provided under MIT License.

Wyze, Wyze Cam, and related trademarks are property of Wyze Labs, Inc.

---

## Acknowledgments

- **mrlt8/wyze-bridge** - Excellent open-source tool that works perfectly with compatible cameras
- **MediaMTX** - Robust RTSP/HLS/RTMP server
- **Wyze community** - For documentation and support
- **Home lab community** - For inspiration and troubleshooting assistance

---

## Related Resources

- [docker-wyze-bridge GitHub](https://github.com/mrlt8/docker-wyze-bridge)
- [Wyze API Documentation](https://developer.wyze.com/)
- [TUTK P2P Protocol Overview](https://www.tutk.com/)
- [MediaMTX Documentation](https://github.com/bluenviron/mediamtx)

---

**Status:** Experiment concluded. WVOD1 confirmed incompatible with 24×7 streaming use cases.