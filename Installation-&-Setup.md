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

On a typical desktop installation, NetworkManager and iptables are already
present, so this suffices:

    sudo apt update && sudo apt install -y wireguard wireguard-tools curl
