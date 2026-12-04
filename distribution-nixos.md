---
layout: distribution
uid: nixos
title: 'NixOS'
tagline: Declarative, reproducible Linux distribution
Category: Distribution
type : Linux
permalink: /distribution/nixos
logo: nixos-logo.png
image: /assets/images/preview/nixos-preview.webp
preview: nixos-preview.webp
preview_caption: NixOS desktop with declarative configuration in a terminal
home_page: https://nixos.org
desktops: [gnome, plasma, xfce, cinnamon, mate, cosmic, lxqt, budgie, pantheon, enlightenment]
base : [independent]
description : "NixOS guide: a declarative Linux distro with atomic upgrades, rollbacks, Nix flakes and 120,000+ packages. Install options, release cycle and FAQ."
releases:
  NixOS 26.11 Zokor: /nixos-26-11-zokor-release/
  NixOS 25.11: https://nixos.org/blog/announcements/2025/nixos-2511
last_modified_at: 2026-12-04
seo:
  type: SoftwareApplication
  lastUpdate: 2026-12-04
faq:
  "Is NixOS good for beginners?": "Usually not as a first Linux system. You need to learn the Nix language and the declarative model before you can change much, and many guides for other distributions do not apply. If you are new to Linux, start with Ubuntu, Fedora or Linux Mint, then try NixOS in a virtual machine once you are comfortable with the command line."
  "Can I use NixOS as a daily driver desktop?": "Yes. The graphical installer sets up GNOME or KDE Plasma, and other desktops are one configuration option away. Many developers run it daily because the whole desktop, including installed apps and system services, lives in configuration files they can back up and reuse."
  "What is the difference between NixOS stable and nixos-unstable?": "A stable release is branched from Nixpkgs twice a year and then receives only security and bug fixes for about seven months. nixos-unstable follows the main Nixpkgs branch, so it gets new package versions as soon as they pass automated tests. Unstable is newer but sees more breaking changes."
  "How do I roll back a broken NixOS update?": "Pick an earlier generation from the boot menu, or run sudo nixos-rebuild switch --rollback on a running system. Old generations stay available until you delete them with garbage collection."
  "Can I use Nix without installing NixOS?": "Yes. The Nix package manager installs on most Linux distributions and on macOS. This lets you try Nix packages, development shells and Home Manager without replacing your current operating system."
---

**NixOS** is an independent Linux distribution built on the Nix package manager. Instead of changing the system step by step with package commands and edited config files, you describe the whole machine (packages, services, users, desktop and boot settings) in a configuration file written in the Nix language. NixOS then builds that system for you. The same file produces the same system on another machine, which is why NixOS is popular for reproducible workstations and servers.

## How Declarative Configuration Works

The heart of a NixOS install is `/etc/nixos/configuration.nix`. A minimal desktop setup looks like this:

```nix
{ config, pkgs, ... }:
{
  services.desktopManager.gnome.enable = true;
  services.openssh.enable = true;
  users.users.alice = {
    isNormalUser = true;
    extraGroups = [ "wheel" ];
  };
  environment.systemPackages = with pkgs; [ git firefox ];
}
```

Running `sudo nixos-rebuild switch` applies the file. To remove a package or a service, delete it from the file and rebuild. Nothing is left behind, because NixOS does not edit the running system in place.

Many users manage their configuration with **Nix flakes**, which pin the exact Nixpkgs revision in a lock file, so a rebuild months later gives the same result. Flakes are widely used in the community but are still marked experimental in upstream Nix and must be enabled first.

## Atomic Upgrades and Rollbacks

Every rebuild creates a new **generation** of the system. Packages live in separate paths inside the Nix store (`/nix/store`), so an upgrade never overwrites the files the running system uses. If a build fails, your current system is untouched. If an update builds but misbehaves, you can boot an older generation from the boot menu or switch back with `nixos-rebuild switch --rollback`.

The same isolation lets different versions of a library or application coexist without conflicts, and lets ordinary users install software into their own profile without root access.

## How to Install NixOS

