The addon is pure Python and architecture-independent, but it depends on
four system binaries provided by the host distribution. All of them must
be installed and reachable in PATH before Kodi starts.

### Core dependencies

| Binary | Purpose | Provided by (Debian family) | Provided by (Arch family) |
|--------|---------|------------------------------|---------------------------|
| `wg` | Curve25519 key generation and tunnel discovery | `wireguard-tools` | `wireguard-tools` |
| `nmcli` | WireGuard connection management via NetworkManager | `network-manager` | `networkmanager` |
| `iptables` | Killswitch firewall rules | `iptables` | `iptables` |
| `curl` | Provider metadata and profile synchronization | `curl` | `curl` |

The WireGuard kernel module is built into the mainline kernel since 5.6;
no separate module package is required on any tested distribution.

### Installation commands per package family

Debian family (Raspberry Pi OS, Ubuntu, Debian, LMDE) - headless or
stripped-down systems:

    sudo apt update && sudo apt install -y wireguard wireguard-tools curl network-manager iptables

Debian family - typical desktop installations (NetworkManager and curl
already present):

    sudo apt update && sudo apt install -y wireguard wireguard-tools iptables

Arch family (EndeavourOS ARM):

    sudo pacman -S --needed wireguard-tools curl networkmanager iptables

### Verification

Run before starting Kodi:

    which wg && which nmcli && which iptables && which curl

If `wg` is missing, the addon logs
"Failed to generate secure Curve25519 key pair: [Errno 2] No such file or directory: 'wg'"
at regular intervals and no tunnel can be established.

### Privilege requirements

Engaging the firewall killswitch requires root-level iptables access. On
first connection the addon requests a one-time authorization and installs
a NOPASSWD sudoers drop-in (`/etc/sudoers.d/service-wireguard-manager-killswitch`)
for the iptables binary. After completion, no further prompts will appear.

Notes:

- On Debian-family distributions this flow works out of the box.
- On Arch-family distributions the user must be a member of the `wheel`
  group for the polkit prompt to accept the password.
- On EndeavourOS ARM an additional sudoers ordering issue applies - see
  the privilege note in the platform table above.

The addon must run inside a graphical desktop session; the one-time
privilege prompt cannot be completed over SSH or headless.