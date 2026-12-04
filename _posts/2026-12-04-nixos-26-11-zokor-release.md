---
layout: post
title: "NixOS 26.11 Zokor Released with GNOME 51 and Nix 2.35"
categories: [nixos, linux, release]
tags: [nixos, nixos-26-11, zokor, nix, gnome-51, release]
description: "NixOS 26.11 Zokor is out with GNOME 51, Nix 2.35, GCC 16, post-quantum SSH host keys and a new firewall default. See what changes before you upgrade from 26.05."
image: /assets/images/post-images/nixos/nixos-26-11-zokor-release.webp
---

**The** NixOS team has announced NixOS 26.11 "Zokor", the second stable release of 2026 for the [declarative Linux distribution](https://www.opensourcefeed.org/distribution/nixos). The announcement went up on December 3, 2026. The release brings GNOME 51, Nix 2.35, GCC 16 and LLVM 21, and it makes OpenSSH generate post-quantum host keys by default. It also starts a clock for NixOS 26.05 users, because that release stops getting updates after December 31, 2026.

![NixOS 26.11 Zokor release banner featuring GNOME 51, Nix 2.35, GCC 16, post-quantum SSH host keys, and new security features.](/assets/images/post-images/nixos/nixos-26-11-zokor-release.webp)

If you run NixOS 26.05, plan your upgrade for this month. Check two changes first. The firewall's reverse path check is now loose by default, and Nextcloud 32 is gone, which matters if you host your own. For new installs, the release gives you current desktops, a newer toolchain and a few more security defaults.

## What's new in NixOS 26.11?

### Desktop and toolchain

- **GNOME 51 "A Coruña"** is the default GNOME version. Our [GNOME 51 release story](https://www.opensourcefeed.org/gnome-51-a-coruna-release/) covers what the desktop itself changed.
- **KDE Plasma 6.8** ships on its own graphical installer image, next to the GNOME one, according to Linuxiac and other outlets. You can still pick Cinnamon, Xfce, MATE, LXQt, Budgie or COSMIC from your configuration.
- **GCC 16 and LLVM 21** are the new compilers, which helps if you build C or C++ projects inside Nix shells.
- **Kernel:** news sites report Linux 7.3 as the default, with the live ISOs booting the Linux 6.18 LTS series. The official announcement does not name a kernel, so run `uname -r` after you upgrade to see what you have.

### Nix and the system

- **Nix 2.35** can run without its background daemon. This mode usually needs root, so it suits scripts and build machines more than daily desktop use.
- **Automatic cleanup of old Nix build logs** is now possible, based on a retention period you set.
- **PostgreSQL 18** is the default for new installs that set `system.stateVersion` to 26.11 or later. Existing systems keep their current version until you move them.
- **Nextcloud 34** is the default for the same new installs. The `nextcloud32` package is removed, and you cannot jump from 32 to 34 directly. Go through `nextcloud33` first.
- **K3s and RKE2** manage container images better, which helps small Kubernetes setups.

### Security

- **OpenSSH now generates hybrid ML-DSA-44/Ed25519 host keys by default.** The pairing keeps Ed25519 and adds a post-quantum algorithm, so your host keys stay useful if quantum attacks arrive.
- **Reverse path filtering in the firewall now defaults to "loose"** instead of strict. If you rely on strict filtering, set `networking.firewall.checkReversePath` to `"strict"` yourself. If you write nftables rules by hand outside the NixOS firewall module, apply the check there as well.
- **PHP-FPM services received hardening.**

### New modules and packages

The release adds 135 new modules and 2,276 new options, and removes 36 modules and 759 options. Package counts follow the usual pattern: 8,486 new, 23,965 updated and 3,098 removed. Notable additions include:

- `programs.brave` for a declarative Brave browser setup
- `programs.devenv` for development environments
- `xdg.directories` for managing XDG base directory variables
- `services.openbao-agent` for secrets handling with OpenBao
- `services.portmaster`, `services.atlantis` and `services.ghostfolio` for self-hosted tools

Intel Mac users should note that Nixpkgs 26.05 was the last release to support x86_64-darwin.

## Download NixOS 26.11

Get the ISO images from the [official NixOS download page](https://nixos.org/download). Reports mention GNOME, KDE Plasma and minimal images.

To upgrade an existing system, follow the [NixOS upgrade instructions](https://nixos.org/manual/nixos/stable/#sec-upgrading). Point your channel or flake input at the 26.11 branch, then rebuild. Leave `system.stateVersion` alone when you do this. It tracks the release you first installed, not the one you run.

NixOS 26.11 gets bugfixes and security updates until June 30, 2027. One more date to note: `nixexprs.tar.xz` goes away with Nixpkgs 27.05 after December 31, 2027, so switch pinned URLs to `nixexprs.tar.zst` when you next touch them.

## References

- [NixOS 26.11 "Zokor" announcement](https://nixos.org/blog/announcements/2026/nixos-2611/)
- [NixOS 26.11 release notes](https://nixos.org/manual/nixos/stable/release-notes#sec-release-26.11)
- [Linuxiac: NixOS 26.11 released with GNOME 51, KDE Plasma 6.8](https://linuxiac.com/?p=224009)
- [Command Linux: NixOS 26.11 "Zokor" coverage](https://commandlinux.com/?p=14889)
- [Linux Compatible: NixOS 26.11 ships with Linux 7.3, GCC 16 and post-quantum SSH keys](https://www.linuxcompatible.org/story/nixos-2611-zokor-ships-with-linux-73-gcc-16-and-postquantum-ssh-keys/)
