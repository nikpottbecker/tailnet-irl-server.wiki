# Management CLI

`irl-serverctl` is the supported entry point for routine operations.

## Command path

macOS:

```bash
CTL="$HOME/Library/Application Support/IRL Server/app/irl-serverctl"
"$CTL" help
```

Linux:

```bash
irl-serverctl help
```

## Command reference

| Command | Purpose | Changes state? |
|---|---|---|
| `status` | Show version, Tailscale IP, services, stream, history and storage | No |
| `doctor` | Run the complete production-readiness preflight | No |
| `version` | Print installed version | No |
| `check-update` | Compare installed version with the latest GitHub release | No |
| `restart` | Restart MediaMTX and dashboard | Yes; interrupts an active stream |
| `recording status` | Show recording configuration | No |
| `recording list` | List local recording files | No |
| `recording enable` | Enable recording and restart services | Yes |
| `recording disable` | Disable recording and restart services | Yes |

On Linux, `doctor`, all `recording` subcommands and restart require root because configuration and state are deliberately not readable by ordinary users:

```bash
sudo irl-serverctl doctor
sudo irl-serverctl restart
sudo irl-serverctl recording status
sudo irl-serverctl recording list
sudo irl-serverctl recording enable
sudo irl-serverctl recording disable
```

## Example status

```text
Version: 1.8.0
Tailscale: 100.x.y.z
MediaMTX: aktiv
Dashboard: aktiv
Stream: wartet auf Stream
Signal: kein Feed · 0.00 Mbit/s
Zuschauer: 0
Stream-Enden (24 h): 0
Zuletzt live: –
Speicher: ok · 120.4 GiB frei
Aufnahmen: 8 Dateien · 12.35 GiB
```

Status does not print credentials or full stream URLs.

## Production preflight

Run `doctor` before every production:

```bash
# macOS
"$HOME/Library/Application Support/IRL Server/app/irl-serverctl" doctor

# Linux
sudo irl-serverctl doctor
```

The preflight verifies:

- the active address is inside Tailscale's `100.64.0.0/10` range;
- the installed version file is valid;
- separate publisher and reader credentials exist with protected file permissions;
- the MediaMTX and dashboard services are active;
- RTSP, RTMP, HLS, WebRTC and SRT are bound to the current Tailscale address, never a wildcard address;
- the dashboard and localhost-only MediaMTX API are healthy; and
- the recording volume has enough free capacity; and
- an active MediaMTX path is still receiving media bytes instead of being stalled.

Possible final results:

| Result | Exit status | Meaning |
|---|---:|---|
| `BEREIT` | `0` | All required checks pass |
| `BEREIT MIT WARNUNG` | `0` | Required checks pass, but storage is getting low |
| `NICHT BEREIT` | non-zero | At least one required check failed |

The command is read-only and never prints credentials or complete stream URLs. Its exit status makes it suitable for a local monitoring check or a pre-production script.

## Update check

```bash
irl-serverctl check-update
```

The command performs a read-only request to GitHub's latest-release API. It never downloads or installs an update. Follow [Updates, backup and recovery](Updates-Backups-and-Recovery) to upgrade.

## During a live production

Safe read-only commands:

```bash
irl-serverctl status
irl-serverctl doctor
irl-serverctl version
sudo irl-serverctl recording status  # Linux
```

Avoid `restart`, `recording enable` and `recording disable` while live because they restart MediaMTX and break the active contribution path.
