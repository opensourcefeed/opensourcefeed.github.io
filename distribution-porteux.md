---
layout: distribution
uid: porteux
title: 'PorteuX Linux'
Category: Distribution
permalink: /distribution/porteux
logo: porteux.png
preview: porteux.jpg
preview_caption: Image courtesy - DistroWatch
home_page: https://github.com/porteux
desktops: [cinnamon, cosmic, gnome, plasma, lxde, lxqt, mate, xfce]
type: Linux
base: [slackware]
tagline: Fast, portable and modular Slackware-based Linux
image: /assets/images/preview/porteux.jpg

description: PorteuX is a fast, modular Slackware-based Linux distro that runs from USB or RAM. Choose from eight desktops, add apps as modules, and see what's new in 3.0.

faq:
  "What is PorteuX?": "PorteuX is a free Linux distribution based on Slackware current. It is built to be small, fast, portable and modular, and it is inspired by Slax and Porteus. You can run it from a USB drive or SSD, or load it fully into RAM."
  "Is PorteuX a Slackware-based distro?": "Yes. The project describes it as based on 64-bit Slackware current, the rolling development branch, so it gets newer packages than a Slackware point release."
  "What desktops does PorteuX offer?": "Eight: Cinnamon, COSMIC, GNOME, KDE Plasma, LXDE, LXQt, MATE and Xfce. Each one is a separate ISO, and the desktop lives in its own module."
  "Can I run PorteuX from RAM?": "Yes. Choose the Copy To RAM boot entry, or use the copy2ram cheatcode. The project says this needs at least 1.5 GB of RAM, and boot takes longer because the system is copied first."
  "How do I save my changes in PorteuX?": "Use the changes= cheatcode to point to a device, file or folder. The ISOs default to `changes=EXIT:`, which holds changes in RAM and writes them out at shutdown. The Always Fresh boot entry ignores saved changes and starts from the defaults."
  "How do I install software on PorteuX?": "Use the built-in App Store, which has browsers, Steam, VirtualBox, Wine, NVIDIA drivers and more. You can also turn a Slackware package into a module with getpkg, use Flatpak, or run an AppImage."
  "What are the minimum requirements for PorteuX?": "A 64-bit CPU with SSE4.2 support. The project lists no general RAM minimum, but copy2ram mode needs 1.5 GB or more. The ISOs are about 600 MB."
  "Should I use Rufus or Etcher to make a PorteuX USB?": "No. The README warns that they leave the device read-only. Copy the ISO contents to the drive and run the PorteuX boot installer script for Linux or Windows instead."
  "What is new in PorteuX 3.0?": "PorteuX 3.0 uses Linux 7.4, starts Xfce in a Wayland session by default, adds a graphical installer, and replaces syslinux with GRUB. See the full release story linked on this page."

seo:
  type: OperatingSystem
  name: PorteuX

releases:
  PorteuX 3.0: /porteux-3-0-release/
  PorteuX 2.4: /porteux-2-4-released/
  PorteuX 2.2 : "/porteux-2-2-release/"
  PorteuX 2.1 : "/porteux-2-1-lightweight-linux-release/"
  PorteuX 2.0 : "https://github.com/porteux/porteux/releases/tag/v2.0"
---

**PorteuX** is a free, Slackware-based Linux distribution built to be small, fast and portable. It boots from a USB drive or SSD, can run entirely from RAM, and builds the whole system from read-only modules you can add or remove in seconds. It follows [Slackware](/distribution/slackware-based/) current, so you get recent kernels and desktops, and it is inspired by [Slax](/distribution/slax) and [Porteus](/distribution/porteus).

The latest version, [PorteuX 3.0](/porteux-3-0-release/), ships Linux 7.4, starts Xfce in a Wayland session by default, and adds a graphical installer.

## How the PorteuX module system works

PorteuX is not one big installed image. The system is a stack of compressed, read-only `.xzm` modules:

- **000-kernel:** the Linux kernel.
- **001-core:** the base system.
- **002-gui:** the graphics stack and shared desktop pieces.
- **002-xtra:** extra shared tools.
- **003-desktopEnvironment:** the desktop itself.

Because the desktop is one module, the project can offer the same base in eight flavors. Updating means swapping a module file, and so does rolling back. To add software, double-click a module or run `activate <module>`. Modules in `porteux/modules` load at boot, and optional ones in `porteux/optional` load on request with the `load=` cheatcode. Cheatcodes are the boot options PorteuX uses to control behavior.

## Run from USB, SSD or RAM

PorteuX is built for portable use. You copy the ISO contents to a drive, run the boot-maker script, and boot any compatible PC.

- **Normal live boot:** the system stays on the drive and loads modules as needed.
- **Copy To RAM:** the whole system loads into memory. Boot is slower, but apps run fast and you can remove the USB stick. The project says this needs at least 1.5 GB of RAM, and you can pick which modules go to RAM with `rammod=`.
- **Always Fresh:** a boot entry that ignores saved changes and starts from clean defaults.

