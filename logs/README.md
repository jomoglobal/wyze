# Logs Directory

This directory contains actual error logs from testing wyze-bridge with WVOD1.

## Capturing Logs

Use these commands to capture logs:

```bash
# Capture last 80 lines
docker logs -n 80 wyze-bridge > logs/wyze-bridge-80.log

# Capture last 200 lines
docker logs -n 200 wyze-bridge > logs/wyze-bridge-200.log

# Capture all logs
docker logs wyze-bridge > logs/wyze-bridge-full.log
```

## Expected Content

Logs will show:
- Successful API authentication
- Camera discovery (1 camera found)
- MediaMTX initialization
- **IOTC_ER_TIMEOUT (-13)** errors
- P2P connection retry attempts
- No active stream paths

## Key Error Pattern

```
[WVOD1] Attempting P2P connection...
[WVOD1] IOTC_ER_TIMEOUT (-13)
[WVOD1] Timed out connecting to WyzeCam
[WVOD1] Retrying in 15 seconds...
```

This error repeats indefinitely, confirming that WVOD1 firmware rejects third-party P2P clients.
