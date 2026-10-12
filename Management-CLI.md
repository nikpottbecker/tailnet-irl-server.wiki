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
| `version` | Print installed version | No |
| `check-update` | Compare installed version with the latest GitHub release | No |
| `restart` | Restart MediaMTX and dashboard | Yes; interrupts an active stream |
| `recording status` | Show recording configuration | No |
| `recording list` | List local recording files | No |
| `recording enable` | Enable recording and restart services | Yes |
| `recording disable` | Disable recording and restart services | Yes |

On Linux, all `recording` subcommands require root because recording configuration and state are deliberately not readable by ordinary users. Restart also requires root:

```bash
sudo irl-serverctl restart
sudo irl-serverctl recording status
sudo irl-serverctl recording list
sudo irl-serverctl recording enable
sudo irl-serverctl recording disable
```

## Example status

```text
Version: 1.6.0
Tailscale: 100.x.y.z
MediaMTX: aktiv
Dashboard: aktiv
Stream: wartet auf Stream
Zuschauer: 0
Stream-Enden (24 h): 0
Zuletzt live: –
Speicher: ok · 120.4 GiB frei
Aufnahmen: 8 Dateien · 12.35 GiB
```

Status does not print credentials or full stream URLs.

## Update check

```bash
irl-serverctl check-update
```

The command performs a read-only request to GitHub's latest-release API. It never downloads or installs an update. Follow [Updates, backup and recovery](Updates-Backups-and-Recovery) to upgrade.

## During a live production

Safe read-only commands:

```bash
irl-serverctl status
irl-serverctl version
sudo irl-serverctl recording status  # Linux
```

Avoid `restart`, `recording enable` and `recording disable` while live because they restart MediaMTX and break the active contribution path.
