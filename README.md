<div align="center">

# VyseTV Defaults Plugin

Save your favorite server, audio language, subtitles, and sound settings in [VyseTV](https://github.com/ayman700-UX/VyseTV) so you don't have to pick them again on every episode.

[![Release](https://img.shields.io/github/v/release/2wnontop/vysetv-defaults-plugin?label=download&color=ffa53a)](https://github.com/2wnontop/vysetv-defaults-plugin/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Mac%20%7C%20Windows%20%7C%20Android%20%7C%20iOS%20%7C%20Linux-2a2d3d)](#direct-downloads)
[![Source Fork](https://img.shields.io/badge/full%20source-2wnontop%2FVyseTV-2a2d3d)](https://github.com/2wnontop/VyseTV)

[Preview](#preview) · [What it does](#what-it-does) · [Quick Patch Script](#quick-patch-script) · [Direct Downloads](#direct-downloads) · [FAQ](#faq)

</div>

> [!NOTE]
> This is only up for people who want this right now. I already asked the VyseTV devs to add it, they just haven't yet and nobody knows when they will. Once it's built into normal VyseTV, you won't need this anymore.
>
> Because this is a community build, VyseTV account login/sync and Watch Party won't connect (VyseTV keeps its account server private). Everything else works normally without signing in.

## Preview

<p align="center">
  <img src="assets/defaults-overview.png" alt="Defaults tab" width="420" />
  <img src="assets/defaults-subtitles.png" alt="Subtitle Source dropdown" width="420" />
</p>

## What it does

Open the player settings and go to **Defaults** (on a TV remote, press the bookmark button):

- **Preferred Server / Source**: picks your favorite server first every time, and automatically switches to another one if an episode is missing.
- **Audio**: sets your default language (Japanese, English, etc.) and lets you switch audio tracks on the current video.
- **Subtitle Source**: picks the exact subtitle track you want, or sets subtitles to Auto or Off.
- **Sound**: audio sync, channels, volume levelling, and passthrough all in one place.
- **Picture-in-Picture toggle**: one-tap PiP button in the top-right corner of the player (or press **`I`** on desktop) to pop the video in and out of a floating window, plus an **Auto PiP** toggle inside Defaults.
- **Auto next countdown**: increase or decrease how long VyseTV waits before autoplaying the next episode (`5s` to `60s`), adjustable inside Defaults and in Settings -> Playback.
- **OR / AND / NOT genre filters**: in Movies & TV Discover filters, tap any genre to cycle **OR** (yellow check), **AND** (green plus), and **NOT** (red minus) so you can mix genres like Action or Sci-Fi while excluding Documentary or Romance.

Works for both anime and regular movies/shows, saved separately so they don't overwrite each other. Changes apply right away and carry over to the next episode.

## Quick Patch Script

Already have VyseTV installed on **Mac**, **Windows**, or **Linux**? You don't need to uninstall or re-download the app. Run the script below and it updates your VyseTV in place without touching your watch history, settings, addons, or any other VyseTV plugins you installed. Whenever VyseTV releases an update later, just run it again.

<details>
<summary><b>Mac</b> (Terminal, requires Xcode from the App Store)</summary>

```bash
curl -fsSL https://raw.githubusercontent.com/2wnontop/vysetv-defaults-plugin/main/install.sh | bash
```

</details>

<details>
<summary><b>Windows</b> (PowerShell)</summary>

```powershell
irm https://raw.githubusercontent.com/2wnontop/vysetv-defaults-plugin/main/install.ps1 | iex
```

</details>

<details>
<summary><b>Linux</b> (Terminal, works on x86_64 and ARM64)</summary>

```bash
curl -fsSL https://raw.githubusercontent.com/2wnontop/vysetv-defaults-plugin/main/install.sh | bash
```

</details>

## Direct Downloads

On **Android, iPhone/iPad, Linux**, or prefer grabbing a ready-to-use file instead of running the script? Download the file for your device from the **[Latest Release](https://github.com/2wnontop/vysetv-defaults-plugin/releases/latest)**:

| Device | File | How to install |
| --- | --- | --- |
| **Mac** | `VyseTV-defaults-macos.dmg` | Open it and drag VyseTV to Applications *(first open: right-click -> Open)* |
| **Windows** | `VyseTV-defaults-windows-x64.zip` | Unzip and open `vyse_tv.exe` |
| **Android / Android TV** | `VyseTV-defaults-android-arm64.apk` | Install the APK *(use `armv7` on older devices)* |
| **iPhone / iPad** | `VyseTV-defaults-ios-unsigned.ipa` | Sideload with AltStore, SideStore, Sideloadly, or TrollStore |
| **Linux** | `VyseTV-defaults-linux-x86_64.AppImage` | Download and run it *(or `aarch64` on ARM)* |

Your watch history, settings, and addons are safe. *(On Android, you may need to uninstall normal VyseTV first before installing this one.)*

## FAQ

<details>
<summary><b>Why would someone need this?</b></summary>

I was watching a 20-season anime with tons of episodes and got tired of having to switch the server, audio, and subtitles over and over again at the start of every single episode just to watch it. That sucked. With this, you pick what you like once and every episode after that just starts the way you want it.

</details>

<details>
<summary><b>Why isn't this on the VyseTV Addons / Plugins page?</b></summary>

The Addons page inside VyseTV can only add new sites to watch shows from. It can't change the video player or add new tabs/buttons, so this has to be installed as its own app update until the VyseTV devs add it officially.

</details>

<details>
<summary><b>Does account sync / Watch Party work in this build?</b></summary>

Because this is a community build and not signed by the official VyseTV devs, account sync, Watch Party, and built-in auto-updates aren't included. Everything else works like normal.

</details>

<details>
<summary><b>Can I use this with the Previous Episodes plugin too?</b></summary>

Yes. Just run both install scripts in any order. They save your active plugins and automatically keep both installed together without overwriting each other (pass `--remove` / `-Remove` later to remove one).

</details>

<details>
<summary><b>Where can I see the full changed files?</b></summary>

All changed files are browsable on GitHub at [2wnontop/VyseTV](https://github.com/2wnontop/VyseTV), or as a single diff in `defaults.patch`.

</details>
