---
layout: post
title: "EndeavourOS Triton Released: COSMIC, Sway, Wayland Live ISO"
categories: [endeavour, arch, release]
tags: [endeavouros, arch-linux, triton, cosmic, sway, wayland, rolling-release, release]
description: "EndeavourOS Triton adds COSMIC and Sway, drops MATE, LXDE and i3, moves the live ISO to Plasma on Wayland, and ships Linux 7.3.11 and Mesa 26.3.3."
image: /assets/images/post-images/endeavouros/endeavouros-triton-release.webp
video: "https://www.youtube.com/embed/2x26DFJIm5w"
videoTitle: "EndeavourOS Triton hands-on video tour"
---

The EndeavourOS team released EndeavourOS Triton on December 30, 2026. The new ISO adds COSMIC and Sway as install options and removes MATE, LXDE and i3. The live session now runs KDE Plasma on Wayland.

![EndeavourOS Triton release banner with the EndeavourOS logo, COSMIC, Sway and Wayland](/assets/images/post-images/endeavouros/endeavouros-triton-release.webp)

Already run EndeavourOS? You don't need this ISO. Triton changes the live session and the installer, so a system you update often is already current. It matters most if you plan a new install, have an NVIDIA card, or want one of the desktops that changed.

## Which desktops can you install with EndeavourOS Triton?

The project's site now lists seven choices: KDE Plasma, GNOME, Xfce, Cinnamon, COSMIC, LXQt and Sway.

- **COSMIC is new:** it comes with its own login screen and a set of EndeavourOS defaults. See our [COSMIC desktop page](/desktop/cosmic) if you have not tried it.
- **Sway replaces i3:** Sway is a tiling window manager for Wayland that works much like i3. The team ships it with a ready-made setup. If you use an NVIDIA card, the installer adds the start option Sway needs.
- **MATE, LXDE and i3 are gone:** the installer no longer offers them. Systems that already run them are not affected.
- **Budgie is still out:** it was pulled in [Titan Nova](/endeavouros-titan-nova-release/). The team says its Wayland session is not mature yet, and plans to bring it back once it works well.

## Wayland and X11 changes

- **Plasma is Wayland only:** new installs no longer include the Plasma X11 session. Plasma's own login manager replaces SDDM.
- **Better scaling in the live session:** the screen should now scale by itself in virtual machines and on HiDPI displays.
- **X11 is not gone:** Xfce, Cinnamon and LXQt still use X11 by default. Each one now pulls in the Xorg packages it needs.
- **Dark and light modes:** the switch works in full on Plasma, GNOME and COSMIC, and the wallpaper changes with it.

The live session does not switch your keyboard layout for you. Set it from the panel or the Welcome app before you type a password.

## Which NVIDIA boot option should you pick?

- **Default option:** this works for all GPUs. On NVIDIA cards, it uses the open source nouveau and NVK drivers, and installs the same drivers on your system.
- **NVIDIA option:** pick this only for RTX or other Turing cards and newer. It uses NVIDIA's own drivers in the live session and on the installed system.

Your choice at boot decides which driver you end up with. The team says the new setup fixes boot problems on NVIDIA systems.

The installer also drops its option for old Intel graphics, along with the `xf86-video-intel` driver.

## Installer fixes

- **Disks:** manual partitions now align to 4K, and NVMe and MMC drives are detected as SSDs.
- **Keyboard:** your layout is now saved for the text console too. This fixes wrong key maps after an install.
- **Broadcom Wi-Fi:** the driver is now `broadcom-wl-dkms`, since Arch removed the older package.
- **Hardware check:** Hardinfo2 is in the live session, so you can inspect a PC before you install. It is not added to your system.

## Package versions on the ISO

| Package | Version |
|---|---|
| Linux kernel | 7.3.11 |
| Mesa | 26.3.3 |
| NVIDIA driver (nvidia-utils) | 620.85.02 |
| Firefox | 162.0.2 |
| Calamares | 26.12.1.6 |

## Known issues in virtual machines

These affect the Wayland live session only:

- **QEMU with SPICE:** you can't copy from the guest to the host, and drag and drop does not work.
- **VMware:** clipboard sync is not reliable, and drag and drop does not work.
- **VirtualBox:** neither clipboard sync nor drag and drop works.

## Download EndeavourOS Triton

Get the ISO from the [official EndeavourOS download page](https://endeavouros.com/download/). The file is `EndeavourOS_Triton-2026.12.28.iso` and its size is 3.69 GiB. You can use a mirror or a torrent.

Each mirror has a SHA-512 checksum and a GPG signature. Check both before you write the ISO to a USB drive.

New to the project? Our [EndeavourOS page](/distribution/endeavour) explains how it builds on Arch Linux.

## References

- [New DE and WM options and Live environment running Wayland, this is Triton (endeavouros.com)](https://endeavouros.com/news/new-de-and-wm-options-and-live-environment-running-wayland-this-is-triton/)
- [Download page (endeavouros.com)](https://endeavouros.com/download/)
- [EndeavourOS home page (endeavouros.com)](https://endeavouros.com/)
- [EndeavourOS Triton coverage (phoronix.com)](https://www.phoronix.com/news/EndeavourOS-Triton)
