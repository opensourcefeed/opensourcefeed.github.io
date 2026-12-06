---
layout: post
title: "Parrot OS 7.5 Released with Hyprland Spin and Linux 7.2"
categories: [parrot, linux, security, release]
tags: [parrot-os, parrot-7-5, hyprland, penetration-testing, linux-kernel-7-2, debian]
description: "Parrot OS 7.5 is out with a new Hyprland spin, Linux 7.2, deb822 APT sources, Zed as the default editor, and fresh Burp Suite and Metasploit builds."
image: /assets/images/post-images/parrot/parrot-os-7-5-release.webp
---

**Parrot Security** released Parrot OS 7.5 on December 5, 2026. The headline change is an official Hyprland spin, a tiling Wayland desktop built for people who live in the terminal. The release also moves to Linux 7.2, switches APT to the deb822 format, and refreshes a long list of pentesting tools.

![Parrot OS 7.5 release featuring the Hyprland desktop spin, Linux 7.2, deb822 APT sources and updated security tools.](/assets/images/post-images/parrot/parrot-os-7-5-release.webp)

Parrot 7.5 arrives about two months after 7.4. KDE Plasma stays the default desktop on the Home and Security editions, so most users will see the same desktop they have now. The Hyprland spin is optional, but it is the reason to look at this release if you prefer keyboard-driven workflows. If you already run 7.4, the upgrade takes one command. The only catch is the APT change, covered below.

## What's new in Parrot OS 7.5?

### Desktop

- **Official Hyprland spin.** It ships a custom tiling Wayland session called Cyberpunk, with Hyprland 0.57.2, Waybar 0.16.0, the Kitty terminal, the Fuzzel launcher, Neovim and the usual compilers. You can add it to an existing install with `sudo apt install parrot-desktop-hyprland`.
- **Xfce and LXQt polish.** Both get refinements to the Echo theme. Xfce also gains better HiDPI support, a redesigned top panel, updated window decorations and better wallpaper handling across several monitors.

### Under the hood

- **Linux 7.2.** The release ships kernel 7.2.11, which helps with newer hardware.
- **deb822 APT sources.** The official repository settings now live in `/etc/apt/sources.list.d/parrot.sources`. If you use a custom mirror, your old settings are saved in `parrot.list.old`, so you may need to copy them into the new file.
- **Zed replaces VSCodium.** Zed 1.30.2 is now the default code editor on both editions.
- **Neovim theme.** Neovim gets a custom Gruvbox theme.
- **Discovery app.** The welcome app now shows which software source installed each application.

### Security tools

- Burp Suite 2026.11.3
- Metasploit Framework 6.5.8
- Faraday 5.25.4
- Airgeddon 12.10
- Gobuster 3.8.2
- Nuclei 3.11.1
- Wireshark 4.4.19
- New additions: anew, Chainsaw and RustScan
- OpenVAS and GVM packages are updated to fix dependency conflicts with the PostgreSQL version in the Echo series, so vulnerability scanning should install cleanly.

### Hardware support

- **USB Wi-Fi adapters.** New kernel drivers cover the Realtek RTL8852AU, RTL8852CU and RTL8922AU chipsets. Test monitor mode and packet injection before you rely on them in an engagement, since the release coverage does not say how each chipset behaves.
- **Bluetooth.** PCIe support for the Broadcom BCM4377 family.
- **Firmware.** Updates for Intel Wi-Fi, Realtek devices, and Intel and AMD graphics.
- **Laptops.** Support for Lenovo camera switches, RedmiBook hotkeys and Dell hardware privacy controls, plus temperature and fan monitoring on supported Microsoft Surface devices.

## Who should upgrade?

If you run Parrot 7.4, upgrade. The new tool versions and the OpenVAS fix are worth having, and the kernel update helps on recent laptops. Check your APT sources afterwards if you use a custom mirror. If you want to try tiling window managers, install the Hyprland spin in a virtual machine first. Parrot is a [Debian](/debian-13-trixie-released/)-based distribution, so you keep access to the same package base as before. Pentesters who also use [Kali Linux](/kali-linux-2026-3-release/) may want to compare tool versions between the two.

## Download Parrot OS 7.5

Download the Home or Security edition from the official [Parrot Security download page](https://parrotsec.org/download/). Check the ISO hash against the published value before you write it to a USB drive.

Existing Parrot OS 7.4 users do not need to reinstall. Open a terminal and run:

```
sudo parrot-upgrade
```

## References

- [Parrot 7.5 release notes](https://parrotsec.org/blog/2026-12-05-parrot-7.5-release-notes/) (Parrot Security)
- [Security-Focused Parrot OS 7.5 Released With New Hyprland Spin](https://linuxiac.com/security-focused-parrot-os-7-5-released-with-new-hyprland-spin/) (Linuxiac)
- [Parrot OS 7.5 Security-Focused Distro Released with Hyprland Edition](https://9to5linux.com/parrot-os-7-5-security-focused-distro-released-with-hyprland-edition) (9to5Linux)
