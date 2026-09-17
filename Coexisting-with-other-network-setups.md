This addon manages its own WireGuard tunnels, killswitch chain, and session
state. It assumes it is the *only* VPN/network-integrity layer on the box.
Other network tooling (Docker, libvirt, other VPN clients, bridging daemons)
can interfere with the addon or vice versa. This page describes the known
limitations, how the recovery layers fit together, and how to diagnose a
conflict.

## Two "watchdogs" - who does what

The addon has two separate monitoring layers, and knowing which is which
saves a lot of confusion when something looks wrong:

| Layer | Where it runs | What it watches | Where its logs go |
|---|---|---|---|
| VPN Route Watchdog | Integrated thread inside the Kodi monitor service (since v1.0.5; standalone systemd service up to v1.0.4) | Physical link (blackout), tunnel interface presence, default route, interface transitions, connector activity | kodi.log (helper subprocess also writes to standalone_wm.log) |
| Tunnel Checker | Inside the Kodi monitor service | The tunnel's data path (connectivity ping) and recovery | kodi.log |

Key behaviors of each layer:

**VPN Route Watchdog (integrated service thread)**
- Detects total physical disconnects and triggers the blackout UI.
- Detects "internet up but tunnel interface missing" or "physical link up but
  no default route" and triggers the reconnect helper.
- Does not perform data-path checks: if the WireGuard server dies, the
  interface and routes stay up, so from its perspective the box is healthy.
- Pauses entirely while a manual session is active (shield logic) - it will
  never touch a user-chosen session.
- Pauses while a connector lock is held, and resumes when it releases.
- A session gate suppresses reconnect-helper spawns when no active session
  exists on disk (v1.0.5) - cold boots without a session stay silent.
- Since v1.0.5 the watchdog runs as a thread in the Kodi service process.
  Upgrading from v1.0.4 or earlier removes the legacy
  `systemd --user` unit automatically; no journalctl output is produced
  anymore.
- Read its logs with:

      grep -iE "service.wireguard.manager" ~/.kodi/temp/kodi.log

Useful watchdog markers in kodi.log:

| Log line | Meaning |
|---|---|
| Service Launcher: Integrated watchdog thread started. | Watchdog came up with the Kodi service (v1.0.5) |
| Service: SHIELD ACTIVE - SESSION FOUND. Pausing watchdog. | A manual session exists; watchdog holds off |
| Shield cleared. Resuming watchdog operation. | Shield released, watchdog resumes |
| Watchdog Check: Active connector lock found. Pausing evaluation until released. | A connect/disconnect sequence is in flight |
| Watchdog Check: Connector lock released. Resuming evaluation. | Sequence finished; evaluation resumed |

The reconnect helper (when spawned) logs to
`~/.kodi/userdata/addon_data/service.wireguard.manager.linux/standalone_wm.log`
(with timestamps and PIDs), since it runs outside the Kodi process. On every
Kodi restart the previous generation is rotated to `standalone_wm.log.old`,
so one generation of history is preserved.

**Tunnel Checker (Kodi monitor)**
- Runs a tunnel sanity check every 300 seconds, if the Check Tunnel setting
  is enabled: interface discovery, data-path verification (routing ping),
  recovery on a dead link (disconnect, reconnect, up to 3 candidate profiles,
  then a cycle-fail breaker after repeated failures).
- While Kodi is actively playing a stream, checks are postponed by design.
- This is the layer that reacts to a dead WireGuard server.
- Shows a reconnect-failure dialog with a "Retry now" option (once per outage
  episode) and a notification when the cycle-fail breaker trips (v1.0.3).

Tip: if you kill the WireGuard server to test, expect the Tunnel Checker to
react (within ~5 minutes, with nothing playing), not the route watchdog.

## Is the tunnel checker alive?

Because the happy path is quiet by design, here is how to verify the tunnel
checker is breathing:

1. Confirm the Check Tunnel setting is enabled - without it, the health
   check never runs.
2. Leave Kodi idle on the home screen (no playback) for ~7 minutes.
3. Check the log:

       grep -iE "service.wireguard.manager" ~/.kodi/temp/kodi.log | tail -30

Relevant markers (promoted to info level as of v1.0.3; debug level in v1.0.2):

| Log line | Meaning |
|---|---|
| [IFACE-STATE] Default interface reported: ... | Health check ran and found the tunnel |
| [PING] Result: rc=0, ... | Data-path verification passed |
| Data path verification failed via ICMP | Tunnel is up but not passing traffic |
| Tunnel Check: ... reconnect ... | Recovery sequence triggered |
| Cycle-fail breaker open | Auto-recovery stopped after repeated failures |

