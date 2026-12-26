# CS2 Tools

Lightweight portable Windows toolkit for Counter-Strike 2 (Windows 10 / 11, 64-bit).

Download the latest release: **[Releases (Latest)](https://github.com/TruongCgArtist/cs2tools-releases/releases/latest)**

*(Only the latest version is kept here. No binaries are stored in git.)*

## What is inside (4 tabs)
1. **Calibration** — custom screen picture / sensitivity helper.
2. **Counter-Strafe** — audio tick timing helper (OFF at startup; Page Down toggles it). **Do not run Counter-Strafe on FACEIT.**
3. **Optimization** — background-app cleanup, Windows Update toggle, and **Alt+Tab breaks Jump key (detector + zero-admin reversible fix)**.
4. **Ping Booster** — completely independent of Screen ON / OFF:
   - **Test Direct vs. WARP** (zero install, zero admin): compares your direct ISP route vs. built-in Cloudflare WARP to Valve's CS2 SDR relays (Singapore, Hong Kong, Sydney, Tokyo).
   - **Built-in zero-install Cloudflare WARP** (CS2-only split tunnel via wintun.dll — Discord/Chrome/Steam stay on your normal network).
   - **Spike protection**: pause Windows background downloads (BITS / DoSvc) and optional CS2 QoS (DSCP 46 for Wi-Fi / QoS routers).

## Quick start
1. Download CS2-Tools-win64.zip from **[Latest Release](https://github.com/TruongCgArtist/cs2tools-releases/releases/latest)** and extract all files into one folder (keep wintun.dll next to CS2 Tools.exe).
2. Run CS2 Tools.exe. Nothing to install.
3. If Windows SmartScreen says "Windows protected your PC" (unsigned app): click **More info** -> **Run anyway**.
4. Switch language at the top bar: **English** / **Tiếng Việt**.

## Account safety (VAC)
CS2 Tools never opens cs2.exe, never injects DLLs or Winsock hooks, never sends keys/mouse input, and never modifies game install files.