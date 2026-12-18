---
layout: post
title: "Linux Mint 27 Released: Ubuntu 26.04 Base, Kernel 7.0"
categories: [linuxmint, ubuntu, release]
tags: [linux-mint, linux-mint-27, adrien, cinnamon, wayland, release]
description: "Linux Mint 27 'Adrien' is out with an Ubuntu 26.04 base, Linux 7.0, Cinnamon 6.8, a new installer, hibernation and new apps. Support runs to 2031."
image: /assets/images/post-images/linux-mint/linux-mint-27-release.webp
---

**The** Linux Mint team has released Linux Mint 27, codenamed "Adrien", on December 18, 2026. It is a long term support release with security updates until 2031, and it comes in Cinnamon, Xfce and MATE editions. The big changes: a new Ubuntu 26.04 base, Linux kernel 7.0, a Cinnamon desktop with full Wayland support, and a faster installer.

![Linux Mint 27 Adrien release featuring Ubuntu 26.04, Linux kernel 7.0, Cinnamon 6.8 with Wayland, and support until 2031.](/assets/images/post-images/linux-mint/linux-mint-27-release.webp)

Mint 27 is also the first release on the project's new yearly schedule. The team has dropped point releases, so version 27 is the one to install until the next major release. If you run Mint 22.x and want a newer kernel, newer hardware support and the new apps, this is the release to look at. If your current setup works well, you can wait for the first round of fixes.

## What's new in Linux Mint 27?

### Base system and installer

- **Ubuntu 26.04 base.** Mint 27 moves to the Ubuntu 26.04 LTS package base and boots from Linux 7.0. Mint plans HWE ISOs with newer kernels later.
- **Faster installer.** The Live Installer from Linux Mint Debian Edition replaces Ubiquity. Mint describes it as faster and more stable.
- **Hibernation is back.** A new Sleep Modes page in System Administration brings hibernation, hybrid sleep, and suspend-then-hibernate (the last one hibernates when the battery runs low). This matters for laptop users, since Ubuntu dropped hibernation.

### Cinnamon 6.8

- **Full Wayland support.** The Wayland session now handles 3D acceleration, HiDPI, fractional scaling, input methods and touch gestures. Early beta coverage reported that X11 remains the default session, so check the session list on the login screen if you want to try Wayland.
- **New lock screen and screensaver.** Mint rewrote both and built them into Cinnamon. They work on Wayland and X11.
- **Better multi-monitor and touch use.** You can set a wallpaper per monitor or span one across all, and touch gestures now follow your fingers.
- **Network and input.** Wi-Fi gets WPA3 and OWE support, and Fcitx5 input methods work alongside IBus.
- **Safer drives.** Cinnamon warns you more clearly when you remove drives and shows more accurate copy progress.
- **Nemo file manager.** A preview pane (press F7) shows audio, pictures and video. Folders open faster, and Interactive Search now filters the view.
- **New screenshot tool.** It captures windows with or without shadows, works across multiple monitors and lets you crop before saving.

### New apps

Mint is building more of its own tools instead of relying on GNOME apps:

- **Clockenstein** is a calendar that supports local calendars, Google Calendar and CalDAV servers such as Nextcloud. **Clocks** adds recurring alarms with custom sounds.
- **Velocitty** is a terminal with tabs, color palettes and per-session tab colors.
- **Superlight** is a system monitor for CPU, memory, GPU, network, disk, temperatures, fans and battery.
- **Unfold** is an archive manager built on 7-Zip, with RAR support.
- **Xepub** is an EPUB reader with dictionary lookup, highlights and notes.
- **Xenity** replaces Zenity, and Mint moved the software that used Zenity over to it.
- **Thingy**, the library app, now shows recent files and favorites, and lets you build custom groups.

### System administration

- Create users with an encrypted home directory and set a webcam photo as the account picture.
- Manage system-wide environment variables from the GUI.
- Track kernel series, with weekly automatic cleanup and protected kernels.
- Pause Timeshift's automatic snapshots for a while.

## Download Linux Mint 27

Mint 27 comes as 64-bit ISOs for Cinnamon, Xfce and MATE. Get them through the torrents or mirrors linked in the [official announcement](https://blog.linuxmint.com/?p=5131), or from the main mirror at [pub.linuxmint.io/stable/27](https://pub.linuxmint.io/stable/27/). The minimum requirements are 2 GB of RAM, 20 GB of disk space and a 1024×768 screen.

Check your download before you write it to a USB drive. Mint publishes [SHA-256 sums and a signed sum file](https://mirrors.edge.kernel.org/linuxmint/stable/27/sha256sum.txt), and its [verification guide](https://linuxmint.com/verify.php) explains the steps.

Mint said earlier that it plans to support upgrades from Mint 22.3. The release announcement does not cover upgrade steps, so read the [release notes](https://linuxmint.com/rel_adrien.php) and take a Timeshift snapshot before you try it. If the installer freezes on your graphics card, the release notes suggest the "Compatibility Mode" boot option, or installing the NVIDIA driver from Driver Manager afterward.

For background, see our earlier coverage of the [Linux Mint 27 beta](https://www.opensourcefeed.org/linux-mint-27-beta-release/), the [Ubuntu 26.04 LTS release](https://www.opensourcefeed.org/ubuntu-26-04-resolute-raccoon-release/) that Mint builds on, and the last 22.x update, [Linux Mint 22.2 "Zara"](https://www.opensourcefeed.org/linux-mint-22-2-zara-release/).

## References

- [Linux Mint 27 "Adrien" release announcement](https://blog.linuxmint.com/?p=5131)
- [What's new in Linux Mint 27](https://linuxmint.com/rel_adrien_whatsnew.php)
- [Linux Mint 27 release notes](https://linuxmint.com/rel_adrien.php)
- [OMG! Ubuntu: Linux Mint 27 beta](https://www.omgubuntu.co.uk/2026/11/linux-mint-27-beta-download)
