<div align="center">

# David's VyseTV Plugins

Extra quality-of-life plugins on top of [VyseTV `1.0.9`](https://github.com/ayman700-UX/VyseTV): fast in-app delta updates directly from GitHub with live percentage progress, dual VyseTV + GitHub plugin updaters, macOS GPU video brightness fix + quick top-bar slider, saved Player Defaults tab, and toggleable Private E2E-Encrypted Friends & Watch Together.

[![Release](https://img.shields.io/github/v/release/2wnontop/davids-vysetv-plugins?label=download&color=ffa53a)](https://github.com/2wnontop/davids-vysetv-plugins/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Mac%20%7C%20Windows%20%7C%20Android%20%7C%20iOS%20%7C%20Linux-2a2d3d)](#direct-downloads)
[![Source Fork](https://img.shields.io/badge/full%20source-2wnontop%2FVyseTV-2a2d3d)](https://github.com/2wnontop/VyseTV)

[Previews](#previews) · [What's included](#whats-included) · [Quick Patch Script](#quick-patch-script) · [Direct Downloads](#direct-downloads) · [For Developers](#for-vysetv-developers) · [FAQ](#faq)

</div>

> [!NOTE]
> Big shoutout to the official VyseTV team: **VyseTV `1.0.8` and `1.0.9`** officially adopted almost all of our earlier plugins right into the main app (Previous Episode controls, full anime episode lists, Content Warning overlay, Complete Franchise tab, OR / AND / NOT genre mixing, Game Controller support, Auto Next countdown, and one-tap PiP)!
>
> This repo is now cleanly rebased on **VyseTV `1.0.9`** (`36533c0`) and focuses purely on the extras that aren't in official VyseTV yet.

## Previews

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/defaults-tab.png" alt="Defaults tab with Preferred Server, Audio, Subtitles, Sound, Auto next, and Auto PiP" />
      <br />
      <sub><b>Defaults tab:</b> preferred server, audio, subtitles, sound, Auto next countdown, and Auto PiP</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/player-controls.png" alt="Player controls with quick brightness and PiP" />
      <br />
      <sub><b>Player controls:</b> quick top-bar controls alongside all official VyseTV 1.0.9 features</sub>
    </td>
  </tr>
</table>

## What's included (`patches/defaults.patch`)

- **Fast In-App Delta Updates from GitHub (`0%` to `100%` live progress)**:
  - **Dual update checkers in Settings -> About**: the top **VyseTV** section checks official upstream VyseTV (`ayman700-UX/VyseTV`), and right underneath it **David's Plugins (GitHub)** checks `2wnontop/davids-vysetv-plugins` releases automatically after launch and every 15 minutes (or anytime via **Check now**).
  - **Fast delta file pull**: when a plugin patch drops on the same VyseTV base version (`1.0.9`), clicking **Update now** pulls **only the small changed app files** (`VyseTV-delta-macos.tar.gz` ~20 MB instead of the full 151 MB DMG; `VyseTV-delta-windows-x64.zip` ~12 MB instead of the full zip), displays a live **0% to 100%** percentage bar inside the app, patches the files in place (with automatic backup rollback and Apple Silicon re-signing), and restarts VyseTV automatically.
  - **Seamless full upgrade fallback**: when upstream VyseTV updates (e.g. `1.0.9 -> 1.0.10`) or native code changes, the updater automatically pulls the full build right inside the app with the same live percentage bar and restarts automatically.
- **macOS GPU Video Brightness Fix + Quick Brightness Slider Popover**:
  - Fixes video brightness (`50%` to `200%`) on **Mac** (`vo=avfoundation` ignores mpv's built-in gamma/brightness properties) using GPU Core Image `CIGammaAdjust` + `CIExposureAdjust` directly on the video layer (zero overhead at `100%`, black bars stay pitch black, subtitles stay crisp).
  - Adds a 1-click **Brightness** sun icon in the top-right corner of the video player (with a live slider, quick presets `80% / 100% / 130% / 160% / 200%`, and Reset), a `More -> Picture -> Brightness` stepper, and a live HUD bar when nudging with **`[`**, **`]`**, or **`\`**.
- **Player Defaults tab** (player Settings -> **Defaults**, or bookmark button on TV remotes):
  - **Preferred Server / Source**: pins your favorite anime or film server first every time and falls back automatically if an episode is missing.
  - **Subtitle Source**: pins your preferred subtitle provider/release across episodes, or sets subtitles to Auto or Off.
  - **Audio, Sound, Auto next countdown, and Auto PiP**: all in one quick player tab, plus a clean **Return to player** overlay on Mac while Picture-in-Picture is active.
- **Private Friends, E2E Encrypted Live Chat & Watch Together** *(toggleable in **Settings -> About**)*:
  - **Zero-account Private Friends in Party**: copy your `VYSE-F1-...` Friend Code (or share via QR code), paste a friend's code to send an encrypted friend request, and chat privately with **ECDH P-256 + HKDF-SHA256 + AES-256-GCM** encryption and persistent local history.
  - **Hover-only Right-Edge Friends Drawer in the Player**: stays 100% invisible while watching and only expands outward when your cursor reaches the middle of the right edge (or while controls are tapped open on phones/tablets), showing your live timestamp and a one-click **`Ask`** button.
  - **Instant Focus, Ready-Barrier & Bidirectional Sync**: asking a friend brings their VyseTV window to the front with a Yes/No invite, waits until both players load so videos start together, and syncs play, pause, seek, skip intro/credits, speed, buffering, and episode switches across Mac, Windows, Linux, Android, and iOS.
  - **Toggleable anytime**: turn **Private Friends & Watch Together** off in **Settings -> About** to restore the original VyseTV Party screen and stop all background relay connections.

## Quick Patch Script

Already have VyseTV installed on **Mac**, **Windows**, or **Linux**? Run one command to update your VyseTV in place on top of official `1.0.9` without touching your watch history, settings, profiles, or addons.

<details>
<summary><b>Mac</b> (Terminal, requires Xcode from the App Store)</summary>

```bash
curl -fsSL https://raw.githubusercontent.com/2wnontop/davids-vysetv-plugins/main/install.sh | bash
```

</details>

<details>
<summary><b>Windows</b> (PowerShell)</summary>

```powershell
irm https://raw.githubusercontent.com/2wnontop/davids-vysetv-plugins/main/install.ps1 | iex
```

</details>

<details>
<summary><b>Linux</b> (Terminal, works on x86_64 and ARM64)</summary>

```bash
curl -fsSL https://raw.githubusercontent.com/2wnontop/davids-vysetv-plugins/main/install.sh | bash
```

</details>

## Direct Downloads

Grab a ready-to-use build from the **[Latest Release](https://github.com/2wnontop/davids-vysetv-plugins/releases/latest)** (after installing once, future plugin patches pull straight inside the app!):

| Device | File | How to install |
| --- | --- | --- |
| **Mac** | `VyseTV-plugins-macos.dmg` | Open it and drag VyseTV to Applications *(first open: right-click -> Open)* |
| **Windows** | `VyseTV-plugins-windows-x64.zip` | Unzip and open `vyse_tv.exe` |
| **Android / Android TV** | `VyseTV-plugins-android-arm64.apk` | Install the APK *(use `armv7` on older devices)* |
| **iPhone / iPad** | `VyseTV-plugins-ios-unsigned.ipa` | Sideload with AltStore, SideStore, Sideloadly, or TrollStore |
| **Linux** | `VyseTV-plugins-linux-x86_64.AppImage` | Download and run it *(or `aarch64` on ARM)* |

Your watch history, profiles, settings, and addons are safe. *(On Android, you may need to uninstall normal VyseTV first before installing this one.)*

## For VyseTV Developers

Everything is cleanly based on VyseTV `1.0.9` (`36533c0`) so you can review or cherry-pick any feature directly:

- **Full side-by-side diff on GitHub:** [Compare against VyseTV `1.0.9`](https://github.com/ayman700-UX/VyseTV/compare/36533c0...2wnontop:VyseTV:main) (or browse commits at [2wnontop/VyseTV](https://github.com/2wnontop/VyseTV/commits/main))
- **Clean single patch:** [`patches/defaults.patch`](patches/defaults.patch) applies cleanly with plain `git apply` on `36533c0`

### Feature to Files Map

| Feature | Files touched |
| --- | --- |
| **Fast In-App Delta Updates + Dual Updaters** | [`plugin_release.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/updates/plugin_release.dart), [`updater.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/updates/updater.dart), [`update_dialog.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/widgets/dialogs/update_dialog.dart), [`shell.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/shell/shell.dart), [`profile_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/profile/profile_page.dart) |
| **macOS GPU Video Brightness + Quick Slider Popover** | [`video_brightness.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/video_brightness.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart), [`player.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/mpv/player/player.dart), [`player_base.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/mpv/player/player_base.dart), [`player_native.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/mpv/player/player_native.dart), [`MpvPlayerCore.swift`](https://github.com/2wnontop/VyseTV/blob/main/macos/Runner/MpvPlayer/MpvPlayerCore.swift), [`MpvPlayerPlugin.swift`](https://github.com/2wnontop/VyseTV/blob/main/macos/Runner/MpvPlayer/MpvPlayerPlugin.swift) |
| **Private Friends, E2E Encrypted Chat & Watch Together** | [`peer_crypto.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/party/peer_crypto.dart), [`peer_friends.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/party/peer_friends.dart), [`peer_friends_view.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/party/peer_friends_view.dart), [`watch_invite_overlay.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/party/watch_invite_overlay.dart), [`friends_edge_drawer.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/friends_edge_drawer.dart), [`party_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/party/party_page.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart), [`main.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/main.dart) |
| **Player Defaults tab & macOS PiP Return Overlay** | [`app_settings.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/app_settings.dart), [`player_menus.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_menus.dart), [`player_chrome.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_chrome.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart), [`details_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/details/details_page.dart), [`anime_details_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/details/anime_details_page.dart) |
| **Unit tests** | [`defaults_test.dart`](https://github.com/2wnontop/VyseTV/blob/main/test/defaults_test.dart) |

### Test locally against VyseTV `1.0.9`

```bash
git apply patches/defaults.patch
flutter test test/defaults_test.dart
```

## FAQ

<details>
<summary><b>How do fast in-app updates work?</b></summary>

Each release publishes both full installers and small delta patch archives (containing only the updated Flutter app snapshot and assets). When you click **Update now** on a plugin patch built on the same VyseTV base version, VyseTV downloads only the small delta archive right inside the app with a live percentage progress bar, updates those files in place, and restarts automatically.

</details>

<details>
<summary><b>Does account sync / Party work in this build?</b></summary>

Because this is a community build and not signed by the official VyseTV devs, official VyseTV account sync isn't connected. Private Friends, E2E Encrypted Chat, Watch Together (toggleable in Settings -> About), and in-app quick plugin updates all work right out of the box without signing in.

</details>

<details>
<summary><b>Where can I see the full changed files?</b></summary>

Every changed file is browsable on GitHub at [2wnontop/VyseTV](https://github.com/2wnontop/VyseTV), or as a single clean diff in [`patches/defaults.patch`](patches/defaults.patch).

</details>
