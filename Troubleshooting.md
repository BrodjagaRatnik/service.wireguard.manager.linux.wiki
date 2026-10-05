**"Failed to generate secure Curve25519 key pair: [Errno 2] No such file or directory: 'wg'"**

The `wg` binary is not installed or not in PATH. Install the system dependencies:

    sudo apt update && sudo apt install -y wireguard wireguard-tools

**"Tunnel Check: wg show discovery exception: [Errno 2] No such file or directory: 'wg'"**

Same cause as above - the addon cannot reach `wg` and will retry at regular
intervals until the binary is available.

**"KillSwitch: Stale purge command failed (...): sudo: a terminal is required to authenticate"**

The addon attempted to clean up a leftover firewall rule outside an authorized
session. Harmless if it occurs on first start - the one-time privilege setup
completes on the first manual connection and the warning does not recur.

**"KillSwitch: Requesting one-time authorization to enable the killswitch..."**

Not an error. On first use the addon escalates a one-time privilege setup for
firewall management. After completion no further prompts will appear.