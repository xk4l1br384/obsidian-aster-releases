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

Obsidian 2.0.1 is the version you can download. It's built on Aster 1.2.0, so the official Aster has newer features that Obsidian doesn't have yet. Compared on December 29, 2026.

| | Official Aster 1.3.6 | Obsidian 2.0.1 |
| :-- | :-- | :-- |
| **Games from another PC** | Not built in | Stream tab, using [Nightjar](https://github.com/RamazanKara/nightjar) |
| **2026 Steam Controller** | Not supported yet | Works with Steam open or closed |
| **YouTube** | The website, inside Aster | The TV version, using [VacuumTube](https://github.com/shy1132/VacuumTube) |
| **Plex HTPC and Netflix** | Add them as apps | Each has its own setup in Settings |
| **Long game lists** | Scroll | LT and RT jump a page and show the letter |
| **Random game** | No | View picks an installed game for you |
| **Themes and reading** | Dark and Light | Two more themes, high contrast and larger text |
| **Aster Vision, performance overlay, Lossless Scaling, OptiScaler** | ✓ | Not yet |
| **Discord, Spotify, cloud saves, installing games and emulators** | ✓ | Switched off in 2.0.1 |

Nightjar, VacuumTube and Plex HTPC are separate apps that you install yourself.

I've also [offered the Steam Controller work to the official Aster](https://github.com/LoZazaMastro/Aster/pull/74).

## My focus: self-hosted media

I'm building this around my own music and videos. Today, Obsidian plays your music folders, as Aster does, and opens Plex HTPC for your videos.

Stremio is supported and will stay as it is, with no future updates planned.

## What's next

**In private testing for 2.0.2**

- Steam Controller fixes, including in YouTube
- Game and emulator installs and cloud saves, switched back on
- Discord and Spotify as options, off until you turn them on
- A mouse switch for the controller in Control Center
- A choice of Stable or Preview updates

**Planned**

- The fixes and features from newer Aster versions
- One-press installs of Nightjar and VacuumTube, with no keyboard or browser
- Your Plex library on Obsidian's own screens
- Obsidian's own look, to match the logo above

**Maybe later**

- [FramePacer](https://store.steampowered.com/app/4874400) controls in Control Center
- Installing [Rubylight](https://github.com/RamazanKara/Rubylight), so your Obsidian PC can stream its games to another device

## Install

1. Download the setup file from the [latest release](https://github.com/xk4l1br384/obsidian-aster-releases/releases/latest).
2. Run it from your own Windows account. It isn't code-signed, so Windows may show a warning.

Obsidian needs 64-bit Windows, and keeps its settings separate from the official Aster.

- **2026 Steam Controller:** there's nothing to set up. In 2.0.1, YouTube with Steam open needs Steam's desktop layout: hold Start for about three seconds to switch.
- **Original Steam Controller:** connect it before setup and choose **Copy Aster path**. In Steam, choose **Games → Add a Non-Steam Game to My Library**, browse to that path and add it. Then start Obsidian from Steam.
- **Gaming Mode at sign-in:** leave it off for now. I haven't finished testing updates and uninstalling with it on.

## Updates and source

Check for updates in **Settings → System → Updates**. Obsidian checks the update's signature before it installs.

Each release has its own source archive and SHA-256 checksums. GitHub's automatic "Source code" links contain only this page.

## License and credits

Aster - Obsidian is distributed under [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). The full credits are in `CREDITS.md` in the source archive.

Obsidian is not affiliated with the official Aster, or with the apps and stores named here.
