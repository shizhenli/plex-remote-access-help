---
title: "Jellyfin Remote Access Without Port Forwarding: When CGNAT Blocks the Port"
description: "Stuck at the CGNAT blocks port forwarding step? Learn how to confirm CGNAT, test alternatives for jellyfin remote access without port forwarding, and recover safely."
seo_title: "Jellyfin Remote Access Without Port Forwarding: When CGNAT Blocks the Port"
seo_description: "Stuck at the CGNAT blocks port forwarding step? Learn how to confirm CGNAT, test alternatives for jellyfin remote access without port forwarding, and recover safely."
keywords:
  - "jellyfin remote access without port forwarding"
date: 2026-11-21T15:42:21+08:00
publishDate: 2026-11-21T15:42:21+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are trying to reach your Jellyfin server from outside your home, but your router cannot expose the port because your ISP uses CGNAT.

## Confirm the CGNAT block before changing anything

Open your router's status page and note the WAN IPv4 address. Then visit a public IP-check page from a device on the same network and note the address it reports. If the router WAN address falls in 100.64.0.0/10 or differs from the public address, CGNAT is confirmed and port forwarding cannot work. If the two addresses match, stop here: the problem is local port forwarding, not CGNAT.

## Test a no-forwarding path

Because inbound ports are unavailable, use an outbound tunnel or relay instead of router rules. Install a tunnel client on the Jellyfin host, point it at your local Jellyfin port (usually 8096), and start the tunnel. From a mobile network, open the tunnel's public URL in a browser. A Jellyfin login page means the path works; a timeout means the tunnel client is not running or the local port is wrong. This is the practical route for **jellyfin remote access without port forwarding**.

## Verification test

Disconnect your phone from Wi-Fi, load the tunnel URL, sign in, and play a short clip. Success is a playing stream over cellular data. Then restart the tunnel client and repeat once to confirm it survives a restart.

## Rollback and recovery

If playback fails, stop the tunnel client and remove its startup entry; your router configuration was never changed, so local access is unaffected. Keep the tunnel URL private, since it bypasses your router firewall. If the tunnel test still times out, [ask for help](/#consult) with your WAN address, public address, and tunnel log.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")
