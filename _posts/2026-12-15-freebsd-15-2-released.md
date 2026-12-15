---
layout: post
title: "FreeBSD 15.2 Released: OpenSSH 10.6 and Post-Quantum Keys"
categories: [freebsd, bsd, release]
tags: [freebsd, freebsd-15, freebsd-15-2, release, openssh, openzfs, bsd]
description: "FreeBSD 15.2 is out with post-quantum SSH host keys, OpenZFS 2.4.4, LLVM 21, new 2.5G to 10G NIC drivers, SR-IOV upgrades and kernel hardening."
image: /assets/images/post-images/freebsd/freebsd-15-2-released.webp
---

**The** FreeBSD Project announced FreeBSD 15.2 on 15 December 2026. It is the third release on the stable/15 branch, and its biggest change for admins is post-quantum SSH: OpenSSH 10.6p2 creates hybrid ML-DSA-44/Ed25519 host keys automatically. The release also brings OpenZFS 2.4.4, LLVM 21, new network card drivers and extra kernel hardening. It arrived about a week later than first planned, after the team added a second release candidate to fit in late security fixes.

![FreeBSD 15.2 release featuring OpenSSH 10.6 post-quantum SSH keys, OpenZFS 2.4.4, LLVM 21.1.8 and enhanced kernel security.](/assets/images/post-images/freebsd/freebsd-15-2-released.webp)

