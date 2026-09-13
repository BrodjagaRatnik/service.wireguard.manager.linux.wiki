# How-To: Importing Custom WireGuard Configurations (Linux Desktop)

Want to use a VPN provider that is not built into the addon by default? The Custom mode lets you import any existing WireGuard `.conf` file directly — from another VPN provider, a commercial config you downloaded, or one you generated yourself.

---

## Step 1: Prepare your `.conf` file(s)
The desktop version uses **standard WireGuard configuration files** (the same `wg-quick` format tools like `wg` and most VPN providers export):
```ini
[Interface]
PrivateKey = YOUR_PRIVATE_KEY_HERE_======================
Address = 10.5.0.2/32
DNS = 103.86.96.100, 103.86.99.100
MTU = 1420

[Peer]
PublicKey = VSa6XYcD279ahd3IuEiUH6VpXn0+h+kWrD4OcN1ExUs=
Endpoint = 146.70.55.43:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

### ⚠️ Filename requirements (important!)
NetworkManager validates the filename against the **Linux interface name limit (IFNAMSIZ)**, so the basename — excluding the extension — must obey these rules:
| Requirement | Detail |
|---|---|
| **Max 15 characters** | Longer names are rejected by `nmcli` at import ("must be a valid interface name") |
| Extension | `.conf` or `.config` |
| Lowercase recommended | Uppercase is converted to lowercase |
| No spaces | Spaces are replaced with underscores |
| `custom_` prefix | Added automatically if missing — you can omit it |

**Good:** `belgium01.conf`, `custom_uk01.conf`, `myvpnnl.config`
**Bad:** `custom_united_kingdom01.conf` (23 chars — too long), `My Profile.conf` (space)

A quick way to shorten existing configs in a folder:
```bash
for f in nord_*.conf; do mv -- "$f" "custom_${f#nord_}"; done
```

### FriendlyName (optional)
The addon generates a display name from the filename (`custom_be01.conf` → "Custom Be01"). If you want a custom label instead, add a header line to the file:
```ini
# FriendlyName = My Own Belgian Tunnel
```

If the file already contains a `# FriendlyName` line, it is preserved — the addon will not add a duplicate.

### Permissions
The file must be **readable by the user running Kodi**. If you prepared or renamed files as root, fix ownership first:
```bash
sudo chown -R $USER:$USER ~/Downloads/wg/
```
---

## Step 2: Import through the addon
1. Open the addon menu and choose **Import Single File** or **Import Whole Folder (Bulk Import)**
2. Browse to your `.conf` file or the folder containing multiple files
3. A progress dialog shows the percentage and current file during bulk import — press **Cancel** at any time to stop; already imported profiles stay registered
4. Press **OK** in the addon settings to save the selection

During import the addon will, for each profile:
- Copy the file to the addon's config directory (`~/.config/wireguard/`)
- Register it with NetworkManager (`nmcli connection import`)
- Configure it for manual control (`autoconnect = no`, DNS priority, default-route handling — identical to the built-in Mullvad behavior)
---

## Step 3: Connect
Open the addon launcher, select your imported custom profile, and connect. The addon verifies the tunnel end-to-end after connecting; if a profile is dead (endpoint down, bad key), the automatic retry chain moves to the next candidate in your imported list.
---

## Troubleshooting
**"The name of the WireGuard config must be a valid interface name"**
Your filename basename exceeds 15 characters — shorten it (see the table above).

**Only some files imported from a folder**
Check that the Kodi user can read all files (`ls -l`) and that all extensions are `.conf`/`.config`.

**DNS leak test says "firewall killswitch is active"**
By design: while the killswitch is engaged, outbound DNS is blocked and a leak test cannot produce valid results. Disconnect the VPN (or disable the killswitch in the addon settings) and run the test again.

**Traffic does not go through the tunnel**
Fixed as of v1.0.2 — imported custom profiles now claim the default route like Mullvad profiles do. If you imported profiles with an older version, re-import them, or fix existing ones manually:
```bash
for p in $(nmcli -g NAME,TYPE connection show | grep wireguard | cut -d: -f1 | grep ^custom_); do
  sudo nmcli connection modify "$p" wireguard.ip4-auto-default-route true wireguard.peer-routes true
done