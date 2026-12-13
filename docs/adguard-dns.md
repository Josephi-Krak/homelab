# AdGuard Home: network-wide DNS ad blocking

AdGuard Home runs in a small LXC container (256 MB RAM, 1 core) and is the DNS server for the home network. Every device that uses it gets ads and trackers blocked, with no app needed on the device.

## What it can and can't do

- ✅ Blocks trackers, app telemetry and most banner ads (by domain name)
- ❌ Can't block YouTube / Instagram / Twitch ads: they come from the same domains as the content
- ❌ Can't see inside HTTPS, only *which* domains a device looks up
- ❌ Devices with their own DNS, a VPN, or browser "secure DNS" skip it entirely

## Configuration

| Setting | Value | Why |
|---|---|---|
| Upstream DNS | Quad9 + Cloudflare over DNS-over-HTTPS, load balanced | Encrypted to the upstream, two providers for redundancy |
| Blocklists | AdGuard DNS filter + HaGeZi Pro | HaGeZi Pro added for wider coverage |
| Rate limit | 100 requests/s **per device** | Was 20/s for the whole LAN; with guests over, normal traffic could hit it |
| Custom rules | `mask.icloud.com`, `mask-h2.icloud.com` → NXDOMAIN | Turns off iCloud Private Relay on home Wi-Fi, so iPhones actually use AdGuard |
| Query log | 90 days | Enough history to troubleshoot |

The config file is backed up before changes.

**Baseline before adding HaGeZi Pro:** 11.5% of lookups blocked, 10 devices, about 12,000 lookups a day.

## Troubleshooting: devices bypassing the ad blocker

**Symptom:** a guest's Windows PC showed **0 lookups** in the AdGuard query log, even though it was on the home Wi-Fi. A smart TV was the same.

**Investigation:**
1. Found that the router's DHCP hands out **two** DNS servers to every device.
   - Primary: AdGuard (filtered)
   - Secondary: the router itself, which forwards to the ISP (not filtered)
2. Windows doesn't strictly prefer the primary. It sticks with whichever server answers fastest, so it can end up using the unfiltered one for everything.
3. My own PC wasn't affected because its DNS is set manually to AdGuard and ignores what DHCP offers.

**Fix:** set both DNS entries in the router's DHCP to AdGuard (or leave the secondary empty).

**Trade-off:** if the server goes down, nobody on the network can resolve names until it's back. That's acceptable for a home network, and quick to undo by putting the router back as secondary.

**Status:** diagnosed; the router change is still pending.

## Decided not to do (for now)

- **AdGuard as DNS for all Tailscale devices** (ad blocking away from home). Downside: if the server is down, DNS breaks on every device on the VPN, even away from home.

## Quick checks

```bash
# Is blocking working? A blocked domain returns 0.0.0.0
dig @<adguard-ip> doubleclick.net

# Something broke because of a blocklist?
# → find the domain in the Query Log → Unblock
```
