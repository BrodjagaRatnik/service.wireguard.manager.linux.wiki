# NetworkManager Operational Notes

> **Component:** service.wireguard.manager.linux · **Applies to:** Linux Desktop builds
> **Version:** v1.0.6
---

## Required: Disable Autoconnect After Import
### Behavior

`nmcli connection import type wireguard file <profile>.conf` applies `connection.autoconnect=yes` by default.

### Required Implementation (v1.0.6)

After every profile import, explicitly apply `connection.autoconnect no` for all imported profiles.
---

## Known Limitation: Polkit Authorization on Desktop
### Description

Some Linux distributions require `auth_admin_keep` for NetworkManager operations.

### Platform Impact
| Platform | Authorization Required |
|---|---|
| LibreELEC/embedded | No (Kodi runs as root) |
| Ubuntu/Debian/Mint (standard) | No (`netdev` group grants access) |
| Custom/enterprise policies | Yes |
---

## ⚠️ What NOT To Do Outside Kodi
| Action | Consequence |
|---|---|
| **Bulk sudo `nmcli connection import`** | Creates 60+ profiles with `autoconnect=yes` → simultaneous activation → desktop freeze |
| **Manual `nmcli connection delete mld_*`** | Removes profiles the addon manages; addon continues to reference non-existent connections |
| **Manual `nmcli connection modify` without autoconnect=no** | Leaves profiles enabled for auto-connect; boot-time interface storms possible |
| **Running `nmcli connection down` while addon is active** | Causes state desync; addon logs "torn down" but NM may refuse silently |
| **Using emergency cleanup scripts during normal operation** | Wipes entire managed profile set; addon requires full regeneration (~1 minute) |

### Golden Rule
> Kodi/addon owns the WireGuard profile lifecycle. External `nmcli` mutations — however well-intentioned — create state the addon does not expect. If you intervene externally, log what you did and when. Otherwise add-on behavior gets investigated as a bug that does not exist.