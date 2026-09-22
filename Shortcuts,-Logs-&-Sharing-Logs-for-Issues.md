### Keyboard Shortcuts
* **F11**: Opens the VPN Manager menu.

### 🖥 Monitoring Logs
On the Linux Desktop version the addon writes to two different log locations.
Filter the main Kodi log for addon-specific entries in real time:

```bash
tail -f ~/.kodi/temp/kodi.log | grep --line-buffered "service.wireguard.manager"
```

Background subsystems that run outside the Kodi Python environment (such as the
reconnect helper spawned during stream-aware recovery) cannot log through Kodi
and write to their own file instead:

```bash
tail -f ~/.kodi/temp/standalone_wm.log
```

Handy filters while stress-testing tunnel recovery:

```bash
grep "Tunnel Check:\|Dispatching\|Link health" ~/.kodi/temp/kodi.log | tail -n 20
grep "Profile resolved via\|Task complete\|Another helper instance" ~/.kodi/temp/standalone_wm.log | tail -n 10
```

### 🌐 NetworkManager State
Useful for verifying that profiles are gone after removing a country,
or checking which tunnel is currently active:

```bash
nmcli connection show | grep -E "nord_|pia_|mld_"
```

### 📁 Config Directory
All generated WireGuard profiles live here:

```bash
ls ~/.config/wireguard/
```

### 📤 Sharing Logs for Issues
If you want to report a problem on GitHub, share a filtered log excerpt via termbin.
This gives you a short public URL without having to copy large log files:

```bash
cat ~/.kodi/temp/kodi.log | grep -iE "service.wireguard.manager" | nc termbin.com 9999
```

The command prints a URL (like `https://termbin.com/xxxx`) that you can paste
into your issue. Repeat with the background log if your problem involves
tunnel recovery or disconnects:

```bash
cat ~/.kodi/temp/standalone_wm.log | grep -iE "reconnect helper" | nc termbin.com 9999
```

⚠️ Logs may contain server names and public IP addresses — strip anything you
consider private before sharing.