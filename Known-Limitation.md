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

### 🔒 Remote Sessions: SSH and the Polkit Seat-Trap
| Action via SSH | Consequence |
|---|---|
| **`sudo nmcli` against the active desktop session** | NM authorization is seat-bound; SSH sessions carry no login seat → degraded permissions or silently divergent authorization context |
| **`setsid` / `kill` + relaunch of Kodi outside the desktop session** | Breaks the GUI/window-property coupling; state files and window properties desync |

> NetworkManager and Polkit bind authorization to an active *login seat*. An SSH session does not hold one. Operations that succeed locally fall back to degraded permission paths over SSH — producing race conditions and authorization-context divergence that manifests as datapad breakage with no matching log entry. Treat the SSH route as an invalid test environment, period.
---

## 📉 Lesson Learned v1.0.6: 0 B Received Datapad Regression

### Symptom

Tunnel reported *connected* and IPC came back green, but `wg show` showed **0 B received** — the datapath was silent while every higher layer looked healthy.

### Cause

Autoconnect/hardening modify-options were added to `nm_manager.py` on top of a proven datapath — without A/B validation.

### Lessons
| # | Rule |
|---|---|
| 1 | Never apply modify-options to a proven path without a reversible A/B test |
| 2 | The only valid datapath proof: `wg show` transfer counters growing, ping through the tunnel, DNS-leak green |
| 3 | "Green IPC/connect confirmation" ≠ healthy datapath |

### Remediation

`nm_manager.py` reverted to minimal (modifies stripped). Symptom gone, A/B documented.
---

## 🛠️ Development Harness: Respawn-Helper as the Only Remote Restart

### Rule

`wg_test_cycle.sh` performs in-session Kodi restarts **exclusively** through the autostart respawn-helper. Restarting Kodi over SSH (`setsid`, `kill` + relaunch) is forbidden — it breaks Polkit/NM authorization (see the seat-trap above).

### Workflow
| Step | Detail |
|---|---|
| Deploy | rsync from dev source (`root@192.168.178.45`) → compile check → respawn-helper restart → log tails in the same terminal |
| Log | Follows automatically after restart — no separate tail session needed |
| Runtime artifacts | PIA certificate and other generated files are rejected by the Omega addon-checker in source; Setup Helper deploys them at first run |
| Provider switch outside factory reset | Certificate may be absent; accepted risk — factory reset + reinstall is the remediation |

### History Note

The `first_run` gate failed for an extended period because `ensure_setup()` returned `None` instead of `True` — so setup re-ran (and re-notified) on every Kodi start, incidentally masking the certificate-wipe behavior in dev cycles. Fixed post-v1.0.6; the gate now closes correctly and setup runs once, plus on legitimate factory resets.