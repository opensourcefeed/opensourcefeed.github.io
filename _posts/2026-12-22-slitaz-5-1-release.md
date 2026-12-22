---
layout: post
title: "SliTaz 5.1 Released: First Stable Version in 14 Years"
categories: [slitaz, linux, release]
tags: [slitaz, slitaz-5-1, stable-release, lightweight-linux, cocon, spk]
description: "SliTaz 5.1 is the first stable release since 2012. It brings the Cocon desktop, spk, Linux 6.12 LTS, 64-bit ISOs and a new core-3in1 image for old PCs."
image: /assets/images/post-images/slitaz/slitaz-5-1-stable-release.webp
---

SliTaz 5.1 is out as a stable release, dated 22 December 2026. It is the first stable version since SliTaz 4.0 in April 2012, and the first to cover both 32-bit (i486) and 64-bit (x86_64) PCs. [SliTaz](/distribution/slitaz) is a tiny, independent Linux system that runs from RAM, and its main desktop ISO is still under 90 MB.

![SliTaz 5.1 released: SliTaz spider logo and the main new features](/assets/images/post-images/slitaz/slitaz-5-1-stable-release.webp)

The word "stable" matters here. Version 5.1 has its own package repository, and it only gets bug fixes and security updates. New work goes into a separate branch called Cooking. If you want to set up an old laptop and leave it alone, you now have a branch made for that.

## What's new in SliTaz 5.1?

If you are coming from 4.0, almost all of the system has changed. We covered the main parts in our [SliTaz 5.1-RC1 story](/slitaz-5-1-rc1-release/). In short:

- **Cocon desktop:** a set of small GTK3 tools on the Openbox window manager, with a panel, dock, file manager and media player.
- **spk package manager:** it takes over from tazpkg and can undo an upgrade that went wrong. The `tazpkg` command still works.
- **tazinst installer:** it can install to a whole disk, to partitions you made or to a USB stick.
- **Rescue tools:** reprise finds and repairs faults in a broken system. besace puts several SliTaz ISOs on one USB stick.

### Changes since the release candidate

- **One ISO for mixed hardware.** The new core-3in1 image holds three systems: the full desktop, a minimal graphical system and a text console. The boot menu picks the largest one your RAM can hold.
- **Newer kernel.** Linux 6.12.123 LTS replaces 6.12.120. It works better with Asus laptops and Realtek RTL8723BS Wi-Fi.
- **Safer boot and network setup.** The Trame 1.4 settings tool can check and repair the EFI partition. Network names written in other alphabets, or with accented characters, now display correctly in its Wi-Fi list.
- **Browser fix.** Toile 1.6, the light default browser, has a fix for its history.
- **Text installer on all desktop ISOs.** You can install even if the graphical tool is not an option.
- **More languages.** Two Simplified Chinese ISOs join the Korean one, all for 64-bit PCs. The core and firefox ISOs add Portuguese and Turkish locales, though the Cocon desktop itself still shows in English for Portuguese users.

## Should you install or upgrade?

- **On 5.1-RC1 or a Cooking ISO:** you do not need to reinstall. Run `spk-up`, and it will ask once if you want to move to stable. You can also switch by hand with `spk-mirror --release=5.1`.
- **On SliTaz 4.0:** the project advises a fresh install that keeps your `/home` folder. Back up your files first.
- **New to SliTaz:** try the live system from a USB stick before you install it.

Check these limits first:

- There is no OpenGL hardware acceleration, so it is a poor fit for 3D games.
- Toile still fails on several large sites. If you depend on them, choose the firefox ISO.
- Keep the kernel as it is while running live, since updating it there breaks drivers. After a kernel update on an installed system, restart straight away.

## Download SliTaz 5.1

Get the ISO from the [official SliTaz download page](https://www.slitaz.org/en/get/). These are the main choices:

| ISO | Best for | 64-bit size / minimum RAM | 32-bit size / minimum RAM |
|---|---|---|---|
| core | Most users | 88.7 MB / 512 MB | 62.3 MB / 384 MB |
| firefox | Modern websites | 180.3 MB / 1 GB | 150.3 MB / 1 GB |
| core-3in1 | One stick for many PCs | 89.7 MB / 192 MB | 48.4 MB / 128 MB |
| base | Text mode and servers | 31.5 MB / 192 MB | 20.3 MB / 128 MB |
| core-retro | Very old PCs, Linux 3.16 | not offered | 47.3 MB / 384 MB |

The 64-bit ISOs boot on BIOS and UEFI PCs. The 32-bit ones need BIOS or a legacy boot mode. On 32-bit PCs, Firefox also needs a CPU with SSE2.

Each ISO has an MD5 file. Check your download with `md5sum -c` before you write it to a USB stick. MD5 will catch a bad download, but it is not strong proof against tampering, and we found no SHA-256 sums on the pages we checked.

If the live system asks for a login, use `tux` / `tux` or `root` / `root`. Change both passwords before you put it on a shared network.

## References

- [SliTaz 5.1 announcement](https://www.slitaz.org/en/news/slitaz-5.1.php)
- [SliTaz 5.1 release notes](https://doc.slitaz.org/releases/5.1/relnotes.en.html)
- [SliTaz download page](https://www.slitaz.org/en/get/)
