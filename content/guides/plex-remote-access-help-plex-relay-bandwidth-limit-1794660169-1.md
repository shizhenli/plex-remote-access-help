---
title: "Plex Relay Buffers at 1–2 Mbps: Confirm the Relay Bandwidth Limit"
description: "Find out whether Plex Relay's 1–2 Mbps cap is causing your buffering, how to confirm it in logs, and how to restore direct remote playback safely."
seo_title: "Plex Relay Bandwidth Limit: 1 Mbps Cap, Buffering, and Fixes"
seo_description: "Find out whether Plex Relay's 1–2 Mbps cap is causing your buffering, how to confirm it in logs, and how to restore direct remote playback safely."
keywords:
  - "plex relay bandwidth limit"
date: "2026-11-15T18:57:02+08:00"
publishDate: "2026-11-15T18:57:02+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

Remote playback stalls a few minutes in, the client shows a low bitrate, and the Plex dashboard reports the stream is going through Relay. In most cases the cause is the **plex relay bandwidth limit**: Plex Relay caps remote streams at roughly 1 Mbps for free accounts and 2 Mbps for Plex Pass, so any source above that ceiling is transcoded down and buffers whenever the connection dips.

Relay is a fallback path, not a substitute for direct remote access. It exists so a server behind a strict NAT or CGNAT can still be reached. Treating it as the normal route is what produces the buffering you are seeing.

## Quick triage: is Relay actually the bottleneck?

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Dashboard shows "Relay" and bitrate pinned near 1–2 Mbps | Relay cap in effect | Plex dashboard Now Playing detail, then `Plex Media Server.log` |
| Buffering starts 30–120 seconds in, then recovers, then repeats | Transcode buffer starving at capped bitrate | Server CPU/GPU load during playback and transcode speed in logs |
| Direct play works on LAN, fails only remotely | Remote access path is down, Relay is carrying the stream | Settings > Remote Access status and manual port test |
| Remote Access shows green but playback still uses Relay | Port forward or NAT mapping not reachable from outside | External port check from a cellular connection |
| Only high-bitrate files buffer; SD files play fine | Source bitrate exceeds the Relay ceiling | File bitrate in media info versus the cap |

## Confirm the cap before changing anything

Start on the server. Open the Plex web app, then **Settings > [your server] > Remote Access**. Note whether it says the server is fully accessible or that it is using Relay. A green status here does not prove the client is connecting directly; it only means Plex's reachability check succeeded.

Next, watch an actual remote session. Open the **Activity > Dashboard** view while the remote client plays. Expand the session row and look at the connection type and the reported bandwidth. If it reads Relay and the bandwidth sits at or just under 1 Mbps (or 2 Mbps with Plex Pass), the cap is active.

For a definitive answer, read the server log. On Linux the default path is `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log`. On Windows it is `%LOCALAPPDATA%\Plex Media Server\Logs\Plex Media Server.log`. On macOS it is `~/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log`.

```bash
# Linux: watch for relay and transcode decisions in real time
tail -f "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log" \
  | grep -Ei "relay|transcode|bandwidth|bitrate"

# Windows PowerShell equivalent
Get-Content "$env:LOCALAPPDATA\Plex Media Server\Logs\Plex Media Server.log" -Wait \
  | Select-String -Pattern "relay|transcode|bandwidth|bitrate"
```

Lines mentioning `relay` alongside a session start, followed by a transcode decision, confirm the stream is being routed and re-encoded. If you see a direct connection line instead, the cap is not your problem and you should look at the client's own bandwidth settings or the ISP path.

To reproduce cleanly, force the client off your LAN. Disable Wi-Fi on a phone, use cellular data, and play the same file that buffered. Compare the dashboard connection type against what you saw on Wi-Fi. If Wi-Fi shows direct play and cellular shows Relay at 1–2 Mbps, the diagnosis is settled.

## Repair the path, not the cap

You cannot raise the Relay ceiling through a setting. The fix is to make the client connect directly, or to reduce the stream to fit inside the cap.

1. **Verify the external port.** In Settings > Remote Access, note the manual public port. From a device outside your network, test that port with a port checker. If it is closed, the client will always fall back to Relay.
2. **Check for CGNAT.** Compare the WAN address in your router with the address a public IP lookup returns. If they differ, your ISP is sharing addresses and port forwarding cannot work. See [Plex Port Forwarding Not Working Because of CGNAT: Confirm and Recover](/guides/plex-remote-access-help-plex-port-forwarding-not-working-1794652215-3/) for the confirmation steps.
3. **Recreate the forward after router changes.** If you recently replaced or reconfigured the router, the old mapping is gone. Follow [Plex Remote Access Not Working After Router Change: Fix Green Light but No Playback](/guides/plex-remote-access-help-plex-remote-access-not-working-after-r-1794652208-1/).
4. **Set a client-side quality ceiling.** If direct access is genuinely impossible, cap the remote client at 1 Mbps (or 2 Mbps with Plex Pass) so the transcode matches the Relay ceiling instead of fighting it. In the Plex client, open Settings > Video Quality > Remote Streaming and choose a value at or below the cap.
5. **Prefer direct play for the source.** Choose files whose bitrate fits under the ceiling, or let the server transcode to a lower target so the buffer is not starved.

If the path is still unclear after these steps, the broader walkthrough in [Plex Remote Access Not Working: Diagnose the Path Before Changing Settings](/guides/plex-remote-access-help/) covers the order of checks.

## Verification pass condition

After any change, repeat the cellular test. The repair is confirmed only when the dashboard shows a direct connection for the remote session and the reported bandwidth matches the source bitrate rather than sitting at 1–2 Mbps. If the session still reports Relay, the fix has not taken effect, regardless of what the Remote Access status page says.

## Backup and rollback

Before editing router port forwards or Plex network settings, export a router configuration backup if your firmware supports it, and record the current manual public port and any custom access URL. In Plex, note the values under Settings > [server] > Network before changing them. To roll back, restore the router backup or re-enter the previous port and forward, then restart Plex Media Server so it re-registers with Plex's reachability service. Keep the old settings written down; a rollback that depends on memory is not a rollback.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## FAQ

### Does Plex Pass remove the Relay bandwidth limit?
No. Plex Pass raises the Relay ceiling from roughly 1 Mbps to roughly 2 Mbps. It does not remove the cap or make Relay equivalent to a direct connection.

### Why does my remote stream buffer even though my upload speed is fast?
Because the stream is going through Relay, which is capped regardless of your upload. Check the dashboard connection type first; if it says Relay, the cap is the constraint, not your ISP speed.

### Can I change the Relay bandwidth limit in Plex settings?
There is no user-facing setting to raise it. The only reliable fix is to restore direct remote access so the client bypasses Relay entirely.

### Is Relay safe to leave on permanently?
It is a fallback, not a permanent solution. Leaving it on means every remote stream is capped and transcoded, which increases server load and produces the buffering you are trying to eliminate.

## When to escalate

If you have confirmed the cap, restored the port forward, ruled out CGNAT, and the session still falls back to Relay, the problem is likely in the network path or the client environment. For multi-router, VLAN, or VPN setups, the [diagnostic kit](/diagnostic-kit/) walks through the checks in order. If you would rather have the path reviewed directly, you can [request a consultation](/#consult) with your current settings and logs.

For relay-specific playback behavior beyond the cap, see [Plex Relay Not Working: Stop Relay Playback Buffering](/guides/plex-remote-access-help-plex-relay-not-working-1794660204-8/).
