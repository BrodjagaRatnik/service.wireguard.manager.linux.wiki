ProtonVPN works beautifully with this addon via the Custom import feature — no built-in provider needed. Proton lets you export a native WireGuard `.conf` straight from your account, so the only real work is picking a valid filename.

---

## Step 1: Get your WireGuard config from Proton

1. Log in at [account.protonvpn.com](https://account.protonvpn.com) → **Downloads** → **WireGuard configuration**
2. Select a **platform: Linux**, your desired server (e.g. Netherlands), and create the key for this device
3. Download the `.conf` file

The exported file is already in the standard `wg-quick` format the desktop addon expects:

### 🇨🇭 Example: `custom_pr_nl.conf`
```ini
# FriendlyName = Custom PROTON <COUNTRY> <CITY> <(SERVER) NUMBER>
[Interface]
PrivateKey = <YOUR_PROTON_PRIVATE_KEY_HERE>
Address = <PROTON_CLIENT_IP>/32
DNS = <PROTON_PROVIDER_INTERNAL_DNS_IP>

[Peer]
PublicKey = <YOUR_PROTON_SERVER_PUBLIC_KEY_HERE>
AllowedIPs = 0.0.0.0/0
Endpoint = <PROTON_SERVER_IP>:51820
```

No changes to the file content are needed — unlike LibreELEC there is no ConnMan conversion and no `AllowedIPs` split trick required; NetworkManager handles the default route natively.

## Step 2: Pick a valid filename

Proton exports files with long names like `netherlands-free-01.conf` — **rename before importing**, because the basename must be **15 characters or less** (Linux interface name limit):

| Proton export | Rename to |
|---|---|
| `netherlands-free-01.conf` | `custom_pr_nl01.conf` |
| `switzerland-01.conf` | `custom_ch01.conf` |

The `custom_` prefix is added automatically if missing, so `pr_nl.conf` works too.

## Step 3: Import and connect

Follow the regular Custom import: addon menu → **Import Single File (.conf/.config)** (or **Import Whole Folder (Bulk Import)** for multiple countries) → browse to the file(s) → OK. Then select the profile from the launcher and connect — the end-to-end verification and retry chain treat Proton profiles exactly like any other custom import.

💡 **Tip:** one Proton account device slot = one keypair. If you import the same key on several machines, Proton will disconnect the older session — generate a separate WireGuard key/device per machine.