# Coexisting with other network setups

This addon manages its own WireGuard tunnels, killswitch chain, and session
state. It assumes it is the *only* VPN/network-integrity layer on the box.
Other network tooling (Docker, libvirt, other VPN clients, bridging daemons)
can interfere with the addon or vice versa. This page describes the known
limitations and how to diagnose a conflict.

## Why conflicts happen

The addon touches three shared areas of the system:
1. **Network interfaces** — WireGuard interfaces are scanned via sysfs
   (`/sys/class/net`) to discover active tunnels and leftover interfaces.
2. **iptables** — the killswitch lives in a dedicated chain
   (`LINUX_WG_KILLSWITCH`). The addon creates, verifies, and tears down this
   chain, and purges stale rules at startup.
3. **Routing** — a route is installed over the active WireGuard interface,
   and the tunnel checker performs end-to-end connectivity tests (routing
   ping) to detect dead links.

Any external component that also manipulates interfaces, firewall chains, or
the default route can collide with these steps.

## Known limitation: br-* bridges (Docker / containers)

Docker (and similar container runtimes) creates bridge interfaces such as
`br-xxxxxxxxxxxx` and manages its own iptables rules. Two failure modes have
been observed in the field (case: @hcgraf):
- **Interface scan noise** — bridge interfaces can confuse interface
  enumeration during connect/teardown flows, causing unexpected behavior
  when the addon scans for active tunnels.
- **Firewall rule interaction** — Docker's rules and the killswitch chain
  interact, so traffic can be blocked or allowed unexpectedly.

This is a **known limitation**, not a bug in the addon itself. The addon does
not (yet) detect or account for third-party bridges and Docker chains.

### Workaround

If you run Docker on the same machine, either:
- stop/disable the Docker daemon while the VPN session is active, or
- accept that the addon's killswitch behavior is not guaranteed in that setup.

## Diagnosing a conflict

Run these checks in order when a connection behaves oddly alongside other
network setups:
### 1. Check the interfaces (sysfs scan)
`ls /sys/class/net` or: `ip link show`

Look for:
- your physical interface (e.g. `enp3s0`, `wlp2s0`),
- the active WireGuard interface (named after your profile),
- unexpected `br-*` interfaces (Docker) or `virbr*` (libvirt).

If bridge interfaces are present alongside your WireGuard interface, you are
in the known-limitation scenario above.

### 2. Check the iptables chain
`sudo iptables -L LINUX_WG_KILLSWITCH -n -v`

Notes:
- A healthy active session shows the chain **with references** and matching
  rules.
- An empty chain with `(0 references)` means the killswitch was not (re)armed —
  for example after a reboot or Kodi restart. The addon purges stale
  killswitch rules at startup (see the kodi.log marker
  `KillSwitch: Stale killswitch rules purged for clean startup`) and rebuilds
  the chain on the next connect.
- Cross-check Docker's own chains (`DOCKER`, `DOCKER-USER`) for rules that
  overlap with your tunnel subnets.

### 3. Check the kodi.log markers

Filter the log for the addon:
`grep -i "wireguard|killswitch|tunnel" ~/.kodi/temp/kodi.log`

Relevant markers:
| Log line | Meaning |
|---|---|
| `KillSwitch: Stale killswitch rules purged for clean startup` | Startup cleanup ran; leftover chain removed |
| `No interface info available. Skipping check.` | Tunnel checker saw no interface info this cycle |

### 4. Verify the exit IP

Confirm which way traffic actually exits:
`curl -s https://ipinfo.io/ip`

If this does not return the VPN exit IP while the tunnel is up, routing or a
third-party firewall chain is diverting traffic.

## Status
- The `br-*` bridge / Docker interaction is documented as a **known
  limitation** for the `1.0.x` release line. No automated detection or
  workaround is implemented yet.
  