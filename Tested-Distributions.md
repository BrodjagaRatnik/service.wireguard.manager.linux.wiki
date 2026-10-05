The addon has been validated on the following Debian-family distributions.
All tests were performed on Raspberry Pi 5 hardware (aarch64) unless noted
otherwise.

### Verified platforms

| Distribution | Arch | Status | Notes |
|--------------|------|--------|-------|
| Raspberry Pi OS | arm64 | Tested, approved | Baseline reference platform |
| Ubuntu Desktop | arm64 | Tested, approved | One-time privilege setup via polkit |
| Debian | arm64 | Tested, approved | Same package names as Ubuntu |
| LMDE (Linux Mint Debian Edition) | x86_64 | Tested, approved | Runs on PC hardware, not on Raspberry Pi |

### Observed behaviour across tested distributions

Test results were functionally identical on all verified platforms:

- Connection establishment within approx. 600 ms per profile
- Killswitch engages and deactivates cleanly around every switch
- NetworkManager hardening enforced per tunnel interface
- Watchdog respects the active connector lock during in-flight connections
- Session restore teardown works with leftover tunnels on restart

### Required system packages (Debian family)

Minimal command for headless or stripped-down installations:

    sudo apt update && sudo apt install -y wireguard wireguard-tools curl network-manager iptables

On typical desktop installations NetworkManager and curl are already present,
so this usually suffices:

    sudo apt update && sudo apt install -y wireguard wireguard-tools iptables

Verify the required binaries are reachable before starting Kodi:

    which wg && which iptables

### Platform-specific notes

**Ubuntu Desktop:** on first connection the addon requests a one-time
authorization to manage the firewall. After completion, no further prompts
will appear. This is expected behaviour, not an error.

**LMDE:** there are no official ARM builds. Testing was performed on x86_64
PC hardware. Package names and behaviour match Debian.

