# Troubleshooting

Start with read-only checks. Redact private addresses and complete URLs before sharing output.

## First five minutes

1. Check Tailscale on server and client.
2. Run `irl-serverctl status`.
3. Run the platform self-test from the source checkout.
4. Read the most recent service errors.
5. Decide which leg is failing: iPhone → server or server → receiver.

## Dashboard does not open

### Check Tailscale

```bash
tailscale status
tailscale ip -4
```

On macOS, the CLI is inside the app bundle:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale ip -4
```

Confirm the client can reach the server's current `100.x.y.z` address and that policy allows TCP `8090`.

### Check services

```bash
# Linux
systemctl is-active irl-mediamtx irl-dashboard

# macOS
launchctl print "gui/$(id -u)/com.nik.irl-mediamtx"
launchctl print "gui/$(id -u)/com.nik.irl-dashboard"
```

If the Tailscale IP changed, rerun the installer so listeners and links are regenerated.

## Tailscale fails in a Proxmox LXC

```bash
test -c /dev/net/tun && echo "TUN available"
```

If nothing prints, expose `/dev/net/tun` to the container. Then confirm `tailscaled` is running and complete `tailscale up`.

## Moblin cannot connect

- Confirm Safari on the iPhone can open the dashboard.
- Re-import the current profile instead of using an old saved URL.
- Confirm the dashboard is waiting, not reporting the media server unavailable.
- Check MediaMTX logs for an authentication rejection.
- Try RTMP fallback if the mobile network blocks SRT/UDP.
- Reduce bitrate/resolution and increase latency on an unstable uplink.
- Remember that a second publisher replaces the first on the single `live` path.

## Dashboard is live but OBS is black

The sender → server leg works. Focus on the receiver:

- Disable **Local File** in the OBS Media Source.
- Set **Input Format** to `mpegts`.
- Copy a fresh SRT reader URL.
- Confirm the OBS computer is on Tailscale and policy permits UDP `8890`.
- Hide/show the source or reopen its properties.
- Test the RTSP URL in VLC to separate OBS configuration from server output.

## Dashboard never changes to live

The server is not receiving a ready publisher:

- Confirm Moblin is actually streaming, not only previewing.
- Verify the selected Moblin stream is the imported Tailnet profile.
- Check that its URL uses the current Tailscale IP.
- Look for authentication errors in MediaMTX logs.
- Copy/import again after any credential rotation.

## Dashboard says STREAM HÄNGT

MediaMTX still has a publisher on the `live` path, but the inbound byte counter has not advanced for at least eight seconds.

- Keep the dashboard open for another sample; the state clears automatically when bytes resume.
- Check Moblin's connection and current upload bitrate.
- Move to a stronger network or reduce resolution/bitrate before reconnecting.
- Increase SRT latency when the uplink has heavy jitter.
- Check MediaMTX logs for an interrupted or replaced publisher.
- If the state persists after Moblin has stopped, restart the media service outside an active production.

`irl-serverctl doctor` exits non-zero while an active feed is stalled, so the condition can also be detected by a local monitor.

## Authentication rejected

Do not manually repair the password inside a URL. Copy/import fresh URLs from the dashboard. Old URLs stop working after rotation.

## Service stopped

Linux:

```bash
sudo systemctl restart irl-mediamtx irl-dashboard
sudo journalctl -u irl-mediamtx -u irl-dashboard -b -n 100 --no-pager
```

macOS:

```bash
"$HOME/Library/Application Support/IRL Server/app/irl-serverctl" restart
tail -n 100 "$HOME/Library/Application Support/IRL Server/logs/"*-error.log
```

## Storage is warning or critical

1. Do not delete unknown files under pressure.
2. Check recording state and list recordings.
3. If live recording is not required, disable it; this restarts services.
4. Copy completed recordings to separate storage.
5. Verify copied media.
6. Remove only files you have positively identified and backed up.
7. Configure a finite `RECORDING_DELETE_AFTER` before future long runs.

The application warns but does not perform emergency deletion.

## Recording is enabled but no file appears

- A publisher must be live before MediaMTX writes media.
- Wait for the configured segment to close before expecting a finalized file.
- Confirm the dashboard says recording is active.
- Check directory ownership and free space.
- Review MediaMTX errors.
- Run the end-to-end test from a development checkout.

## Connection history seems to show an outage during update

Expected: installers and restart commands reload both services. The tracker records the observed offline/online transitions and cannot label planned maintenance separately.

## Collect a safe issue report

Include:

- Tailnet IRL Server version
- Server OS and architecture
- Exact reproduction steps
- Whether dashboard state is waiting, live or server unavailable
- Redacted self-test output
- Relevant redacted log lines
- Storage state if recording is involved

Never include:

- `credentials.env`
- Complete SRT/RTSP/RTMP URLs
- Unredacted private Tailnet addresses
- Recording content

Open a [bug report](https://github.com/nikpottbecker/tailnet-irl-server/issues/new/choose) only after removing those values.
