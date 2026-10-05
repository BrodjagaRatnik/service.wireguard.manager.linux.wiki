### Step 1: Install the Repository
1. Download the **Doemela Repo ZIP** file to your device (or use a USB stick).
2. Open Kodi and navigate to **Add-ons**.
3. Click the **Box Icon** (Add-on Browser) in the top-left corner.
4. Select **Install from zip file**.
   * *If prompted, click 'Settings' and enable 'Unknown Sources', then go back.*
5. Locate and select the `repository.doemela-x.x.x.zip` file.
6. Wait for the **"Add-on installed"** notification.

### Step 2: Install WireGuard VPN Manager for Linux
1. While still in the Add-on Browser, select **Install from repository**.
2. Choose the **Doemela Repo**.
3. Navigate to **Program add-ons** > **WireGuard VPN Manager (Linux Desktop)**.
4. Select **Install**.
5. Once the installation is complete, the **Setup Wizard** will launch automatically to guide you through the initial configuration and token import.

> **Tip:** Installing via the Repository is the recommended method. It ensures you receive **automatic updates** for bug fixes as soon as they are released.

### 3. Critical: Uninstallation
⚠️ **IMPORTANT**: Because the background watchdog runs at the OS level (Systemd), Kodi cannot remove it automatically.
* **You must use the "Factory Reset" button** in the addon settings **before** uninstalling to fully remove system files and keymaps. See ⚙️ [[Settings-Explained]] 💻 [[Manual Commands, Cleanup]]

### 4. Minimal install on a headless or stripped-down system:

    sudo apt update && sudo apt install -y wireguard wireguard-tools curl network-manager iptables

On a typical desktop installation, NetworkManager and curl are already present, so this usually suffices:

    sudo apt update && sudo apt install -y wireguard wireguard-tools iptables

Verify the required binaries are reachable before starting Kodi:

    which wg && which iptables

If `wg` is not found, the addon will log
"Failed to generate secure Curve25519 key pair: [Errno 2] No such file or directory: 'wg'" at regular intervals and no tunnel can be established.

### 5. Selective routing (per-user VPN enforcement)

The add-on can optionally enforce the VPN tunnel for a single user (e.g. `kodi`), leaving all other traffic — including Docker containers and system services — on the default route. This is implemented as a NetworkManager dispatcher that restores your `ipv4.routing-rules` and `ipv4.dns-priority` after every connection, so manual settings survive profile regeneration by the add-on.

**Installation:** offered automatically on first run via a one-time `pkexec` elevation prompt. **Declining this prompt is permanent** — the add-on will not ask again, and selective routing stays disabled. The VPN itself works normally without it.

**To (re)enable it after declining:** run the add-on's cleanup/reset, which resets the first-run flag; the prompt returns on the next Kodi restart. The templates remain available in `resources/data/` at all times.

**Removing it:** the add-on's cleanup also removes `/etc/NetworkManager/dispatcher.d/50-wg-uid-restore` and `/etc/wireguard-manager/dispatcher.json` (this step asks for elevation once more).

```bash
nmcli connection modify <profile> +ipv4.routing-rules "priority 20000 not uidrange 1001-1001 table 254"
nmcli connection modify <profile> ipv4.dns-priority 100
```

*Note:* Replace `1001` with your Kodi user's UID (`id -u kodi`). The dispatcher re-applies these automatically after each connection, including after profile regeneration — the values live in `/etc/wireguard-manager/dispatcher.json` and are user-editable.

**Docker coexistence:** this feature routes non-Kodi traffic outside the tunnel, but the add-on's killswitch (when enabled) may still block non-tunneled outbound traffic at the firewall level. See [Coexisting with other network setups](https://github.com/BrodjagaRatnik/service.wireguard.manager.linux/wiki/Coexisting-with-other-network-setups) for known limitations and workarounds.
