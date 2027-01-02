<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/obsidian-dark.svg">
  <img src="assets/obsidian-light.svg" width="480" alt="Obsidian">
</picture>

</div>

> [!WARNING]
> **This is a personal project. I recommend using the [official Aster](https://github.com/LoZazaMastro/Aster) first.**
>
> **This fork has its own bugs and is under construction.**

<div align="center">

A personal fork of [Aster](https://github.com/LoZazaMastro/Aster), the controller-first launcher that makes a Windows PC feel like a console.

[**Get the official Aster**](https://github.com/LoZazaMastro/Aster/releases/latest) &nbsp;·&nbsp; [Download Obsidian](https://github.com/xk4l1br384/obsidian-aster-releases/releases/latest)

</div>

Aster is made by [LoZazaMastro](https://github.com/LoZazaMastro), and most of what you see here is their work. Obsidian is where I add what I want on my own TV: game streaming, better Steam Controller support, and self-hosted media.

## What's different

Obsidian 2.0.3 is the version you can download. It's built on Aster 1.3.6, so the official Aster has newer features that Obsidian doesn't have yet. Compared on January 2, 2027.

| | Official Aster 1.4.0 | Obsidian 2.0.3 |
| :-- | :-- | :-- |
| **Games from another PC** | Not built in | Stream tab, using [Nightjar](https://github.com/RamazanKara/nightjar) |
| **2026 Steam Controller** | Supported since 1.4.0 | Supported, including in YouTube through VacuumTube |
| **YouTube** | The website, inside Aster | The TV version, using [VacuumTube](https://github.com/shy1132/VacuumTube) |
| **Plex HTPC and Netflix** | Add them as apps | Each has its own setup in Settings |
| **Long game lists** | Scroll | LT and RT jump a page and show the letter |
| **Random game** | No | View picks an installed game for you |
| **Themes and reading** | Dark and Light | Two more themes, high contrast and larger text |
| **Apps on Home** | No row for apps | An Applications row under your games, with favorites first |
| **Installing games and emulators, cloud saves** | ✓ | ✓ |
| **Discord and Spotify** | ✓ | Optional, off until you turn them on |
| **Aster Vision, performance overlay, Lossless Scaling, OptiScaler** | ✓ | Switched off for now |

Nightjar, VacuumTube and Plex HTPC are separate apps that you install yourself.

My Steam Controller work is now [part of the official Aster](https://github.com/LoZazaMastro/Aster/pull/74) too.

## My focus: self-hosted media

I'm building this around my own music and videos. Today, Obsidian plays your music folders, as Aster does, and opens Plex HTPC for your videos.

Stremio is supported and will stay as it is, with no future updates planned.

## What's new and what's next

**New in 2.0.3**

- Most offline games pause when you open Control Center, Obsidian's own pages or another app
- Settings sorted into seven groups
- Obsidian's own look, to match the logo above
- A mouse switch for the controller in Control Center
- A choice of Stable or Preview updates

Some of it hasn't been tried on a TV yet. The [release notes](https://github.com/xk4l1br384/obsidian-aster-releases/releases/tag/v2.0.3) list what.

**Planned**

- One-press installs of Nightjar and VacuumTube, with no keyboard or browser
- The fixes and features from Aster 1.4.0
- Your Plex library on Obsidian's own screens

**Maybe later**

- [FramePacer](https://store.steampowered.com/app/4874400) controls in Control Center
- Installing [Rubylight](https://github.com/RamazanKara/Rubylight), so your Obsidian PC can stream its games to another device

## Install

1. Download the setup file from the [latest release](https://github.com/xk4l1br384/obsidian-aster-releases/releases/latest).
2. Run it from your own Windows account. It isn't code-signed, so Windows may show a warning.

Obsidian needs 64-bit Windows, and keeps its settings separate from the official Aster.

- **2026 Steam Controller:** there's nothing to set up. It also works in YouTube in Steam's gamepad layout. If it doesn't respond there, check **Use the 2026 Steam Controller in VacuumTube** in Settings.
- **Original Steam Controller:** connect it before setup and choose **Copy Aster path**. In Steam, choose **Games → Add a Non-Steam Game to My Library**, browse to that path and add it. Then start Obsidian from Steam.
- **Gaming Mode at sign-in:** leave it off for now. I haven't finished testing updates and uninstalling with it on.

## Updates and source

Check for updates in **Settings → System → Updates**. Obsidian checks the update's signature before it installs.

Each release has its own source archive and SHA-256 checksums. GitHub's automatic "Source code" links contain only this page.

## License and credits

Aster - Obsidian is distributed under [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). The full credits are in `CREDITS.md` in the source archive.

Obsidian is not affiliated with the official Aster, or with the apps and stores named here.
