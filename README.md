<div align="center">

# David's VyseTV Plugins

A bundle of quality-of-life features for [VyseTV](https://github.com/ayman700-UX/VyseTV): saved player defaults, video brightness boost (50% to 200%), one-tap PiP toggle, adjustable Auto next countdown, Netflix-style Content Warning overlay, full Xbox/PlayStation Game Controller support, Private E2E-Encrypted Friends & Watch Together, Previous Episode controls, full anime episode lists, OR / AND / NOT genre search filters, and a Complete Franchise section on movie pages.

[![Release](https://img.shields.io/github/v/release/2wnontop/davids-vysetv-plugins?label=download&color=ffa53a)](https://github.com/2wnontop/davids-vysetv-plugins/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Mac%20%7C%20Windows%20%7C%20Android%20%7C%20iOS%20%7C%20Linux-2a2d3d)](#direct-downloads)
[![Source Fork](https://img.shields.io/badge/full%20source-2wnontop%2FVyseTV-2a2d3d)](https://github.com/2wnontop/VyseTV)

[Previews](#previews) · [What's included](#whats-included) · [Quick Patch Script](#quick-patch-script) · [Direct Downloads](#direct-downloads) · [For Developers](#for-vysetv-developers) · [FAQ](#faq)

</div>

> [!NOTE]
> I kept seeing people run into the same small annoyances and ask for these features. Since I don't have to juggle everything the main VyseTV developers are working on, I can build and share these quickly for anyone who wants them right now.
>
> The VyseTV devs are totally welcome to use any of this code as a head start to bring these into the official app faster, or even build a Vencord-style plugins page inside VyseTV where people can toggle community features on and off without separate installs.
>
> Because this is a community build, official VyseTV account sync won't connect (VyseTV keeps its account server private), **but Private Friends, End-to-End Encrypted Chat, and Watch Together work right out of the box in the Party tab with zero account needed.** Everything else works normally without signing in.

## Previews

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/player-controls.png" alt="Previous episode button and PiP toggle in the player" />
      <br />
      <sub><b>Player controls:</b> Previous Episode (<code>|&lt;</code>) beside Next, and one-tap PiP toggle top-right</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/episodes-drawer.png" alt="Episodes drawer showing earlier episodes above Now playing" />
      <br />
      <sub><b>Full anime Episodes list:</b> shows Episode 1 onward above the current episode</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/defaults-tab.png" alt="Defaults tab with Preferred Server, Audio, Subtitles, Sound, Auto next, and Auto PiP" />
      <br />
      <sub><b>Defaults tab:</b> preferred server, audio, subtitles, sound, Auto next countdown, and Auto PiP</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/discover-genres.png" alt="Discover genre filters with OR, AND, and NOT cycling" />
      <br />
      <sub><b>Discover genre filters:</b> tap any genre to cycle yellow <b>OR</b>, green <b>AND</b>, and red <b>NOT</b></sub>
    </td>
  </tr>
</table>

## What's included

### Player Defaults, PiP Toggle & Auto Next (`patches/defaults.patch`)
- **Defaults tab** (player Settings -> **Defaults**, or bookmark button on TV remotes):
  - **Preferred Server / Source**: picks your favorite server first every time and falls back automatically if an episode is missing. Only shows sources actually available for the show you're watching.
  - **Audio**: sets your default language (Japanese, English, etc.) and switches tracks live on the current video.
  - **Subtitle Source**: picks the exact subtitle track you want, or sets subtitles to Auto or Off.
  - **Sound**: audio sync, channels, volume levelling, and passthrough in one place.
  - **Auto next countdown**: increase or decrease how long VyseTV waits before autoplaying the next episode (`5s` to `60s`), adjustable inside Defaults and in Settings -> Playback.
  - **Auto PiP**: toggle automatic Picture-in-Picture on or off right inside Defaults (Mac, iOS, Android).
- **One-tap Picture-in-Picture toggle**: adds a PiP button in the top-right corner of the player (or press **`I`** on desktop) to pop the video in and out of a floating window, plus a clean **Return to player** button on Mac while PiP is active.
- **Video Brightness boost (`50%` to `200%`)**: brighten dark episodes and movies (or dim the picture for night viewing) straight from the top-right Brightness icon in the video player (with a live slider, quick presets `80% / 100% / 130% / 160% / 200%`, and 1-tap Reset), inside **Settings -> More -> Picture -> Brightness**, or with keyboard shortcuts (**`]`** brighter, **`[`** dimmer, **`\`** reset). Uses GPU Core Image gamma/exposure filters on Mac (zero overhead at `100%`, black bars stay pure black), native mpv GPU `brightness` + `gamma` on Windows/Linux/Android mpv, and a clean fallback tint on other engines. Saves per device across episodes and movies.
- **Dual In-App Update Checkers (VyseTV + GitHub Plugins)**: in **Settings -> About**, the top **VyseTV** section checks official VyseTV updates (`ayman700-UX/VyseTV`), and right underneath it **David's Plugins (GitHub)** checks `2wnontop/davids-vysetv-plugins` releases automatically after launch and every 15 minutes (or anytime with **Check now**). When a new plugin release drops, a popup asks if you want to **Update now**, downloads the build for your device with a live progress bar, and installs + restarts automatically on **Mac, Windows, and Linux AppImage** (or launches Android's installer / iOS download link).
- **Netflix-style Content Warning overlay**: briefly shows a top-left content advisory (`VIOLENCE`, `PROFANITY`, `NUDITY`, `ALCOHOL/DRUGS` with color-coded `mild` / `moderate` / `severe` levels and age rating badge) for 7 seconds when playback starts on Movies, TV Shows, and Anime, then fades out cleanly without blocking clicks. Toggleable in **Defaults** and **Settings -> Playback**.
- **OR / AND / NOT genre filters in Search, Discover & Anime**: tap any genre to cycle **✓ OR** (yellow, default), **+ AND** (green), and **− NOT** (red) across Movies, TV Shows, and Anime. On the **Search** page, genre groups sit at the top with an inline filter bar right in the middle so you can pick type, sort, and OR / AND / NOT genres and see matching movies and shows live right below (or open full Discover filters with one click).
- **Complete Franchise section on Movies**: adds a separate **Complete Franchise** tab right beside **More like this** (leaving More like this untouched) showing every movie in a franchise in chronological **release order** (`#1`, `#2`, ...), including sequels, reboots, and crossovers (e.g. opening *Friday the 13th (1980)* shows all sequels plus *Freddy vs. Jason* and the *2009* reboot). Marks the currently open movie (`Viewing`), shows green watched ticks on films you've already seen, and lets you jump straight through the whole series.
- **Full Game Controller Support (Xbox One / Series, PS4, PS5, Switch Pro, HID)**: navigate the entire app and video player with a controller across **Mac, Windows, Linux, Android, and iPhone/iPad** with zero extra software needed (native `GameController` on Apple, `XInput` + Sony/HID `winmm` on Windows, kernel joystick on Linux, `MotionEvent` sticks/hats/triggers on Android):
  - **D-pad / Left Stick**: move focus smoothly everywhere (with deadzone hysteresis and dominant-axis lock so there's no stick drift or accidental diagonal jumps)
  - **A / ✕**: select / open / show player controls
  - **B / ○**: back / close overlay or drawer
  - **X / □**: context menu
  - **Y / △** or **Start / Options**: Play / Pause
  - **LB / RB** (**L1 / R1**): Previous / Next Episode
  - **LT / RT** (**L2 / R2**): Seek Backward / Forward
  - Automatically releases all held inputs when you alt-tab, minimize, or disconnect the controller so nothing ever gets stuck. Toggleable in **Settings -> Playback**.
- **Private Friends, E2E Encrypted Live Chat & Watch Together** *(toggleable in **Settings -> About**)*:
  - **Zero-account Private Friends in Party**: copy your `VYSE-F1-...` Friend Code (or share via QR code), paste a friend's code to send an encrypted friend request, and accept right inside the **Party** tab. Turn **Private Friends & Watch Together** off in **Settings -> About** anytime to restore the original VyseTV Party screen.
  - **End-to-End Encrypted Persistent Chat**: every message is encrypted on-device with **ECDH P-256 + HKDF-SHA256 + AES-256-GCM** (random 12-byte nonces + 128-bit auth tags + verifiable safety code). Includes live typing indicators, read receipts, offline catch-up, and local history so you can always come back to old messages.
  - **Right-Edge Hover Friends Drawer in the Video Player**: stays completely invisible while watching and only slides out when your cursor reaches the middle of the right edge (or while controls are open on touch screens), showing your live timestamp (e.g. `12:34`), quick encrypted chat, and a one-click **`Ask`** button next to each friend.
  - **Instant Focus & Ready-Barrier Sync**: when you press **Ask**, your friend's VyseTV app comes straight to the front above other windows asking *"`David asks to watch <Title> starting at 12:34` (Yes / No)"*. When they press **Yes**, both players load and wait on a ready barrier so both videos start at the exact same moment.
  - **Full Bidirectional Watch Sync**: either person can play, pause, seek, skip intro/recap/credits, change playback speed, or switch episodes (Next / Previous / Episodes drawer), with automatic buffering wait-and-resume and background drift correction.

### Previous Episodes & Full Anime Episode List (`patches/previous-episodes.patch`)
- **Previous Episode button (`|<`)**: sits right next to Next Episode on Mac, Windows, Linux, iPhone/iPad, Android, and TV remotes. Works across seasons too (going back from Season 2 Episode 1 jumps to the last episode of Season 1).
- **Keyboard shortcut**: press **`P`** (or your media Previous key) to jump back an episode.
- **Full anime Episodes list**: opening the **Episodes** drawer on an anime now shows every episode from Episode 1 onward instead of hiding earlier episodes, and scrolls straight to the current episode even in 200+ episode anime.

## Quick Patch Script

Already have VyseTV installed on **Mac**, **Windows**, or **Linux**? You don't need to uninstall or re-download the app. Run one command and it updates your VyseTV in place with all plugins without touching your watch history, settings, or addons. Whenever VyseTV releases an update later, just run it again.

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

*Want only one patch instead of everything? Pass `--only defaults` or `--only previous-episodes` on Mac/Linux (or `-Only defaults` on Windows).*

## Direct Downloads

On **Android, iPhone/iPad, Linux**, or prefer grabbing a ready-to-use file instead of running the script? Download the file for your device from the **[Latest Release](https://github.com/2wnontop/davids-vysetv-plugins/releases/latest)**:

| Device | File | How to install |
| --- | --- | --- |
| **Mac** | `VyseTV-plugins-macos.dmg` | Open it and drag VyseTV to Applications *(first open: right-click -> Open)* |
| **Windows** | `VyseTV-plugins-windows-x64.zip` | Unzip and open `vyse_tv.exe` |
| **Android / Android TV** | `VyseTV-plugins-android-arm64.apk` | Install the APK *(use `armv7` on older devices)* |
| **iPhone / iPad** | `VyseTV-plugins-ios-unsigned.ipa` | Sideload with AltStore, SideStore, Sideloadly, or TrollStore |
| **Linux** | `VyseTV-plugins-linux-x86_64.AppImage` | Download and run it *(or `aarch64` on ARM)* |

Your watch history, settings, and addons are safe. *(On Android, you may need to uninstall normal VyseTV first before installing this one.)*

## For VyseTV Developers

Everything is cleanly based on VyseTV `1.0.7` (`655cf26`) so you can review or cherry-pick any feature directly without digging around:

- **Full side-by-side diff on GitHub:** [Compare against VyseTV `1.0.7`](https://github.com/ayman700-UX/VyseTV/compare/655cf26...2wnontop:VyseTV:main) (or browse commits at [2wnontop/VyseTV](https://github.com/2wnontop/VyseTV/commits/main))
- **Modular patches:** [`patches/defaults.patch`](patches/defaults.patch) and [`patches/previous-episodes.patch`](patches/previous-episodes.patch) both apply cleanly in either order with plain `git apply` (zero conflicts)

### Feature to Files Map

| Feature | Files touched |
| --- | --- |
| **In-App Dual Updaters (VyseTV + GitHub Plugins)** | [`plugin_release.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/updates/plugin_release.dart), [`updater.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/updates/updater.dart), [`update_dialog.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/widgets/dialogs/update_dialog.dart), [`shell.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/shell/shell.dart), [`profile_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/profile/profile_page.dart) |
| **Video Brightness boost (`50%` to `200%`)** | [`video_brightness.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/video_brightness.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart), [`app_settings.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/app_settings.dart), [`player.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/mpv/player/player.dart), [`player_base.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/mpv/player/player_base.dart), [`player_native.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/mpv/player/player_native.dart), [`MpvPlayerCore.swift`](https://github.com/2wnontop/VyseTV/blob/main/macos/Runner/MpvPlayer/MpvPlayerCore.swift), [`MpvPlayerPlugin.swift`](https://github.com/2wnontop/VyseTV/blob/main/macos/Runner/MpvPlayer/MpvPlayerPlugin.swift) |
| **Private Friends, E2E Encrypted Chat & Watch Together** | [`peer_crypto.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/party/peer_crypto.dart), [`peer_friends.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/party/peer_friends.dart), [`peer_friends_view.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/party/peer_friends_view.dart), [`watch_invite_overlay.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/party/watch_invite_overlay.dart), [`friends_edge_drawer.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/friends_edge_drawer.dart), [`party_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/party/party_page.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart), [`main.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/main.dart) |
| **Game Controller support (Xbox / PS4 / PS5 / HID)** | [`gamepad_service.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/dpad/gamepad_service.dart), [`main.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/main.dart), [`MainFlutterWindow.swift`](https://github.com/2wnontop/VyseTV/blob/main/macos/Runner/MainFlutterWindow.swift), [`AppDelegate.swift`](https://github.com/2wnontop/VyseTV/blob/main/ios/Runner/AppDelegate.swift), [`flutter_window.cpp`](https://github.com/2wnontop/VyseTV/blob/main/windows/runner/flutter_window.cpp), [`my_application.cc`](https://github.com/2wnontop/VyseTV/blob/main/linux/runner/my_application.cc), [`MainActivity.kt`](https://github.com/2wnontop/VyseTV/blob/main/android/app/src/main/kotlin/com/vyse/vyse_tv/MainActivity.kt) |
| **Netflix-style Content Warning overlay** | [`content_warning.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/catalog/content_warning.dart), [`content_warning_overlay.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/content_warning_overlay.dart), [`tmdb.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/catalog/tmdb.dart), [`app_settings.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/app_settings.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart), [`player_menus.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_menus.dart), [`profile_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/profile/profile_page.dart), [`phone_settings.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/phone_edit/phone_settings.dart) |
| **Complete Franchise section (Movies)** | [`franchise.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/catalog/franchise.dart), [`tmdb.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/catalog/tmdb.dart), [`details_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/details/details_page.dart) |
| **OR / AND / NOT genres (Movies & TV Discover + Search)** | [`discover.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/catalog/discover.dart), [`discover_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/discover/discover_page.dart), [`search_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/search/search_page.dart) |
| **OR / AND / NOT genres (Anime / AniList)** | [`anilist.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/anime/anilist.dart), [`anime_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/anime/anime_page.dart) |
| **Autoplay Next Episode countdown (`5s`–`60s`)** | [`app_settings.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/app_settings.dart), [`phone_settings.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/phone_edit/phone_settings.dart), [`player_menus.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_menus.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart), [`profile_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/profile/profile_page.dart) |
| **One-tap PiP toggle + macOS return overlay** | [`player_chrome.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_chrome.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart) |
| **Player Defaults tab (Server, Audio, Subtitles, Sound, Auto PiP)** | [`app_settings.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/data/app_settings.dart), [`player_menus.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_menus.dart), [`player_chrome.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_chrome.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart), [`player_episodes.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_episodes.dart), [`details_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/details/details_page.dart), [`anime_details_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/details/anime_details_page.dart) |
| **Previous Episode (`\|<`, `P` key, cross-season) & full anime list** | [`player_chrome.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_chrome.dart), [`player_episodes.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_episodes.dart), [`player_page.dart`](https://github.com/2wnontop/VyseTV/blob/main/lib/screens/player/player_page.dart) *(standalone in `patches/previous-episodes.patch`)* |
| **Unit tests (64 tests)** | [`defaults_test.dart`](https://github.com/2wnontop/VyseTV/blob/main/test/defaults_test.dart), [`previous_episodes_test.dart`](https://github.com/2wnontop/VyseTV/blob/main/test/previous_episodes_test.dart) |

### Test locally against VyseTV `main`

```bash
git apply patches/defaults.patch
git apply patches/previous-episodes.patch
flutter test test/defaults_test.dart test/previous_episodes_test.dart
```

## FAQ

<details>
<summary><b>Why isn't this on the VyseTV Addons / Plugins page?</b></summary>

Right now the Addons page inside VyseTV can only add new sites to stream from. It can't change the player UI, add buttons, or update Discover filters, so these have to be installed as an app update until VyseTV adds them officially (or adds a built-in UI plugins system like Vencord).

</details>

<details>
<summary><b>Does account sync / Watch Party work in this build?</b></summary>

Because this is a community build and not signed by the official VyseTV devs, official VyseTV account sync isn't connected. Private Friends, E2E Encrypted Chat, Watch Together, and in-app quick plugin updates all work right out of the box without signing in.

</details>

<details>
<summary><b>Where can I see the full changed files?</b></summary>

Every changed file is browsable on GitHub at [2wnontop/VyseTV](https://github.com/2wnontop/VyseTV), or as clean modular diffs inside the `patches/` folder (`patches/defaults.patch` and `patches/previous-episodes.patch`).

</details>