**Who should upgrade?** FreeBSD 15.2 is supported until 30 September 2027. FreeBSD 15.1 reaches end of life on 31 March 2027, so 15.1 users have a few months of slack, but not many. If you run servers with Intel network cards, use Secure Boot, or rely on the Realtek driver port, read the upgrade notes below before you start. The previous release is covered in our [FreeBSD 15.1 post](https://www.opensourcefeed.org/freebsd-15-1-released/).

## What's new in FreeBSD 15.2?

### Security

- **Post-quantum SSH host keys:** OpenSSH 10.6p2 adds the `mldsa44-ed25519` hybrid signature algorithm, and the startup scripts now generate these host keys by default. Clients need a recent OpenSSH to use them.
- **Kernel hardening:** the kernel is built with `-fstack-protector-strong` by default, which covers about four times as many functions as before. The release announcement also lists guard pages for exec buffers.
- **Tighter `mac_do(4)`:** it now takes up to eight executable paths through the `security.mac.do.exec_paths` sysctl or the `mac.do.exec_paths` jail parameter.
- **Hide the kernel environment:** a new knob stops unprivileged users from reading kernel environment variables.
- **Safer kTLS:** a new sysctl turns off kTLS receive offload on its own, as a mitigation for security issues in the receive path.
- **Updated components:** OpenSSL 3.5.9 and MIT Kerberos 1.22.3, which includes fixes for several vulnerabilities.

### Base system and toolchain

- **LLVM 21.1.8:** Clang now links with `ld.lld` by default unless you override it.
- **Base packages first:** the project now recommends the packaged base system for new installs. Cross-building base packages from Linux and macOS hosts is available but experimental.
- **Laptop brightness:** the new `backlight_enable` option in `rc.conf` saves and restores the backlight level across reboots. It is off by default.
- **OpenZFS 2.4.4**, plus zstd 1.6.0.
- **Smaller changes:** `makefs(8)` gains an `autotrim` option for the pool it creates, and `zpool export` now returns `EBUSY` for an in-use zvol instead of hanging.

### Hardware and networking

- **Realtek 2.5G to 10G:** the new `rge(4)` driver, ported from OpenBSD, covers RTL8125, RTL8126 and RTL8127 cards. The `net/realtek-rge-kmod` port is not available for 15.2, so users must move to the base driver.
- **Intel SR-IOV:** `igb(4)` virtual functions on 82576 and I350 controllers move to the new `igbv(4)` driver. `ixgbe(4)` enables SR-IOV on E610 physical functions, up to 63 virtual functions, and adds anti-spoofing for VFs. Wake-on-LAN is reworked for `em(4)` and `igb(4)`, with wake from S3 now supported on the 82576 and 82574L.
- **Faster Ethernet:** the announcement lists SR-IOV for Broadcom, 800Gb/s Ethernet and ConnectX-9 support in `mlx5`, and kTLS offload for `bnxt`.
- **Wine and Proton:** the new `ntsync(4)` driver provides a `/dev/ntsync` device compatible with the Linux interface that these tools use.
- **UFS storage on ARM:** `ufshci(4)` gains suspend and resume, ACPI attachment and support for the Snapdragon X Elite controller.
- **TPM:** `tpm(4)` is back in the amd64 GENERIC and MINIMAL kernels.

### Boot, storage and cloud

- **Boot environments:** the Lua loader has new `be-list` and `be-switch` commands to list and switch boot environments from the loader prompt.
- **Disk growth:** a new `growfs_postboot` service enlarges the last partition and its file system when a disk grows at runtime. Enable it with `growfs_postboot_enable=YES`.
- **Amazon EC2:** desktop AMIs boot to KDE with `xrdp`, and the IOMMU is on by default.

## Download FreeBSD 15.2

The [ISO images](https://download.freebsd.org/releases/ISO-IMAGES/15.2/) cover amd64, aarch64, armv7, powerpc64, powerpc64le and riscv64. The project also publishes [VM images](https://download.freebsd.org/releases/VM-IMAGES/15.2-RELEASE/), [OCI images](https://download.freebsd.org/releases/OCI-IMAGES/15.2-RELEASE/) and a Google Compute Engine image, and you can find EC2 AMIs through AWS Systems Manager Parameter Store. SHA256 and SHA512 checksums are published for the images, and PGP-signed checksums are on the [signatures page](https://www.freebsd.org/releases/15.2R/signatures/).

One warning for ARM boards: the FreeBSD/arm SD card images ship with default credentials for the `freebsd` and `root` users. Change both passwords on first boot.

### Upgrading

Run `pkg which /usr/bin/uname` to see how your system is managed. If it reports "not found in the database", use `freebsd-update`. If it shows a package name such as `FreeBSD-runtime-15.0`, use pkgbase.

- **freebsd-update (14.5 or 15.1):** install all pending patches, run `freebsd-update upgrade -r 15.2-RELEASE`, then `install`. Reboot into the new kernel, run `install` again for userland, and once more to remove stale files.
- **pkgbase (15.1 only):** on a ZFS root, take a boot environment first with `bectl create -r pre-15.2`, then follow the steps in the [upgrading guide](https://www.freebsd.org/releases/15.2R/upgrading/).
- **Older systems:** anything older than 14.5 or 15.1 must upgrade in steps first. Back up before you start, and update the boot loader at the end.

Watch for these changes before you reboot:

- Rename igb virtual function interfaces and tunables (`igbN` to `igbvN`, `dev.igb.N` to `dev.igbv.N`) in `rc.conf`, firewall rules and loader settings before booting the new kernel.
- If you use Secure Boot with `mac_veriexec` on a ZFS root, update and re-sign the EFI loader.
- `openresolv` now trims leading dots from domain names, which can change DNS behavior on setups that rely on them.
- Legacy `mixer(8)` control values are gone. Use the `on`, `off`, `toggle`, `set`, `add` and `remove` commands.

For a look at what else the BSD family is shipping, browse our [BSD category](https://www.opensourcefeed.org/distribution/bsd/).

## References

- [FreeBSD 15.2-RELEASE announcement](https://www.freebsd.org/releases/15.2R/announce/)
- [FreeBSD 15.2-RELEASE release notes](https://www.freebsd.org/releases/15.2R/relnotes/)
- [Upgrading to FreeBSD 15.2-RELEASE](https://www.freebsd.org/releases/15.2R/upgrading/)
- [FreeBSD 15.2 release schedule](https://www.freebsd.org/releases/15.2R/schedule/)
- [FreeBSD 15.2-RC2 coverage, Phoronix](https://phoronix.com/news/FreeBSD-15.2-RC2)
