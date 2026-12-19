---
title: "Plex Remote Access Not Working on Android: Green Status, No Playback"
description: "Trace why Plex shows remote access as green while Android playback fails, with triage steps, log checks, and a safe rollback before you change settings."
seo_title: "Plex Remote Access on Android: Green Light but Playback Fails"
seo_description: "Trace why Plex shows remote access as green while Android playback fails, with triage steps, log checks, and a safe rollback before you change settings."
keywords:
  - "plex remote access not working on android"
date: "2026-11-15T18:57:02+08:00"
publishDate: "2026-11-15T18:57:02+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

Plex shows remote access as green on the server, but the Android phone still cannot play anything remotely. When **plex remote access not working on android** presents this way, the server is usually reachable and the failure sits between the phone and the server: a relay fallback, a client-side network path, or a stale connection the app keeps reusing. This guide walks the path in order so you change one thing at a time.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Green status, Android shows "Indirect" or "Relay" | Server not reachable on the public port; Plex Relay is carrying the stream | Plex Web > Settings > Remote Access, then compare the public port to the router forward |
| Green status, playback starts then stalls | Relay bandwidth cap or weak upload on the server side | Server dashboard shows the session as relayed; check upload speed and relay setting |
| Green status, Android says "Cannot connect to server" | Phone on a network that blocks the port or DNS resolution differs | Switch the phone to mobile data only and retest the same title |
| Green status, works on Wi-Fi, fails on cellular | Carrier CGNAT or blocked inbound ports on the phone's network | Compare the server's public IP with the WAN IP on the router |
| Green status, only one device fails | Stale app cache or an old server connection entry on the phone | Sign out and back in on the Android app, then re-add the server |

## Confirm what "green" actually means

The green indicator only says the server completed its own reachability test against the public port. It does not prove the Android device can reach that port, and it does not prove the stream will not fall back to relay. Start by reading the real state on the server.

1. Open Plex Web on the server machine at `http://127.0.0.1:32400/web`.
2. Go to **Settings > Remote Access**. Note the public address and port shown, and whether it says "Fully accessible outside your network."
3. Open the **Dashboard** (Activity) and start a remote play from the phone. Watch whether the session is labeled **Remote** or **Indirect**.
4. If it says Indirect, the stream is going through Plex Relay. That is the single most useful signal in this whole diagnosis.

If the session is Indirect, the server's public port is not usable from outside, regardless of the green light. Work through the port path before touching the Android app.

## Test the path from outside your own network

A green light on the server proves nothing about the path your phone uses. Test from a network that is not your LAN.

```bash
# From a laptop on mobile hotspot or another network
curl -sS -o /dev/null -w "%{http_code} %{time_total}s\n" \
  http://YOUR_PUBLIC_IP:32400/identity

# Check whether the port is open from the internet
nc -vz YOUR_PUBLIC_IP 32400

# Compare the router WAN address with what Plex reports
curl -s https://plex.tv/api/v2/server/attributes 2>/dev/null | head -c 400
```

A `200` from the identity endpoint means the port is reachable. A timeout or refused connection means the forward is wrong, the ISP is blocking it, or you are behind carrier-grade NAT. If the router WAN address differs from the public IP Plex reports, you are almost certainly behind CGNAT. That case is covered in [Plex Port Forwarding Not Working Because of CGNAT: Confirm and Recover](/guides/plex-remote-access-help-plex-port-forwarding-not-working-1794652215-3/).

## Read the server logs for the failed session

Logs tell you whether the phone ever reached the server. On Linux the log lives at `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log`. On Windows it is under `%LOCALAPPDATA%\Plex Media Server\Logs`. On macOS it is `~/Library/Application Support/Plex Media Server/Logs`.

```bash
# Follow the log while you press play on the phone
tail -f "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log" \
  | grep -Ei "relay|remote|connection|client"
```

Look for lines mentioning `relay`, `indirect`, or repeated connection attempts from the phone's IP. Repeated attempts with no successful session usually mean the phone cannot reach the public port and is falling back. A single clean connection followed by a stall points at bandwidth or transcoding instead.

## Fix the Android side without breaking the server

If the server path checks out and the phone still fails, work the client in this order. Each step is reversible.

1. **Force a fresh connection.** In the Android app, open the account menu, sign out, then sign back in. This clears cached server entries that may point at an old address.
2. **Remove and re-add the server.** In the app's server list, remove the server and add it again by its public address. This forces a new connection negotiation.
3. **Clear app cache.** Android Settings > Apps > Plex > Storage > Clear cache. Do not clear data unless you are prepared to sign in again.
4. **Test on mobile data only.** Turn off Wi-Fi on the phone and retest. If it works on cellular but not Wi-Fi, the problem is the Wi-Fi network, not Plex.
5. **Check the phone's private DNS.** Android Settings > Network > Private DNS. If it is set to a custom resolver, switch to Automatic and retest. Some resolvers fail to resolve the server's public hostname.

If the session still shows Indirect after all of this, the problem is on the server or router side, not the phone. Return to the port path.

## Verify the fix with a pass condition

A fix is only confirmed when all three of these are true at the same time:

- The Plex Dashboard shows the Android session as **Remote**, not Indirect.
- Playback runs for at least two minutes without stalling on the same title.
- The `curl` identity test from an outside network returns `200`.

If any one of these fails, do not change more settings. Revert to the last known-good state and re-test.

## Backup and rollback before you change anything

Before editing router forwards or Plex settings, capture the current state so you can return to it.

```bash
# Back up the Plex preferences file (Linux)
cp "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml" \
   ~/Preferences.xml.bak

# Note the current router forward so you can restore it
# Example: record the rule in your router's port forwarding page
```

On the router, screenshot or write down the existing port forward rule: external port, internal IP, internal port, and protocol. If a change makes things worse, restore that exact rule and restart the Plex service. On Linux: `sudo systemctl restart plexmediaserver`. On Windows, restart the Plex Media Server service from Services.

If you changed the Plex remote access port, set it back to the previous value in **Settings > Remote Access > Manually specify public port**, then restart the server and re-test.

## When the path is more complex

If you have multiple routers, a mesh network, a VPN, or an ISP that blocks inbound ports, the simple checks above may not isolate the fault. The [diagnostic kit](/diagnostic-kit/) walks through layered network paths and is the right next step for those environments. If you would rather have the path traced with you, you can [book a session](/#consult).

For related failure modes, see [Plex Remote Access Not Working After Router Change: Fix Green Light but No Playback](/guides/plex-remote-access-help-plex-remote-access-not-working-after-r-1794652208-1/) and [Plex Remote Access Not Working: Diagnose the Path Before Changing Settings](/guides/plex-remote-access-help/).

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## FAQ

### Why does Plex show green but Android still says Indirect?

The green light only confirms the server's own reachability test. The Android app may still be routed through Plex Relay if the phone cannot reach the public port, which happens with CGNAT, a blocked port, or a DNS mismatch on the phone.

### Does clearing the Plex app cache on Android fix remote access?

It can fix stale connection entries, but it will not fix a blocked port or CGNAT. Clear the cache only after you have confirmed the server port is reachable from an outside network.

### Why does remote playback work on Wi-Fi but fail on cellular?

Your carrier may be using CGNAT or blocking inbound ports, which prevents the phone from reaching the server's public address. Test the server port from an outside network to confirm before changing carrier settings.

### Should I disable Plex Relay to force a direct connection?

Disabling relay can help you see the real failure, but it will not fix a blocked port. Use it as a diagnostic step, then restore it once the direct path works.