## Keeping your changes

The ISOs default to `changes=EXIT:`, which holds changes in RAM and writes them out at shutdown. For more control, the `changes=` cheatcode saves to a device, file or folder, such as a `.dat` container. The `dump-session` script can move changes from RAM to storage during a session, and `changes-ro` freezes what you have saved. So the same stick can work as a throwaway live system, a persistent daily driver, or a locked-down read-only setup.

## Eight desktop editions

Each edition ships light apps for its desktop. No web browser is preinstalled; you add one from the App Store.

- **[Xfce](/desktop/xfce):** the 3.0 default session is Wayland, using the project's own `xfwm-wayland` compositor.
- **[KDE Plasma](/desktop/plasma):** a full-featured desktop. In 3.0, the SDDM login screen runs on Wayland.
- **[GNOME](/desktop/gnome):** a modern, touch-friendly desktop.
- **[Cinnamon](/desktop/cinnamon):** a traditional desktop layout.
- **[COSMIC](/desktop/cosmic):** the Rust-based desktop from System76, added in PorteuX 2.4.
- **[MATE](/desktop/mate):** a classic GNOME 2-style desktop.
- **[LXQt](/desktop/lxqt) and [LXDE](/desktop/lxde):** the lightest options for older hardware.

## Installing PorteuX

PorteuX has no traditional installer in the live ISO. The project's setup works like this:

1. Download the ISO for your desktop from the [GitHub releases page](https://github.com/porteux/porteux/releases/latest) or the [slackware.uk mirror](https://slackware.uk/porteux/).
2. Copy the ISO contents to your USB drive or SSD. Do not write the ISO with Rufus or Etcher, because the README says they leave the device read-only.
3. Run `porteux-installer-for-linux.run` or `porteux-installer-for-windows.exe` from the `boot` folder to make the drive bootable.
4. Boot from it and pick a mode: normal, Copy To RAM, or Always Fresh.

PorteuX 3.0 also has a graphical installer that can download the latest ISO and write it to a drive. It runs on Linux only for now. Boot files now live in `/boot/porteux`, and GRUB replaces syslinux. The live ISO has default accounts listed in the README, so change the passwords if you keep a persistent setup.

## Installing software

- **App Store:** browsers, Steam, VirtualBox, Wine, office suites, NVIDIA drivers and a lightweight multilib set.
- **getpkg:** turns a Slackware package into an `.xzm` module (`getpkg -m <package>`). In 3.0 it also picks the fastest Slackware mirror.
- **Flatpak and AppImage:** Flatpak is available by default, and the project recommends AppImage for apps outside the App Store.

If you use an NVIDIA GPU, install the proprietary driver from the App Store. Intel and AMD graphics work out of the box.

## What's new in PorteuX 3.0

Read our [PorteuX 3.0 release story](/porteux-3-0-release/) for the full list. The main points:

- Linux 7.4, built with Clang using full LTO and AutoFDO.
- Xfce on Wayland by default through `xfwm-wayland`.
- A graphical installer and GRUB in place of syslinux.
- Updated desktops, including GNOME 51.2, KDE Plasma 6.8.4 and COSMIC 1.12.0.

The project reports that its 31-test benchmark run beat CachyOS by 16% and Ubuntu by 10% on average. These numbers come from the developer, so test on your own hardware. The [benchmark page](https://github.com/porteux/porteux/wiki/Benchmarks) has the details.

## PorteuX compared with similar projects

- **Porteus and Slax:** PorteuX takes the live, modular idea from both. Read our pages on [Porteus](/distribution/porteus) and [Slax](/distribution/slax) to compare them.
- **Other Slackware-based distros:** [Salix](/distribution/salix) and [Slackel](/distribution/slackel) are other Slackware-derived systems. PorteuX focuses on portable, modular, RAM-friendly use. Browse the [full list of Slackware-based distributions](/distribution/slackware-based/).
- **Speed-focused distros:** [CachyOS](/distribution/cachyos) is tuned for speed on Arch. PorteuX gets its speed from compiler optimizations, small modules and RAM mode.

## Who is PorteuX for?

- **Technicians:** a rescue and repair toolkit that boots from a pocket-sized drive.
- **Privacy-minded users:** the Always Fresh mode starts clean every time, and the project says PorteuX has no ads, pop-ups or telemetry.
- **Owners of older PCs:** a small ISO, SSE4.2 support and light desktops like LXQt.
- **Tinkerers:** change the desktop by swapping one module and test new setups without touching a hard drive.
- **People who want a fresh Slackware current system** without managing it by hand.

The project is free under the GPL, and the core team publishes a new release about every two months, according to the project wiki. Source code and downloads are on [GitHub](https://github.com/porteux/porteux).

<!-- VERIFY: GPL version (LICENSE file not read); whether a stable Slackware 15.0 branch still exists - README only describes Slackware current. -->
