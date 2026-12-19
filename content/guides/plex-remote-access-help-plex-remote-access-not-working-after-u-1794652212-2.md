---
title: "Plex Remote Access Not Working After Update: Green Light, No Playback"
description: "Diagnose Plex remote access that reports green after an update but fails to play: verify the real path, repair safely, and roll back if needed."
seo_title: "Plex Remote Access After Update: Green Status, Playback Fails"
seo_description: "Diagnose Plex remote access that reports green after an update but fails to play: verify the real path, repair safely, and roll back if needed."
keywords:
  - "plex remote access not working after update"
date: "2026-11-14T19:38:03+08:00"
publishDate: "2026-11-14T19:38:03+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

If **plex remote access not working after update** is your symptom, the green "Fully accessible outside your network" indicator is misleading you. The update changed something on the server side — a reset preference, a new default, a firewall rule, or a certificate — while Plex's own reachability probe still passes. That probe proves nothing about whether a remote client can negotiate and sustain a stream.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Green status, remote client spins then errors | Relay fallback or stale secure-connection setting | Settings > Network > Secure connections and Relay toggle |
| Green status, playback starts then stalls | Upload bandwidth or transcoding after a new default | Dashboard > Now Playing, then Activity |
| Status flips green to red every few minutes | Port mapping lost or router UPnP lease expired | Router port table vs. Plex manual port |
| Remote works on cellular, fails on hotel/office Wi-Fi | Client-side DNS or captive network blocking | Test the same client on a different network |
| Update installed, server unreachable even locally | Service failed to start or library database migration | Server logs and OS service status |

## Confirm the failure before touching settings

Reproduce the problem from a network that is genuinely outside your LAN. A phone on cellular data with Wi-Fi disabled is the cleanest test; a laptop on a guest network works too. Note the exact time, the client, and whether the stream fails at connect, at transcode start, or mid-playback.

Then read the server log. On Linux the default path is `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log`. On Windows it is `%LOCALAPPDATA%\Plex Media Server\Logs`. On macOS it is `~/Library/Application Support/Plex Media Server/Logs`. Tail it while you trigger the remote play:

```bash
# Linux example: watch connection and relay decisions live
tail -f "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log" \
  | grep -Ei "relay|NAT|port|connection|transcode|secure"
```

Look for lines mentioning `Relay`, `NAT`, `publicAddress`, or repeated connection attempts from the remote client's IP. A stream that routes through `relay.plex.tv` explains a green status with failed playback: the probe passed, but the relay path is too slow or blocked.

Check the service actually restarted cleanly after the update:

```bash
# Linux (systemd)
systemctl status plexmediaserver --no-pager
journalctl -u plexmediaserver -n 50 --no-pager
```

On Windows, confirm the Plex Media Server service is running in `services.msc`. On macOS, check the menu bar icon and the Plex Media Server process in Activity Monitor. If the service is down, nothing else matters yet.

## Safe repair sequence

Work in this order and re-test after each change so you know which one fixed it.

1. **Re-enter the manual port.** Open Settings > Network, confirm "Manually specify public port" is still checked, and re-save the same port. Updates occasionally clear this or reset it to 32400. Save, then wait for the status to settle.
2. **Check Secure connections.** Set it to Preferred rather than Required while diagnosing. Required can reject clients whose certificates or clock are off after an update. Return it to Preferred or Required once playback works.
3. **Verify the router mapping still exists.** Compare the router's port-forward table against the server's current LAN IP. If the server's IP changed after a reboot, the old rule points nowhere. Recreate the rule for the current address.
4. **Test with Relay disabled briefly.** Turning off "Enable Relay" forces a direct connection attempt. If remote playback then fails outright, the direct path is broken and the green light was relay-assisted. Re-enable Relay afterward.
5. **Restart the server, not just the app.** A full service restart clears stale NAT state. On Linux: `sudo systemctl restart plexmediaserver`.

If the direct path is the problem, the underlying cause is often outside Plex — a carrier-grade NAT or a changed router. The [path diagnosis guide](/guides/plex-remote-access-help/) walks through isolating where the connection breaks, and [the CGNAT confirmation steps](/guides/plex-remote-access-help-plex-port-forwarding-not-working-1794652215-3/) cover the case where no port forward can ever work.

## Verification pass condition

You are done when a remote client on cellular data, with Relay disabled, plays a video for at least two minutes without buffering, and the server log shows a direct connection from the client's public IP rather than `relay.plex.tv`. Re-enable Relay afterward as a fallback. If the stream only works with Relay on, treat it as a direct-path failure, not a fix.

## Backup and rollback

Before changing more settings, export what you have. Copy the Preferences file so you can restore it:

```bash
# Linux: back up Plex preferences before further edits
cp "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml" \
   ~/Preferences.xml.bak
```

On Windows the file is `%LOCALAPPDATA%\Plex Media Server\Preferences.xml`; on macOS it is under `~/Library/Application Support/Plex Media Server/`. If a change makes things worse, stop the service, restore the backup over the original, and restart. If the update itself is the cause and no setting change helps, reinstall the previous Plex Media Server version from your package manager or the official download archive, then restore the backup. Keep the backup until remote playback is confirmed stable.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## FAQ

### Why does Plex show green but remote playback still fails after an update?

The green indicator reflects Plex's reachability probe, not a full stream test. After an update, the probe can pass through Relay or a cached mapping while the actual media path is blocked or too slow. Disable Relay temporarily and test from cellular data to see whether a direct connection really works.

### Did the update change my port forwarding?

It can. Updates sometimes reset the manual port setting or the server's LAN address changes after a reboot, leaving the router rule pointing at the wrong device. Re-check Settings > Network and the router's port table side by side.

### Should Secure connections be set to Required?

Not while diagnosing. Required can reject clients with clock skew or stale certificates after an update. Use Preferred until playback is confirmed, then tighten it if your clients support it.

### When is this beyond a settings fix?

If direct connections fail from every external network and the router mapping is correct, the block is likely upstream — CGNAT, an ISP filter, or a double NAT. For multi-network or multi-server setups, the [diagnostic kit](/diagnostic-kit/) helps map the full path, and you can [book a consultation](/#consult) if you want a second pair of eyes on the topology. If you are testing from a phone specifically, see the [Android-specific checks](/guides/plex-remote-access-help-plex-remote-access-not-working-on-andr-1794652238-7/).
