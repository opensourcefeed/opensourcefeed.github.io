---
layout: post
title: "Kali Linux 2026.4 Released with GNOME 51 and New Tools"
categories: [kali, linux, release]
tags: [kali-linux, kali-linux-2026-4, gnome-51, nethunter, raspberry-pi, penetration-testing]
description: "Kali Linux 2026.4 is out with GNOME 51, kernel 7.2.15, five new tools, 148 package updates, and new NetHunter kernels for more Android phones."
image: /assets/images/post-images/kali/kali-linux-2026-4-release-gnome-51.webp
---

**Kali Linux 2026.4** is out, announced on December 24 as the last Kali release of 2026. It brings GNOME 51, moves the kernel to 7.2.15, adds five tools, and updates 148 packages, including security fixes that arrived through Debian.

![Kali Linux 2026.4 release with GNOME 51, kernel 7.2 and five new tools](/assets/images/post-images/kali/kali-linux-2026-4-release-gnome-51.webp)

Upgrade if you have not updated in a while, since the security fixes apply to every desktop. GNOME users see the biggest visible change. If you rely on a Raspberry Pi or an external Wi-Fi driver, test it after the upgrade, because both the kernel and those drivers moved.

## What's new in Kali Linux 2026.4

### GNOME 51 desktop

These changes apply to the GNOME edition. Xfce remains Kali's default desktop.

- **New apps menu:** categories and subcategories in the top panel now have icons, so you can find a tool faster.
- **Smoother performance:** animations hold up better under load.
- **Screenshots from the keyboard:** you can adjust the capture area without a mouse, which helps when collecting evidence for a report.
- **Network settings:** you can now set DNS search domains, handy on internal engagements.
- **Remote Desktop:** adds smart card redirection and Kerberos login.
- **WEP removed:** GNOME's network settings no longer support the old WEP standard. If your lab has a WEP network, don't expect to join it from there.

See the [GNOME 51 release notes](https://release.gnome.org/51/) for the rest.

### Security updates and kernel

Kali lists fresh packages for Ruby, libseccomp, xrdp, LightDM, Node.js, OpenJDK, PHP 8.4, Rails, Nginx, and the kernel. Kali is based on Debian testing, so a fix reaches Kali only after it lands there and passes automated tests.

The announced kernel is 7.2.15, up from 7.1.5. Kali's [package tracker](https://pkg.kali.org/pkg/linux) shows that 7.3.7 moved into kali-rolling on December 21, so a fully updated system may report a newer version.

On Raspberry Pi, the kernel moves from 6.12.34 to 6.12.119. The Nexmon Broadcom and Realtek RTL88xxAU drivers were updated with it, and the Kali team asks users to report any breakage.

### Five new tools

The new tools are in the Kali repositories, ready to install with `apt`.

| Tool | What it does |
|---|---|
| cryptolyzer | Checks cryptographic protocols and their settings |
| koi | Handles multiple reverse shell sessions |
| rekono | Automates attack surface discovery |
| scrappy | Builds targeted wordlists from PDF documents |
| zeditor | Fast code editor with multiplayer editing |

For example:

```console
$ sudo apt update && sudo apt -y install python3-cryptolyzer koi
```

### Kali NetHunter

- **Round screens:** all NetHunter apps now fit round smartwatch displays, and you can install and update them on the TicWatch Pro 3 from the [NetHunter store](https://store.nethunter.com/).
- **App fixes:** the Wardriving and EvilTwin features got fixes and improvements.
- **Built-in Wi-Fi injection:** community members added it for the Nothing Phone 3 and the Exynos Samsung Galaxy A13. The Nothing Phone 3 method works with one firmware build only, and the A13 method means patching your own stock firmware. Read the instructions and keep a backup first.
- **More device kernels:** additions include the Pixel 4a 5G, Moto G 5G (2024), Nothing Phone 3, OnePlus 9 and 9 Pro, Poco X3 Pro, and several Realme and Samsung phones. Check the [kernel list](https://nethunter.kali.org/kernels.html) for your exact model and Android version.

## How to upgrade to Kali Linux 2026.4

First, make sure your package sources point to kali-rolling:

```console
$ sudo tee /etc/apt/sources.list.d/kali.sources << 'EOF'
Types: deb
URIs: http://http.kali.org/kali/
Suites: kali-rolling
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/kali-archive-keyring.gpg
EOF
```

If you already have an older `/etc/apt/sources.list` entry for Kali, remove it to avoid duplicate source warnings. Then upgrade and check the version:

```console
$ sudo apt update && sudo apt -y full-upgrade
$ grep VERSION /etc/os-release
$ [ -f /var/run/reboot-required ] && sudo reboot -f
```

You should see `VERSION_ID="2026.4"`. The announcement also suggests `cp -vrbi /etc/skel/. ~/` to pull in the new default settings. It touches files in your home folder, asks before overwriting, and keeps backups.

## Download Kali Linux 2026.4

Get fresh images from the [official Kali download page](https://www.kali.org/get-kali/), and compare the SHA256 checksum listed there with your file. Weekly builds are available too, but they skip the testing that release images get.

For the previous round of changes, read our [Kali Linux 2026.3 coverage](/kali-linux-2026-3-release/), or see every version on our [Kali Linux page](/distribution/kali). If you want to compare another security distribution, see [Parrot OS 7.5](/parrot-os-7-5-release/).

## References

- [Kali Linux 2026.4 Release (Security Updates & GNOME 51)](https://www.kali.org/blog/kali-linux-2026.4-release/), Kali Linux Blog
- [GNOME 51 release notes](https://release.gnome.org/51/)
- [Kali package tracker: linux](https://pkg.kali.org/pkg/linux)
