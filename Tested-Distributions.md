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
| EndeavourOS ARM | aarch64 | Tested, approved | First pacman-ecosystem platform. Requires `wheel` group membership for polkit. See privilege note below. |
| openSUSE Tumbleweed | aarch64 | Not feasible | Kodi is not available in the official aarch64 repositories and Packman does not provide aarch64 builds. RPM coverage completed on x86_64 instead. |
| Fedora 44 (KDE) | aarch64 | Tested, approved | Full SELinux enforcing compatibility verified: killswitch chain passes policy without adjustments. One-time privilege setup completes on first prompt. |
| DietPi | arm64 | Tested, approved (headless) | Validates the minimal-install section: all four binaries installable on a stripped-down system per documented commands. GUI-less operation means the one-time killswitch privilege setup cannot be completed from console without a desktop environment. |
> [!NOTE]
**EndeavourOS ARM privilege note:** the image places per-user rules in
`/etc/sudoers` *after* the `@includedir` directive. Due to sudo's
last-match-wins semantics these rules override the addon's NOPASSWD
drop-in, causing killswitch engagement failures logged as
"sudo: a terminal is required". Fix: move the user rule to
`/etc/sudoers.d/00-<user>-base` so it loads before the killswitch drop-in:

    pkexec sed -i '/^<user>\s*ALL=(ALL:ALL) ALL$/d' /etc/sudoers
    pkexec sh -c 'printf "<user> ALL=(ALL:ALL) ALL\n" > /etc/sudoers.d/00-<user>-base && chmod 440 /etc/sudoers.d/00-<user>-base'
    pkexec visudo -c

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

