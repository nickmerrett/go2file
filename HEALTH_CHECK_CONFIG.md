# Recording Health Check Configuration

## Overview

The recording system now includes automatic health monitoring and recovery to prevent recordings from stopping undetected and to protect against accidental deletion of all recordings during cleanup.

## How It Works

### Independent Health Check Routine
- Runs **independently** of the cleanup routine
- Default interval: **10 minutes** (configurable)
- Starts 2 minutes after system initialization to allow recordings to start

### Health Check Process

1. **FFmpeg Process Verification**: Counts active FFmpeg recording processes
2. **File Creation Monitoring**: Checks that new recordings are being created
3. **Per-Stream Health**: Validates each configured stream individually
4. **Threshold**: Alerts if newest recording is older than 2x segment duration (minimum 30 minutes)

### Automatic Recovery

When an unhealthy state is detected:

1. **Per-Stream Recovery**:
   - Kills stuck FFmpeg processes (`kill` then `kill -9` if needed)
   - Stops internal recording tracking
   - Waits 2 seconds for cleanup
   - Restarts the recording

2. **Full System Recovery** (if no FFmpeg processes running):
   - Kills all FFmpeg recording processes
   - Stops all internal tracking
   - Waits 3 seconds
   - Restarts all auto-recordings

### Cleanup Protection

During cleanup cycles:
- Health check runs **before** cleanup
- If unhealthy: cleanup is **skipped** to prevent data loss
- Recovery is attempted automatically

## Configuration

Add to your `go2rtc.yaml`:

```yaml
recording:
  # Health check settings (new)
  enable_health_check: true        # Enable automatic health monitoring (default: true)
  health_check_interval: 10m       # How often to check health (default: 10 minutes)

  # Existing cleanup settings
  enable_cleanup: true
  cleanup_interval: 1h             # Cleanup still runs every hour

  # ... rest of your recording config
```

### Interval Options

- **Minimum**: 1 minute (enforced)
- **Recommended**: 10 minutes (default)
- **For testing**: Set to 2m-5m for faster detection

Examples:
```yaml
health_check_interval: 5m    # Check every 5 minutes
health_check_interval: 15m   # Check every 15 minutes
health_check_interval: 1m    # Check every 1 minute (minimum)
```

## API Endpoint

Check system health manually:

```bash
curl http://localhost:1984/api/record/health
```

Response when healthy:
```json
{
  "healthy": true,
  "active_ffmpeg_processes": 5,
  "expected_recordings": 5,
  "newest_recording_age": "2m30s",
  "warnings": [],
  "streams_with_issues": []
}
```

Response when unhealthy (HTTP 503):
```json
{
  "healthy": false,
  "active_ffmpeg_processes": 0,
  "expected_recordings": 5,
  "newest_recording_age": "45m12s",
  "warnings": [
    "No FFmpeg processes running but recordings are configured",
    "Newest recording is 45m12s old (threshold: 30m0s) - recordings may have stopped"
  ],
  "streams_with_issues": ["camera1", "camera2"]
}
```

## Log Messages

### Healthy System
```
[health-check] recording system healthy active_ffmpeg_processes=5 expected_recordings=5 newest_recording_age=2m30s
```

### Unhealthy System + Recovery
```
[health-check] UNHEALTHY recording system detected warnings=["No FFmpeg processes running"] streams_with_issues=["camera1"]
[recovery] starting automatic recovery streams_with_issues=1
[recovery] killing stuck FFmpeg process stream=camera1 pid=12345
[recovery] successfully restarted recording stream=camera1 recording_id=recovery_camera1_1234567890
[recovery] automatic recovery completed recovered=1 failed=0 total_issues=1
```

### Cleanup Protection
```
[recording] health check before cleanup healthy=false active_ffmpeg_processes=0
[recording] UNHEALTHY recording system detected - attempting recovery
[recovery] starting automatic recovery
[recording] SKIPPING cleanup due to unhealthy recording system
```

## Benefits

1. **Fast Detection**: Issues detected within 10 minutes instead of 1 hour
2. **Automatic Recovery**: System self-heals without manual intervention
3. **Data Protection**: Cleanup skipped when recordings have stopped
4. **Detailed Logging**: Clear visibility into health status and recovery actions
5. **Independent Operation**: Health checks run separately from cleanup

## Disabling Health Checks

If you want to disable automatic health monitoring:

```yaml
recording:
  enable_health_check: false
```

Note: Health checks will still run before cleanup cycles for data protection.
