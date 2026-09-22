# 📖 WireGuard Manager (Linux Desktop): Settings Guide

This guide explains what each setting in the interface does and how it affects your VPN connection.

---

## 🛠 1. General Settings

This section handles the basic setup, disclaimers, and your chosen VPN provider.

*   **Short Warning:** Opens a window showing the setup disclaimers, usage terms, and project rules.
*   **Disconnect VPN on Start Kodi:** 
    *   **ON:** Forces a total disconnect of ALL active VPN sessions (Manual or Mapped) whenever Kodi starts, for a fresh, direct internet connection on every boot.
    *   **OFF:** Leaves active connections running untouched.
*   **Auto-connect last used VPN:** Automatically reconnects the last used VPN profile when Kodi starts. This overrides Disconnect on start. If the profile fails repeatedly, the cycle-fail breaker stops further retries until a manual reconnect or profile switch.
*   **Choice VPN Provider:** Choose your VPN engine here: **None**, **NordVPN**, **Private Internet Access (PIA)**, **MullvadVPN**, or **Custom (Import .config file)**.

### 🔑 Provider Details
Depending on your provider, different options will appear:

*   **NordVPN Mode:**
    *   **Import Token from File:** Lets you select a `.txt` file from your device containing your Nord Token.
    *   **Nord Token:** A text field where you can view or paste your active NordVPN token.
*   **Private Internet Access (PIA) Mode:**
    *   **Import Credentials:** Lets you choose a `.txt` file containing your login details (Username on line 1, Password on line 2).
    *   **PIA Username / PIA Password:** Fields to view or enter your PIA account details. Your password stays safely hidden behind asterisks.
*   **MullvadVPN Mode:**
    *   **Import Mullvad account from File:** Lets you select a `.txt` file containing your Mullvad account number.
    *   **Mullvad Account Number:** A hidden text field where you can view or paste your account number.
    *   Device management runs through the Mullvad API (new device, list devices, web tokens).
*   **Custom Mode:**
    *   **Import Custom Config:** Opens a local file browser to let you import your own standalone `.config` connection profiles directly.

---

## ⏳ 2. Provider Specific Settings

These settings control how your connection maps stay updated and how long connections last.

*   **Update Interval (Hours):** Sets how often (between 1 and 168 hours) the app should download fresh, updated server lists from your provider.
*   **Check Tunnel:** When turned on, the app runs a tunnel check on a ~30-second loop,
    verifying end-to-end connectivity with a routing ping and forcing a reconnect on
    dead links. During active playback, a dropped tunnel is repaired silently in the
    background by a reconnect helper (~1 second), so your stream is not interrupted
    by dialogs. Automated (mapped) sessions are additionally guarded by the watchdog,
    which restores the exact intended server after a connection loss.
*   **Only fetch active servers** *(Mullvad)*: Downloads operational servers only, preventing connection attempts to relays currently offline for maintenance.
*   **Only use Mullvad-owned infrastructure** *(Mullvad)*: Excludes rented infrastructure, forcing the add-on to only build tunnels with servers owned directly by Mullvad.
*   **Enable VPN Killswitch** 🔒 Advanced Security: Zero-Leak Killswitch — a robust, **post-connect firewall Killswitch**. If your WireGuard tunnel unexpectedly drops, fails to handshake, or gets disconnected by the provider, all public outbound traffic is instantly blocked at the firewall level to prevent unencrypted data leaks.
    * **Zero-Leak Design**: Uses `iptables` hooks injected directly at position 1 of the Linux `OUTPUT` kernel chain. This guarantees packets are evaluated before leaving your x86 or ARM device.
    * **Smart LAN Bypass**: Automatically reads your active NetworkManager (`nmcli`) state at connection runtime to whitelist your exact home network segment (e.g., `192.168.1.0/24`). Your local storage (Samba, NFS), SSH sessions, and Kodi remote apps **will never drop connectivity**.
    * **Zero Configuration**: Fully dynamic. You do not need to hardcode IP subnets or server endpoints. The addon extracts the exact target endpoint from the active connection profile on the fly.
    * **IPv6 Protected**: Fully compatible with existing IPv6 leak mitigation strategies.

    When you manually select *Disconnect* inside the addon menu, the manager executes an atomic flush and completely deletes the custom sub-chain, instantly restoring your standard desktop network parameters safely.
*   **Home Timeout Delay (Seconds):** Automatically disconnects your active automated VPN mapping link when your system stays idle on the Kodi home screen for a set amount of time (between 3 and 30 seconds). This prevents using up unnecessary internet bandwidth in the background.

