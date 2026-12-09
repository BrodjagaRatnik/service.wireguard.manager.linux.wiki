**"Failed to generate secure Curve25519 key pair: [Errno 2] No such file
or directory: 'wg'"**

The `wg` binary is not installed or not in PATH. Install the system
dependencies (see Requirements).

***

**"Tunnel Check: wg show discovery exception: [Errno 2] No such file or
directory: 'wg'"**

Same cause as above - the addon cannot reach `wg` and will retry at
regular intervals until the binary is available.

***

**"KillSwitch: Stale purge command failed (...): sudo: a terminal is
required to authenticate"**

Harmless on first start - it occurs before the one-time privilege setup
has been completed. Disappears after the first successful authorization.

***

**"KillSwitch: Requesting one-time authorization to enable the
killswitch..."**

Not an error. On first use the addon escalates a one-time privilege setup
for firewall management. After completion no further prompts will appear.

***

**"KillSwitch: One-time privilege setup was cancelled or failed:
Request dismissed" on Arch-based distributions**

The user is not a member of the `wheel` group; polkit rejects the password
regardless of correctness. Fix:

    sudo usermod -aG wheel <username>

After a full logout/login the one-time privilege setup completes normally.