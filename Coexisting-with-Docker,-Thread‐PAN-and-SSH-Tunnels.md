# Coexisting with Docker, Thread-PAN and SSH Tunnels

Credit: @hcgraf — solutions proposed in
[discussion #3](https://github.com/BrodjagaRatnik/service.wireguard.manager/discussions/3).

The addon is designed to leave unrelated network infrastructure alone.
However, NetworkManager itself may interfere with **Docker bridges** and
**Thread radios** on desktop distributions. This page documents known
conflicts and their fixes.

## Background: NetworkManager vs. Docker / Thread

By default, NetworkManager attempts to manage every interface it sees,
including:

- Docker bridge interfaces (`docker0`, `br-*`)
- Thread radio interfaces (`wpan0`)

This causes two problems:

1. **Race conditions on tunnel toggling** — NetworkManager may take over
   or reconfigure Docker/Thread interfaces when the WireGuard tunnel
   goes up or down.
2. **Interrupted Docker networking** — Docker is sensitive to external
   changes to iptables chains (FORWARD, POSTROUTING) and DNS state
   (`/etc/resolv.conf`). When the addon or NetworkManager reloads
   firewall tables, Docker may temporarily lose outside connectivity
   until the daemon restores its own rules (this can take minutes).

## Fix: mark Docker & Thread interfaces as unmanaged

Prevent NetworkManager from managing Docker and Thread interfaces by
creating `/etc/NetworkManager/conf.d/99-unmanaged-devices.conf`:

```ini
[device-docker-unmanaged]
match-device=interface-name:docker*;interface-name:br-*
managed=0

[device-thread-unmanaged]
match-device=interface-name:wpan0
managed=0
```

Then reboot, or at minimum restart NetworkManager (a restart alone may
not be enough in all cases):

```bash
sudo systemctl restart NetworkManager
```

> **Note:** NetworkManager only reads `conf.d` at startup, so a reboot
> is the safest way to guarantee the exclusion is active.

## Fix: static SSH tunnels interrupted by tunnel toggling

If you run long-lived SSH tunnels, they may be interrupted when the
WireGuard tunnel is toggled, because traffic gets re-routed through
the tunnel interface.

Solve this by pinning a static route for the SSH destination through
your primary (non-VPN) interface:

```bash
nmcli connection modify <primary_connection> +ipv4.routes "<destination> <gateway>"
```

Replace `<primary_connection>` with your primary connection profile
(`nmcli connection show` to list them), `<destination>` with the SSH
target (or its subnet), and `<gateway>` with your local gateway.