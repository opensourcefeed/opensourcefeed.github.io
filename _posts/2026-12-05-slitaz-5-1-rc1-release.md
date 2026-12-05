---
layout: post
title: "SliTaz 5.1-RC1 Released with Cocon Desktop and spk"
categories: [slitaz, linux, release]
tags: [slitaz, slitaz-5-1, release-candidate, lightweight-linux, cocon, spk]
description: "SliTaz 5.1-RC1 is out for testing. It adds the Cocon desktop, spk with rollback, Linux 6.12 LTS and a 62 MB core ISO for old PCs."
image: /assets/images/post-images/slitaz/slitaz-5-1-rc1-release.webp
---

**The** [SliTaz](/distribution/slitaz) project has published SliTaz 5.1-RC1, the first release candidate of its next stable version. The project says only breaking bugs will get fixes from here, so the final 5.1 should look much like this build. The big changes are a new desktop called Cocon, a new package manager called spk with an upgrade rollback command, and Linux 6.12 LTS.

![SliTaz 5.1-RC1 live desktop showing the new Cocon panel and apps](/assets/images/post-images/slitaz/slitaz-5-1-rc1-release.webp)

SliTaz is a small Linux distribution built for old and low-memory machines, and it has been slow to ship stable releases. The last stable version, 4.0, came out in [April 2012](https://www.slitaz.org/bs/news/2012.php). The project has since been rebuilding every package from scratch to bring back a Stable plus Cooking model, and this candidate comes out of that work. If you run SliTaz on a spare laptop, a USB stick or a rescue disk, this is the build to test now. If you need a stable system today, wait for the final release.

## What's new in SliTaz 5.1-RC1?

### Desktop and apps

- **LXTaz is now Cocon.** The desktop has its own panel, session and apps, and the old [LXDE](https://www.opensourcefeed.org/desktop/lxde) panel and session are gone. Apps include a media player, text editor, image viewer, screen lock, preferences and a remote SSH tool.
- **New browser engine.** Toile moves from 1.2 to 1.5 and its Soie engine from 0.1.3 to 0.1.11. Firefox ESR is also available, at 153.7 on 64-bit and 140.17 on 32-bit.

### Packages and updates

- **spk replaces tazpkg.** The old tazpkg command still works as a wrapper, so existing habits and scripts keep running.
- **Rollback.** `spk rollback` lets you undo a package upgrade that went wrong, which matters most on machines you rarely touch.

### Under the hood

- **Linux 6.12.120 LTS**, with OpenSSL 3.5.9 and curl 8.23 among the security updates. The older 3.16 kernel stays only for the core-retro ISO, aimed at very old 32-bit hardware.
- **Smaller, tighter live system.** The ISOs now use zstd compression, and the live system uses zram swap, which helps on low-RAM machines.
- **Languages.** There is a new Korean ISO with Firefox, better Chinese input and new Turkish translations.
- **Bug fixes.** About forty reported bugs are fixed.

### Known issues

- No OpenGL hardware acceleration (GLX) with this Xorg server.
- Do not upgrade the kernel from a live session. On an installed system, reboot right after a kernel upgrade.
- A full install needs partitions that already exist, so create them first with a tool such as GParted.

## Download SliTaz 5.1-RC1

Get the ISOs from the [official SliTaz download page](https://www.slitaz.org/en/get/). Each ISO has a matching MD5 file, so check your download with `md5sum -c` before you write it to a USB stick.

| ISO | 64-bit (x86_64) | 32-bit (i486) |
|---|---|---|
| base | 32 MB | 21 MB |
| core | 89 MB | 62 MB |
| firefox | 181 MB | 150 MB |
| core-retro | not offered | 47 MB |

The project lists minimum RAM for booting as 128 to 192 MB for base, 384 to 512 MB for core and 1 GB for the firefox ISO. For comfortable use with a browser open, plan on more.

A few practical notes:

- The default live logins are `tux` / `tux` and `root` / `root`, so change them before you put a live system on a network.
- Upgrading from 4.0? The release notes recommend a fresh install from a 5.1 ISO and keeping your `/home` folder.
- Report bugs through the SliTaz bug tracker or forum, since the project describes this build as a call for testers.

If you want other small distributions to compare, see our coverage of [Tiny Core Linux 17](https://www.opensourcefeed.org/tiny-core-linux-17-release/).

## References

- [SliTaz news, December 2026](https://www.slitaz.org/en/news/december-2026.php)
- [SliTaz 5.1 release notes](https://doc.slitaz.org/releases/5.1/relnotes.en.html)
- [SliTaz download page](https://www.slitaz.org/en/get/)
- [SliTaz home page](https://www.slitaz.org/en)
- [SliTaz news archive, 2012](https://www.slitaz.org/bs/news/2012.php)
