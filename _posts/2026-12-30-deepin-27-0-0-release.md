---
layout: post
title: "deepin 27.0.0 Released With Fashion Mode and Treeland"
categories: [deepin, linux, release]
tags: [deepin, deepin-27, treeland, wayland, ai-assistant, linux-kernel, release]
description: "deepin 27.0.0 brings back the Fashion Mode taskbar, makes the Treeland desktop official, adds offline voice input, and ships Linux 6.6 and 6.18 kernels."
image: /assets/images/post-images/deepin/deepin-27-0-0-fashion-mode-release.webp
video: "https://www.youtube.com/embed/e4gp9VS6qE0"
videoTitle: "deepin 27.0.0 hands-on video tour"
---

The deepin team released deepin 27.0.0 on December 30, 2026. The new major version brings back the floating Fashion Mode taskbar and declares Treeland, the project's Wayland compositor, officially available. The AI assistant can now plan and carry out tasks across the desktop.

![deepin 27.0.0 release banner with the deepin logo, Fashion Mode and Treeland](/assets/images/post-images/deepin/deepin-27-0-0-fashion-mode-release.webp)

Your starting point decides how much work this upgrade takes. The deepin roadmap lists version 27 as a direct upgrade from deepin 25. If you run deepin 20 or 23, you need a clean install. NVIDIA users should read the known issues below before they switch to Treeland.

## What's new in deepin 27.0.0?

### Fashion Mode and the taskbar

- **Three-part floating taskbar:** widgets, app icons and the system tray each get their own section. The bar grows and shrinks with its content.
- **Groups:** you can group apps and files on the taskbar, and pin groups from the Launcher. Extra icons tuck away when space runs out.
- **Battery and clock:** the Bluetooth panel shows the charge left in supported devices such as headphones, and the clock can show seconds.

### Treeland

Treeland was still settling its protocols in [deepin 25.3.0](/deepin-25-3-0-release/). The team now calls it ready for use, with smoother work across multiple displays. Alt+Tab order is fixed, more apps and input methods work, and scrolling screenshots now work under Treeland. The release notes do not say whether it is the default session.

### AI assistant

- **Built-in browser:** it opens in the chat sidebar. An extension also links the assistant to Chrome and other Chromium browsers.
- **Memory and skills:** the assistant remembers details across chats and can save a workflow to use again. You can view, edit or clear what it remembers.
- **Sources you can check:** answers from the web include links to where they came from.

### Voice input and screenshots

- **Offline voice input:** download a local model and your audio and text stay on your device. The tool removes filler words and adds punctuation. Install Voice Input from the App Store.
- **Text and tables from screenshots:** select text in a capture, or copy a table into a spreadsheet with its rows and columns intact. Table recognition works on select platforms only.

### Updates and recovery

- **Safer downloads:** Smart Mirror Switch checks files first. If one is missing or has the wrong size, it tries another mirror.
- **Full backups at home:** you can save a full system backup to your home folder. New backup images use SHA-256.
- **Developer Mode check:** `sudo` now prompts you to verify Developer Mode, so expect this if you work in the terminal.

### Kernels and hardware

- **Two main kernels:** Linux 6.6.166 and 6.18.70. The install guide suggests 6.18 for newer hardware, such as Intel Core Ultra, and 6.6 for devices that rely on drivers outside the main kernel.
- **Preview kernel:** Linux 7.3.6 is there for testing.
- **NVIDIA:** the driver moves to the 615.71.09 series.
- **Security:** the release patches kernel flaws and many packages, including OpenSSH, Samba, FFmpeg, GnuTLS and Qt.

## Known issues in deepin 27

- With NVIDIA graphics, you can't move the taskbar in Fashion Mode under Treeland.
- A taskbar icon may turn into a gear after you close its app.
- Two background processes can crash and leave a core dump: one after you unlock the screen, one during mirror checks.

The team says these should not affect daily use.

## Can you upgrade to deepin 27?

- **From deepin 25:** the roadmap says you can upgrade directly, but the release notes and install guide give no steps. Back up first, and look for official upgrade steps before you start.
- **From deepin 20 or 23:** you can't upgrade in place. Back up `/home`, then install from the new ISO. The guide says old partitions must be formatted.

The guide recommends 8 GB of RAM, a 64 GB SSD and a 1920×1080 display. It also tells you to turn off Secure Boot before you install. Weigh that step if you rely on Secure Boot, since it protects the boot process.

## Download deepin 27.0.0

Get the ISO from the [official deepin download page](https://www.deepin.org/en/download/). Images cover AMD64, ARM64 and Loong64, plus RISC-V as a technology preview. Each has a SHA256SUMS file, so check your download before you write it to a USB drive.

If you have Intel Core Ultra or Arc graphics, or an AMD Radeon 9000 card, pick the separate Mesa 26 image. The main ISO ships an older Mesa version.

New to the project? Our [deepin distribution page](/distribution/deepin) covers the basics, and the [deepin 25 release story](/deepin-25-released/) explains the last major version.

## References

- [deepin 27.0.0 Release Note (deepin.org)](https://www.deepin.org/en/deepin-27-0-0-release/)
- [deepin 27.0.0 release notes in Chinese (deepin.org)](https://www.deepin.org/zh/deepin-27-0-0-release/)
- [deepin 27 Installation Guide (deepin.org)](https://www.deepin.org/en/deepin-27-installation/)
- [deepin OS Version Roadmap (deepin.org)](https://www.deepin.org/en/developer-community/planning/)
- [deepin 27 release report, in Chinese (ifeng.com)](https://tech.ifeng.com/c/8zH5APujFxm)
