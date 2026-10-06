# Tested Distributions

The addon has been validated on the platforms below. Tests were performed on
Raspberry Pi 5 hardware (aarch64) unless noted otherwise.

## Requirements

The addon is pure Python and architecture-independent, but it depends on
four system binaries provided by the host distribution. All of them must
be installed and reachable in PATH before Kodi starts.

| Binary | Purpose |
|--------|---------|
| `wg` | Curve25519 key generation and tunnel discovery |
| `nmcli` | WireGuard connection management via NetworkManager |
| `iptables` | Killswitch firewall rules |
| `curl` | Provider metadata and profile synchronization |

The WireGuard kernel module is built into the mainline kernel since 5.6;
no separate module package is required on any tested distribution.

### Installation commands per package family

Debian family - headless or stripped-down systems:

    sudo apt update && sudo apt install -y wireguard wireguard-tools curl network-manager iptables

Debian family - typical desktop installations:

    sudo apt update && sudo apt install -y wireguard wireguard-tools iptables

Arch family (EndeavourOS ARM):

    sudo pacman -S --needed wireguard-tools curl networkmanager iptables

RPM family (Fedora):

    sudo dnf install -y NetworkManager wireguard-tools iptables curl

Verification:

    which wg && which nmcli && which iptables && which curl

## Verified platforms

| Distribution | Arch | Status | Notes |
|--------------|------|--------|-------|
| Raspberry Pi OS | arm64 | Tested, approved | Baseline reference platform |
| Ubuntu Desktop | arm64 | Tested, approved | One-time privilege setup via polkit |
| Debian | arm64 | Tested, approved | Same package names as Ubuntu |
| LMDE | x86_64 | Tested, approved | No official ARM builds; tested on PC hardware |
| DietPi | arm64 | Tested, approved (headless) | Validates the minimal-install section. GUI-less operation means the one-time killswitch privilege setup cannot be completed from console without a desktop environment |
| EndeavourOS ARM | aarch64 | Tested, approved | First pacman-ecosystem platform. Requires `wheel` group membership and a sudoers ordering fix - see privilege note below |
| Fedora 44 (KDE) | aarch64 | Tested, approved | Full SELinux enforcing compatibility verified: killswitch chain passes policy without adjustments |
| openSUSE Tumbleweed | aarch64 | Not feasible | Kodi is not available in the official aarch64 repositories and Packman does not provide aarch64 builds. RPM coverage provided on Fedora instead |

## Observed behaviour across tested distributions

Test results were functionally identical on all approved platforms:

- Connection establishment within approx. 600 ms per profile
- Killswitch engages and deactivates cleanly around every switch
- NetworkManager hardening enforced per tunnel interface
- Watchdog respects the active connector lock during in-flight connections
- Session restore teardown works with leftover tunnels on restart
- Hardware timings detect Raspberry Pi 5 correctly regardless of OS layer
- Monitor service initializes with `None` before NetworkManager reports
  state - benign timing quirk, platform-independent, no functional impact

## Privilege requirements

Engaging the firewall killswitch requires root-level iptables access. On
first connection the addon requests a one-time authorization and installs
a NOPASSWD sudoers drop-in
(`/etc/sudoers.d/service-wireguard-manager-killswitch`) for the iptables
binary. After completion, no further prompts will appear.

The one-time prompt must be completed inside a graphical desktop session;
it cannot be completed over SSH or on a headless console.

## Platform-specific notes

**EndeavourOS ARM:** the image places per-user rules in `/etc/sudoers`
*after* the `@includedir` directive. Due to sudo's last-match-wins
semantics these rules override the addon's NOPASSWD drop-in, causing
killswitch engagement failures logged as "sudo: a terminal is required".
Fix: move the user rule to a drop-in that loads before the killswitch
file:

    pkexec sed -i '/^<user>\s*ALL=(ALL:ALL) ALL$/d' /etc/sudoers
    pkexec sh -c 'printf "<user> ALL=(ALL:ALL) ALL\n" > /etc/sudoers.d/00-<user>-base && chmod 440 /etc/sudoers.d/00-<user>-base'
    pkexec visudo -c

Also requires `wheel` group membership for the polkit prompt to accept
the password: `sudo usermod -aG wheel <user>` followed by a full
logout/login.

**Fedora:** Kodi is not available in the official repositories; add
RPM Fusion first. SELinux can stay in enforcing mode - no adjustments
were required.