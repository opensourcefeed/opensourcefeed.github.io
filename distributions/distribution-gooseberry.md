---
layout: distribution
uid: gooseberry
title: 'Gooseberry OS'
Category: Distribution
permalink: /distribution/gooseberry
type: Linux
logo: gooseberry.png
home_page: https://gooseberryos.org/
desktops: [cocon]
base: [debian]
preview: gooseberry.png
preview_caption: Gooseberry OS 0.6.1 desktop in the default mixed mode
image: /assets/images/preview/gooseberry.png
description: "Gooseberry OS is a Debian 13 beta distribution using the lightweight Cocon desktop for a GNOME-like workflow at about a third of GNOME's memory use. Features, releases and FAQ."

releases:
  Gooseberry OS 0.6.1 Beta: https://gooseberryos.org/blog/gooseberry-os-0.6-beta.html

seo:
  type: SoftwareApplication
  "applicationCategory": "OperatingSystem"
  "operatingSystem": "Linux"

last_modified_at: 2026-12-18
---

**Gooseberry OS** is a beta Linux distribution built on Debian 13 "trixie" that pairs Debian's packages, kernel and security updates with Cocon, a lightweight GTK desktop from the SliTaz project, customized into a GNOME-like workflow — top bar, overview, searchable app grid and quick settings — while using a fraction of GNOME's memory. It is an independent project, not affiliated with or endorsed by Debian or SliTaz.

[Download Gooseberry OS from the official site](https://gooseberryos.org/#download)

## What Is Gooseberry OS?

Gooseberry OS takes a stock Debian 13 system and builds a complete, GNOME-flavoured desktop on top of it, the way other desktop-focused distributions layer a specific workflow on a shared base. Rather than writing a new desktop environment, it packages and re-themes Cocon — originally made for SliTaz GNU/Linux — adding its own patches (a left-side dock, touchpad gestures, an overview and app grid, window snapping), a Greybird-derived theme in Gooseberry's green, and a Calamares-based installer with Secure Boot and full-disk encryption support.

The project reached its first public beta, 0.6.1, on 17 December 2026. It is maintained on GitHub under the `gooseberryos` organization, has no commercial backing, and ships a signed apt repository for updates.

## Desktop Environment

Gooseberry uses [Cocon](https://lab.slitaz.org/cocon/), by Christophe Lincoln and other SliTaz contributors (BSD license), as its only desktop. On top of the stock desktop, Gooseberry adds:

- A dock on the left edge showing running apps, rather than a bottom taskbar
- An overview (Super key or a four-finger swipe up) with window thumbnails and a desktop strip
- A searchable app grid (Super+A or swipe up again) in place of a traditional menu
- Three/four-finger touchpad gestures for switching virtual desktops
- Window snapping to the screen edges, as in GNOME (drag or Super+arrow keys)
- Light, mixed (the default) and dark modes with eight accent colours, applied to GTK 3 and GTK 4 apps, Openbox frames and the boot splash alike

## Key Features

- **Debian 13 base** — Debian's own packages, kernel and security updates underneath
- **GNOME-like flow at a third of the memory** — 223 MiB idle session versus 633 MiB for Debian's own GNOME 48 on Wayland in matched virtual machines, a 2.8× difference; the full idle system uses 505 MiB versus 984 MiB
- **Secure Boot and full-disk encryption** — a signed boot chain through Debian's shim and GRUB, and one-passphrase disk encryption in the Calamares installer
- **Signed, automatic updates** — Gooseberry's own apt repository is added by default, checked daily, with a notification when packages are available
- **Welcome tour with profiles** — the first login asks whether the computer is for development, office and study, creative work or gaming, then installs a matching app set (Git and VS Code; LibreOffice and printing; GIMP, Inkscape and Kdenlive; Steam and Vulkan drivers) in one step; profiles can be mixed or changed later
- **Compressed swap (zram)** and laptop defaults (tap-to-click, natural scrolling, brightness and volume keys) out of the box
- **No telemetry, accounts or ads** in the operating system itself
- **Dual-boot friendly packaging** — the same Gooseberry packages can be added to an existing Debian 13 install as a second desktop session, alongside the live/installer ISO

## Package Management and Updates

Gooseberry OS uses Debian's **apt** and **.deb** packages throughout; it adds no second package manager. Gooseberry's own components (desktop packages, theme, boot splash) come from a signed apt repository at `gooseberryos.org/apt`, added automatically by the installer and refreshed daily alongside Debian's own security updates. Flatpak, printing and Bluetooth tools are available as optional, switchable extras rather than being preinstalled.

## Release Model

Gooseberry OS is currently a **beta**, numbered 0.6.x, with releases built and tested as features are ready rather than on a fixed schedule. Every build is checked against an automated suite in virtual machines — 319 checks as of 0.6.1, covering Secure Boot and encrypted installs — before it is published; real-hardware reports from users are tracked separately. The project's own roadmap names translations, graphical passphrase entry for encrypted disks, and a stable 1.0 release as the next milestones.

## Who Should Use Gooseberry OS?

Gooseberry is a good fit for people who:

- Want a **GNOME-like workflow** (overview, app grid, quick settings) without GNOME's memory footprint
- Are comfortable running a **beta** and reporting back what did or didn't work on their hardware
- Want **Debian underneath** with full compatibility with Debian's packages and documentation
- Like having **Secure Boot and disk encryption** available from first boot

It is not yet the right choice for anyone who needs a long-term-support release, broad verified hardware support, or translations beyond English, since the project has not reached a stable 1.0.

## Gooseberry OS vs Other Debian-Based Distributions

| | Gooseberry OS | [antiX](/distribution/antix/) | [SpiralLinux](/distribution/spirallinux/) |
|---|---|---|---|
| Desktop | Cocon (GNOME-like) | IceWM, Fluxbox, JWM, herbstluftwm | Cinnamon, Xfce, GNOME, Plasma, MATE, Budgie, LXQt |
| Target use | GNOME-style workflow, low memory | Very low-resource, systemd-free | Choice of a standard desktop on a tuned Debian base |
| Installer | Calamares | antiX's own installer | Calamares |
| Secure Boot / encryption | Yes | No | Varies by edition |
| Release model | Beta, built as ready | Point releases | Point releases, tracks Debian |

## FAQ

### Is Gooseberry OS based on Debian?
Yes. It uses Debian 13 "trixie" packages, kernel and security updates, but it is an independent project — not made, endorsed or supported by the Debian project.

### What desktop does Gooseberry OS use?
[Cocon](https://lab.slitaz.org/cocon/), a lightweight GTK desktop originally made for SliTaz GNU/Linux, which Gooseberry packages for Debian and re-themes with its own patches, dock, overview and app grid.

### Is Gooseberry OS ready for everyday use?
It is a beta. Every build passes an automated test suite in virtual machines, including Secure Boot and encrypted installs, but the project is still gathering real-hardware reports before a stable 1.0 release.

### Does Gooseberry OS collect data?
The operating system has no telemetry and no account system. The only automatic network connections are Debian's own daily package-list refresh and NetworkManager's connectivity check.

### Can I add Gooseberry OS to an existing Debian install?
Yes. Its packages can be installed from the signed apt repository on top of an existing Debian 13 system, adding a Gooseberry session next to the current desktop rather than requiring a fresh install.