If the setting is enabled and no check markers appear over several minutes
of idle time, please report your log excerpt in the
[discussions](https://github.com/BrodjagaRatnik/service.wireguard.manager.linux/discussions).

## Why conflicts happen with other network tooling

The addon touches three shared areas of the system:
1. Network interfaces - WireGuard interfaces are scanned via sysfs
   (/sys/class/net) to discover active tunnels and leftover interfaces.
2. iptables - the killswitch lives in a dedicated chain
   (LINUX_WG_KILLSWITCH). The addon creates, verifies, and tears down this
   chain, and purges stale rules at startup.
3. Routing - a route is installed over the active WireGuard interface,
   and the tunnel checker performs end-to-end connectivity tests (routing
   ping) to detect dead links.

Any external component that also manipulates interfaces, firewall chains, or
the default route can collide with these steps.

Since v1.0.5, the addon's IPv6 management targets only physical NetworkManager
connections (ethernet/wireless, including legacy 802-3-ethernet and
802-11-wireless types). Third-party connection profiles are never modified
by the addon's IPv6 hardening/restore.

## Known limitation: br-* bridges (Docker / containers)

Docker (and similar container runtimes) creates bridge interfaces such as
br-xxxxxxxxxxxx and manages its own iptables rules. Two failure modes have
been observed in the field (case: @hcgraf):
- Interface scan noise - bridge interfaces can confuse interface
  enumeration during connect/teardown flows, causing unexpected behavior
  when the addon scans for active tunnels.
- Firewall rule interaction - Docker's rules and the killswitch chain
  interact, so traffic can be blocked or allowed unexpectedly.

This is a known limitation, not a bug in the addon itself. The addon does
not (yet) detect or account for third-party bridges and Docker chains.

Note that container traffic itself exits via the WireGuard IP when the
tunnel and killswitch are active - both operate at host/kernel level, so
every namespace using host routing follows the tunnel. That is intended
behavior.

### Workaround

If you run Docker (or a Thread radio) on the same machine, mark those
interfaces as unmanaged so NetworkManager stops interfering with them.
Create /etc/NetworkManager/conf.d/99-unmanaged-devices.conf:

    [device-docker-unmanaged]
    match-device=interface-name:docker*;interface-name:br-*
    managed=0

    [device-thread-unmanaged]
    match-device=interface-name:wpan0
    managed=0

Then reboot (or at minimum restart NetworkManager - a restart alone may
not be enough, since NetworkManager only reads conf.d at startup):

    sudo systemctl restart NetworkManager

You can verify the exclusions are active with nmcli device status
(unmanaged interfaces no longer appear with a connection profile).

Note: NetworkManager only reads conf.d at startup, so a reboot is the safest
way to guarantee the exclusion is active.

## Fix: static SSH tunnels interrupted by tunnel toggling

If you run long-lived SSH tunnels, they may be interrupted when the
WireGuard tunnel is toggled, because traffic gets re-routed through
the tunnel interface.

Solve this by pinning a static route for the SSH destination through
your primary (non-VPN) interface:

    nmcli connection modify <primary_connection> +ipv4.routes "<destination> <gateway>"

Replace <primary_connection> with your primary connection profile
(nmcli connection show to list them), <destination> with the SSH
target (or its subnet), and <gateway> with your local gateway.

Credit: @hcgraf - solutions proposed in the original v1.0.x discussion thread.

## Diagnosing a conflict

Run these checks in order when a connection behaves oddly alongside other
network setups:

### 1. Check the interfaces (sysfs scan)
    ls /sys/class/net or: ip link show

Look for:
- your physical interface (e.g. enp3s0, wlp2s0),
- the active WireGuard interface (named after your profile),
- unexpected br-* interfaces (Docker) or virbr* (libvirt).

If bridge interfaces are present alongside your WireGuard interface, you are
in the known-limitation scenario above.

### 2. Check the iptables chain
    sudo iptables -L LINUX_WG_KILLSWITCH -n -v

Notes:
- A healthy active session shows the chain with references and matching
  rules.
- An empty chain with (0 references) means the killswitch was not (re)armed -
  for example after a reboot or Kodi restart. The addon purges stale
  killswitch rules at startup (see the kodi.log marker
  "KillSwitch: Stale killswitch rules purged for clean startup") and rebuilds
  the chain on the next connect.
- Cross-check Docker's own chains (DOCKER, DOCKER-USER) for rules that
  overlap with your tunnel subnets.

### 3. Check the right log for the right component

For the Tunnel Checker, the VPN Route Watchdog, and the Kodi monitor
service in general:

    grep -iE "service.wireguard.manager" ~/.kodi/temp/kodi.log | tail -30

For the reconnect helper subprocess (when it spawns):

    tail ~/.kodi/userdata/addon_data/service.wireguard.manager.linux/standalone_wm.log

(Legacy v1.0.4 and earlier only: the standalone watchdog wrote to the
systemd journal - `journalctl -f | grep -i watchdog` - but this component
no longer exists as of v1.0.5.)

A disconnect summary marker is available for quick diagnosis:
`VPN Ops Profile: total_disconnect = <n>ms` appears in kodi.log after every
disconnect (v1.0.5). Values around or below ~1000ms on typical hardware are
healthy; multi-second values indicate external interference such as a very
large NetworkManager connection set or slow sysctl responsiveness.

### 4. Verify the exit IP
Confirm which way traffic actually exits:

    curl -s https://ipinfo.io/ip

If this does not return the VPN exit IP while the tunnel is up, routing or a
third-party firewall chain is diverting traffic.

## Status
- The br-* bridge / Docker interaction is documented as a known limitation
  for the 1.0.x release line. No automated detection or workaround is
  implemented yet.
- Tunnel health-check observability (info-level markers for interface
  discovery, ping results and breaker state) shipped in v1.0.3.
- Manual-session survival across Kodi restarts, crashes and automatic
  recovery shipped in v1.0.3.
- VPN Route Watchdog migrated from a standalone systemd user service into
  the Kodi monitor service as an integrated thread; the legacy unit is
  removed automatically on upgrade, and watchdog output now lives in
  kodi.log (v1.0.5).
- IPv6 hardening/restore restricted to physical NetworkManager connections;
  disconnects now complete in under 1 second and full location switches in
  roughly 3 seconds, down from ~7s and ~16s respectively (v1.0.5).