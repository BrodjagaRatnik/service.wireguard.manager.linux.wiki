On Debian/Ubuntu-based Linux distributions with a graphical desktop environment,
Kodi add-ons are sometimes distributed as system packages rather than via the
Kodi repository.

**InputStream Adaptive (video decoding plugin):**

    sudo apt install -y kodi-inputstream-adaptive

Do not try to install this via the Kodi add-on repository on Debian/Ubuntu
desktop - the `apt` package is the supported method.

**Widevine DRM (for Netflix, Disney+, etc.):**

    sudo apt install -y libwidevinecdm0 chromium-browser

The `inputstreamhelper` add-on (bundled with InputStream Adaptive) will attempt
to download Widevine automatically on first use on x86 platforms. On ARM/Raspberry
Pi systems, manual extraction from a ChromeOS image may be required.

**Additional codec packages (optional):**

    sudo apt install -y gstreamer1.0-libav libavcodec-extra

These provide additional container/format support but are not required for
basic playback or WireGuard functionality.

**Verify Kodi installation:**

    which kodi && kodi --version