> **Desktop Emergency Recovery:** During initialization, the addon automatically places a native `VPN Network Recovery` shortcut on your primary Linux desktop. If a hard thread freeze or routing deadlock ever occurs, double-clicking this shortcut flushes all residual routing caches, purges hanging NetworkManager zombie profiles, flushes the firewall tables, and returns `/etc/resolv.conf` safely to your default local gateway state.

---

## ⚙️ 3. VPN Service

This section handles selecting locations and managing server files.

### 🌐 Location Pickers
*   **Choose Countries:** Opens a multi-select menu to let you select which country servers you want to use. Your current selection is pre-checked, and a confirmation dialog summarizes all added and removed countries before anything is saved.
*   **Selected Countries (NordVPN):** Shows your chosen NordVPN country codes. You can use the helper buttons below it (**View Europe Codes**, **View Americas Codes**, and **View MEA Codes**) to open tables with the correct location numbers.
*   **Selected Countries (PIA):** Shows your chosen lowercase PIA location names (like `uk` or `uk_manchester`).
*   **Filter (Mullvad):** Holds your selected Mullvad country codes (like `be,de,gb`), maintained through **Choose Countries**. Relays marked *(not owned)* are rented infrastructure; enable the ownership setting in section 2 to exclude them.

### 🗑️ Removing a Country
Removing a country is a real teardown, not just a menu change:
*   Its NetworkManager profiles and WireGuard `.config` files are permanently deleted from your device storage.
*   Any VPN Mapping slots pointing to that country are cleared automatically.
*   If the removed country's tunnel was actively connected, it is disconnected cleanly (killswitch and routes restored).
*   Removed countries will not reappear after updates or restarts.

⚠️ **Settings are cached until saved:** after confirming your selection, press **'OK'** in the main settings menu to persist your changes to disk. Until then, a crash or forced shutdown of Kodi would restore the previous country selection on the next start. A toast reminder appears after every selection change.

### 🛠 System Operations
*   **Update/Regenerate Configs:** Builds and writes fresh profile configuration blocks onto your device storage based on your settings.
*   **Clear All Configs:** Deletes all generated provider server files from your device storage instantly.

---

## 🗺️ 4. VPN Mapping (The Priority System)

This automated tool pairs specific VPN locations directly to individual Kodi video add-ons.

### How to use Mapping:
1. Click on **▐ Assign VPN Profiles ▐**.
2. A wizard will guide you to pair your chosen add-on app to a specific server location.
3. The app fills **Slots 1 through 8** for you automatically. You cannot type into these slots manually to prevent errors.

### Connection Behavior:
*   **Manual Override:** If you connect to a VPN manually from the main menu, it stays on forever. Going back to the Home screen will **NOT** disconnect you.
*   **Automated Triggers:** If a VPN connects because you started a mapped add-on app, it is temporary. It will automatically and silently close **5 seconds** after you return to the Home screen.
*   **Slot Cleanup:** If you remove a country via **Choose Countries**, any mapping slots that pointed to a server in that country are cleared automatically. Simply re-run the wizard to assign a new location to a freed slot.

⚠️ **Important Tip for UK Streaming:** 
> When configuring automated app maps for the United Kingdom slot, wait a second until the VPN is fully connected before starting your stream. This prevents apps like the BBC from blocking your handshake.

---

## 🧹 5. Maintenance

Advanced tools to help you troubleshoot, fix issues, and restart services.

*   **Check Service Status:** Checks the system to see if the background VPN monitoring loop and timers are active.
*   **Restart Service:** Restarts the background listener engine if your automatic connection switching ever freezes up.
*   **DNS Leak Test:** Executes a network diagnostic test to verify that your requests are safely encrypted inside the WireGuard tunnel and are not leaking to your internet provider.
*   **Reset Network Subsystem:** Only use if there are network troubles — this disconnects all VPN connections! Disconnects VPN services, clears service cache, flushes IP routing, and disengages the firewall killswitch.
*   **Factory Reset:** Complete reset. Erases all tokens, database settings, and logs. This uninstalls vpn-watchdog.service, the WireGuard manager key file and all WireGuard config files.
    *   *Note:* You must uninstall the add-on immediately after clicking this. This forces Kodi to empty its memory cache, otherwise your old settings will return when you reboot! Read the warning on your screen carefully.

---

## ⚖️ 6. Legal

*   **Terms Of Service:** Shows the legal usage rules and terms. This is an open-source project and is not officially connected to NordVPN, PIA, or Mullvad.
*   **Legal Notice:** Displays the full liability disclaimer regarding tunnel security and data safety.