---
layout: post
title: "DeskMorph 0.1: Switch Your GNOME Desktop Look in One Click"
categories: [gnome, linux, desktop, release]
tags: [deskmorph, gnome, gnome-shell, themes, debian, windows-xp, macos, tahrik-studio]
description: "DeskMorph 0.1.1 is out: a free GNOME app that turns your desktop into macOS, Windows 11, XP, 98 or classic Ubuntu style in one click, and back again."
image: /assets/images/post-images/deskmorph/deskmorph-0-1-release.webp
---

**Tahrik Studio** released DeskMorph 0.1.1 on December 6, 2026, the first public version of its desktop look switcher for GNOME. DeskMorph changes the theme, icons, cursor, fonts, wallpaper, panels, taskbar, dock and start menu together, so your desktop can look like macOS, Windows 11, Windows XP, Windows 98 or GNOME 2-era Ubuntu. Your original desktop is saved first, and one click brings it back.

![DeskMorph 0.1 desktop looks for GNOME: Luna, Cupertino, Redmond 11, Classic 98, Human and the original GNOME desktop](/assets/images/post-images/deskmorph/deskmorph-0-1-release.webp)

Theming GNOME by hand means a GTK theme, an icon pack, a cursor theme, fonts and four or five Shell extensions, each with its own settings. Undoing all of that later is harder still. DeskMorph wraps the whole job into one app and keeps a way back, which makes it a low-risk way to try a different layout. It suits people moving from Windows or macOS who want a familiar desktop, and anyone who misses an older look. The app is new, so expect rough edges outside its main test platform, Debian 13 with GNOME 48.

## Five desktop looks

| Look | Inspired by | What you get |
|---|---|---|
| Cupertino (light/dark) | macOS | Global menu bar on top, centred dock, window buttons on the left |
| Redmond 11 (light/dark) | Windows 11 | Centred taskbar, start menu, tray and clock on the right |
| Luna | Windows XP | Blue taskbar, green start button, two-column start menu |
| Classic 98 | Windows 98 | Grey bevelled taskbar, cascading Start menu, teal desktop, retro sounds |
| Human | Ubuntu 8.04–9.10 | Beige top panel with Applications, Places and System menus, window list at the bottom |

All looks are built from open-source community themes such as WhiteSur, Fluent, Chicago95 and the B00merang Windows XP theme, plus Shell extensions like Dash to Panel, Dash to Dock and ArcMenu. No Apple or Microsoft artwork is included, and the project is not affiliated with Apple, Microsoft or Canonical. If you like this kind of desktop change, [Zorin OS](https://www.opensourcefeed.org/Zorin-OS-12.3-release-includes-better-windows-application-support-and-visual-improvements/) and [helloSystem](https://www.opensourcefeed.org/hellosystem-070-has-been-released/) take a similar idea further at the distribution level. DeskMorph brings it to a standard GNOME install.

## What's in DeskMorph 0.1?

### The whole desktop, not only the theme

- **One switch changes everything.** GTK 3 and GTK 4/libadwaita apps, GNOME Shell, panels, dock, start menu, icons, cursor, fonts, wallpaper, sounds and desktop icons change together.
- **Classic cascading menus.** A bundled Shell extension, DeskMorph Classic Menus, draws a single-column Start menu with a side banner for Classic 98, a two-column Start menu with "All Programs" for Luna, and Applications, Places and System menus for Human. These need GNOME 48 or 49.
- **Matching title bars.** Window buttons and title bars follow the look in GTK 3 apps, libadwaita apps and X11 windows, including inactive windows.

### A safe way back

- **Write-once snapshot.** Before the first change, DeskMorph saves your original GNOME settings and never overwrites them. Restore them from the app, with `deskmorph restore`, or with **Super+Shift+R**.
- **Auto-revert.** After each switch, a "Keep this look?" dialog goes back on its own after 15 seconds if you do not answer, which helps if a look leaves the screen hard to use.

### Setup and downloads

- **No root for the looks.** Themes and extensions go into your home folder. The app may ask once for your password to install two small libraries, one for the start menus and one for desktop icons.
- **One logout, then instant switching.** The first switch prepares every look at once. After one logout, GNOME Shell has loaded the new extensions and switching needs no dialogs.
- **Verified downloads.** Each theme is pinned to an exact upstream release or commit and checked with SHA-256. Run `deskmorph fetch --all` once and later switches work offline.
- **GUI and command line.** A libadwaita app with screenshot previews, a `deskmorph` command for scripts, and an optional quick-switch menu in the top bar or taskbar.

Version 0.1.1 follows 0.1.0 from the same day. It changes the app ID to `io.github.Tahrik_OSS.DeskMorph` so it can be submitted to Flathub. The Debian package is still called `deskmorph`.

## Requirements

- GNOME Shell 45 or newer on Wayland or X11. Layouts are tuned for GNOME 48 on Debian 13.
- Python 3.11 or newer with PyGObject, GTK 4 and libadwaita 1.5 or newer.
- Internet access the first time you use each look.

On GNOME 45 to 47, the looks still work, but the menus fall back to ArcMenu in Luna and Classic 98 and to the standard Applications and Places menus in Human. The GNOME desktop has changed a lot since [GNOME 40 moved to a horizontal workspace layout](https://www.opensourcefeed.org/gnome-40-release/), and DeskMorph targets the current Shell.

## Download DeskMorph 0.1.1

DeskMorph is free software under the GPL-3.0-or-later license. Get the `.deb` package from the [GitHub releases page](https://github.com/Tahrik-OSS/deskmorph/releases/tag/v0.1.1) and install it on Debian or Ubuntu with:

```sh
sudo apt install ./deskmorph_0.1.1_all.deb
```

You can also install it into your home folder without root by cloning the repository and running `./install.sh`. A Flatpak manifest is in the repository, but the Flatpak build has not been tested for this release.

To try a look safely, keep **Super+Shift+R** in mind: it restores your original desktop from any look.

## References

- [DeskMorph on GitHub](https://github.com/Tahrik-OSS/deskmorph)
- [DeskMorph 0.1.1 release](https://github.com/Tahrik-OSS/deskmorph/releases/tag/v0.1.1)
- [DeskMorph changelog](https://github.com/Tahrik-OSS/deskmorph/blob/main/CHANGELOG.md)
