# WireGuard Manager (Linux)

Welcome to the **WireGuard Manager** wiki.

WireGuard Manager is a lightweight Kodi service addon that manages native
WireGuard VPN tunnels on Linux systems — Raspberry Pi, desktop distros, and
other Linux hosts. It builds, monitors, and tears down tunnels end to end:
provider configuration, killswitch enforcement, dead-link recovery, and
session state are all handled by the addon itself.

## Highlights

- **Native WireGuard** — no third-party VPN clients required
- **Provider-ready** — built-in support for **Mullvad**, **NordVPN**, **PIA**
  and **Custom** (bring your own `.conf`)
- **Killswitch** — enforced through a dedicated iptables chain
  (`LINUX_WG_KILLSWITCH`); stale rules are purged at startup
- **Tunnel checker** — a ~60 s watchdog loop performs end-to-end connectivity
  checks and forces a reconnect when a dead link is confirmed
- **Cycle-fail breaker** — repeated connect failures open a breaker: the dead
  tunnel is taken down cleanly and the addon waits for user action instead of
  flapping
- **Auto-connect at start** — optionally restore the last-used
  VPN profile when Kodi starts (last-profile state via `vpn_last_profile.txt`)
- **Disconnect on start**  — optionally force-break all active
  VPN sessions at Kodi start for a clean slate

## Status

Current release line: **0.9.0~rc** (release candidate).

All rc-scope features are end-to-end tested. The addon is in a burn-in period
before the stable (1.0.1) release.

## Wiki pages

- [Home](Home)
- [Coexisting with other network setups](Coexisting-with-other-network-setups)
- *(more pages: add here as they are written)*

## Quick start

1. Install the addon on your Kodi device (Linux)
2. Pick a provider (Mullvad / Nord / PIA / Custom)
3. Import or refresh your provider credentials/keys
4. Connect via the addon menu

## Compatibility

Runs on Linux hosts with:
- a recent kernel with WireGuard support
- Python 3 (bundled with Kodi)
- `iptables` access for the killswitch chain

Developed and tested on Raspberry Pi 5 (LibreELEC dev environment) and Debian 13.

## Contributing & issue reporting

Bug reports and feature requests go to the
[issues page](https://github.com/BrodjagaRatnik/service.wireguard.manager.linux/issues).
Please include:
- addon version (from `addon.xml`)
- relevant `kodi.log` lines around the event
- output of `ls /sys/class/net` and `sudo iptables -L -n` if the issue
  involves networking

*Created by Doemela*