The [NixOS download page](https://nixos.org/download) offers two kinds of installer images:

- **Graphical ISO** with GNOME or KDE Plasma. It boots into a live desktop and uses the Calamares installer, which writes a starting `configuration.nix` for you. This is the easiest path for desktop users.
- **Minimal ISO** without a desktop. You partition disks, run `nixos-generate-config` and then `nixos-install` by hand, following the [NixOS manual](https://nixos.org/manual/nixos/stable/). This suits servers and users who want full control from the start.

Both the graphical and minimal images are built for 64-bit x86 (x86_64) and 64-bit ARM (aarch64) machines.

A virtual machine is a good place for a first try. You can experiment with the configuration file, break things on purpose and practise rollbacks before installing on real hardware.

## Desktop Environment Choices

NixOS has no single default desktop. The graphical installer offers [GNOME](/desktop/gnome) and [KDE Plasma](/desktop/plasma), and switching or adding a desktop later is a matter of enabling a different module and rebuilding. Other supported desktops include [Xfce](/desktop/xfce), [Cinnamon](/desktop/cinnamon), [MATE](/desktop/mate), [LXQt](/desktop/lxqt), [Budgie](/desktop/budgie), [Pantheon](/desktop/pantheon) and [Enlightenment](/desktop/enlightenment). Window managers such as Sway, Hyprland and i3 are also available.

[COSMIC](/desktop/cosmic), the Rust-based desktop from System76, is available as well. NixOS 26.11 packages COSMIC 1.11, and you enable it with `services.desktopManager.cosmic.enable = true`.

## NixOS Release Cycle: Stable vs nixos-unstable

NixOS publishes two stable releases a year, numbered by year and month: YY.05 in May and YY.11 in November, though the announcement can slip a few days into the following month. Each stable release gets security and bug fixes for about seven months, so consecutive releases overlap by roughly one month to give users time to upgrade.

The current stable release is [NixOS 26.11 "Zokor"](/nixos-26-11-zokor-release/), supported until June 30, 2027. Users still on NixOS 26.05 lose updates after December 31, 2026.

Users who want the newest software can follow the rolling `nixos-unstable` channel instead. Switching between stable and unstable only changes which Nixpkgs branch your system tracks, and a rollback is always available if an update goes wrong.

## Software Availability

The [Nixpkgs repository](https://github.com/NixOS/nixpkgs) is one of the largest package collections of any Linux distribution, with more than 120,000 packaged projects according to [Repology](https://repology.org/repository/nix_unstable). Proprietary software such as Steam, Nvidia drivers and Visual Studio Code is packaged too. It stays disabled until you set `nixpkgs.config.allowUnfree = true`.

Flatpak is also supported for desktop apps that are not in Nixpkgs. Prebuilt binaries made for other distributions often fail to run as-is, because NixOS does not use the standard `/usr/lib` layout. Tools such as `nix-ld` or `steam-run` work around this.

## How NixOS Compares to Other Distributions

- **Versus traditional distributions** such as [Debian](/distribution/debian), [Fedora](/distribution/fedora) or [Arch Linux](/distribution/arch): those change the system in place with a package manager, and configuration lives in many separate files. NixOS keeps the full system definition in one place and can rebuild or revert it as a whole.
- **Versus image-based atomic distributions** such as Fedora Silverblue or [Bazzite](/distribution/bazzite): both offer rollbacks, but atomic Fedora variants ship a prebuilt read-only image that you layer apps on top of. NixOS builds the system from your own configuration, which gives more control at the cost of more learning.
- **Versus Guix System**: GNU Guix uses the same functional package model but configures the system in Scheme and ships only free software by default. NixOS has a larger package set and community.

## Getting Started and Learning Resources

The main hurdle is the Nix language and the declarative mindset. Good starting points:

- The official [NixOS manual](https://nixos.org/manual/nixos/stable/) covers installation and every configuration option.
- [NixOS Search](https://search.nixos.org/) finds packages and configuration options by name.
- The [NixOS Discourse forum](https://discourse.nixos.org/) is active and friendly to newcomers.
- [Home Manager](https://github.com/nix-community/home-manager) applies the same declarative approach to your user account, managing dotfiles and per-user packages. It is a natural next step once the system configuration feels familiar.

If you are not ready to switch, install the Nix package manager on your current Linux distribution or Mac first. It is a low-risk way to learn Nix before moving to NixOS itself.
