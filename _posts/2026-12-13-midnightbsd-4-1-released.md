---
layout: post
title: "MidnightBSD 4.1 Released: OpenSSL 3.5, Workspace Desktop"
categories: [midnight, bsd, release]
tags: [midnightbsd, midnightbsd-4-1, bsd, release, openssl, desktop]
description: "MidnightBSD 4.1 is out with OpenSSL 3.5, a new Workspace desktop default, the experimental prowld service manager, and age verification tools."
image: /assets/images/post-images/midnightbsd/midnightbsd-4-1-release.webp
---

**The** MidnightBSD project released MidnightBSD 4.1 on December 12, 2026. The update, for amd64 and i386, moves the base system to OpenSSL 3.x, makes a new Workspace desktop the default choice at first boot, and adds an experimental service manager called prowld. It also carries the age verification tools that first appeared in the 4.0.4 update.

![MidnightBSD 4.1 released](/assets/images/post-images/midnightbsd/midnightbsd-4-1-release.webp)

If you run MidnightBSD 4.0, plan this upgrade with care. The jump from OpenSSL 1.1.1 to 3.5 means you must rebuild software that links against the old library, and you must rebuild every kernel module, including those from mports, because the socket structure changed. New users get an easier start: the installer now offers seven desktop choices. MidnightBSD sits beside other desktop-friendly BSDs such as [FreeBSD 15.1](https://www.opensourcefeed.org/freebsd-15-1-released/) and [GhostBSD 26.1](https://www.opensourcefeed.org/ghostbsd-26-1-release/), and you can follow more of them in our [BSD news archive](https://www.opensourcefeed.org/distribution/bsd/).

## What's new in MidnightBSD 4.1?

### Desktop and installer

- **MidnightBSD Workspace is the new default desktop.** The first-boot menu also offers Xfce, Cinnamon, MATE, GNOME, KDE Plasma, and GNUstep with Window Maker. GNOME now uses gdm instead of mlogind.
- **DNS provider choice in bsdinstall.** You pick a DNS provider while setting up the network. DVD installs now include mport packages.
- **pam_xdg(8)** sets `XDG_RUNTIME_DIR` for xdm and console logins. Many desktop apps rely on that variable.
- **Spleen console font** is new in the base system.

### Packages and system tools

- **mport 2.8.8** records shared library dependencies and checks them at install time, so missing libraries show up early. Non-root users can run inspection commands, and `mport add -l` and version comparison against the index or ports tree are new. The package tool also gains aarch64 and riscv64 support.
- **prowld (optional, experimental)** is a service manager that can run as PID 1, with prowlctl(8) and prowl-generator alongside it. To try it, set `init_path="/sbin/prowld"` in `/boot/loader.conf`. The classic init(8) stays the default.
- **Age verification tools.** aged(8) and agectl(8) cover the age requirements in California, Colorado, and Illinois, and they tie into adduser, mport, and the libutil `agev_*` functions. [Phoronix covered the first release of these tools](https://phoronix.com/news/midnightbsd-4.0.4) in March 2026.
- **Handy command changes:** `find` gains `-printf` and extended attribute options, `ps -D`, `timeout -v`, `cat -A`, and `date -z` are new, and `ftp` now rejects PASV replies that name a different address.

### Security and third-party updates

- **OpenSSL 3.5.10** replaces 1.1.1. Engines now install under `engines-3`, and older code may need source changes or `OPENSSL_API_COMPAT` to build.
- **OpenSSH 10.6p2** removes DSA (`ssh-dss`) support. Check your keys before you upgrade a remote server.
- **Certificates:** NSS 3.131.1 root certificates arrive, and emSign roots are no longer trusted. Run `certctl rehash` after installing the new world.
- **Kernel and userland fixes.** The release notes list fixes in areas such as tmpfs, TCP, NFSv4, ZFS, jails, bhyve, and wg(4). Details are on the project's security page and in UPDATING.
- **Other library updates** include libarchive 3.8.11, xz 5.8.5, zstd 1.6.0, sqlite3 3.54.1, and tzdata 2026f.

### Hardware and drivers

- **Experimental amdcppc(4)** adds AMD CPPC frequency scaling for Zen 2 and newer CPUs.
- **Network drivers:** ice(4) moves to 1.3.41.0, ena(4) to 2.8.2, and atlantic(4) adds Aquantia AQ2 support. The qlnxe(4) driver got an overhaul.
- **Laptops:** iichid improves touchpad power handling, which helps models such as the Framework laptops, and batt(8) fixes sysctl and AC status issues.
- **Linux compatibility** gains termios2 ioctls, extra syscalls, and xattr syscalls.

### Removals

- Support for MIPS, PowerPC, and sparc64 is gone.
- lesskey(1) and bsdstats are removed.
- In tcsh, `:q` no longer keeps empty arguments. Use `:Q` instead.

## Download MidnightBSD 4.1

Get the images from the [official MidnightBSD download page](https://www.midnightbsd.org/download/). The release covers amd64 and i386. There is no aarch64 or riscv release yet, but both are in testing for 4.2, and snapshots are available. The release notes do not list checksums, so compare your download against any checksums published on the download page.

**Upgrade from 4.0:**

1. Fetch the `stable/4.1` branch of the source from GitHub.
2. Build and install the kernel and world, run etcupdate or mergemaster, then reboot.
3. Update mports, and rebuild all kernel modules.
4. Clean up with `make check-old`, `make delete-old`, and `make delete-old-libs`, then run `certctl rehash`.

**Known issues:**

- On i386, DVD installs sometimes skip some of the packages you select.
- A late unbound security advisory was not fixed in the base system at release. The project plans a follow-up release. Until then, install unbound from mports instead of using the base version.

## References

- [MidnightBSD 4.1 release notes](https://www.midnightbsd.org/notes/4.1/index.html)
- [MidnightBSD website and downloads](https://www.midnightbsd.org/)
- [Phoronix: MidnightBSD 4.0.4 adds aged and agectl](https://phoronix.com/news/midnightbsd-4.0.4)
