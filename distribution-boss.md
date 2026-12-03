---
layout: distribution
uid: boss
title: 'BOSS Linux'
tagline: "India's government-backed Debian distribution"
Category: Distribution
type: Linux
permalink: /distribution/boss
logo: boss-logo.png
home_page: https://bosslinux.in/
desktops: [cinnamon]
base: [debian]

description: 'BOSS Linux (Bharat Operating System Solutions) is a Debian-based distribution from C-DAC with the Cinnamon desktop, support for Indian languages and an e-governance focus.'

seo:
  type: OperatingSystem

faq:
  "Who develops BOSS Linux?": "BOSS Linux is developed by C-DAC (Centre for Development of Advanced Computing) in Chennai, a research organisation under India's Ministry of Electronics and Information Technology. The project started as part of the National Resource Centre for Free/Open Source Software (NRCFOSS)."
  "What is the latest version of BOSS Linux?": "BOSS 11.0 is the newest version. C-DAC added a BOSS 11.0 installation image to its downloads page in November 2026, alongside an updated BOSS 10.2 live image. BOSS 10 \"Pragya\", released in March 2024 with the Cinnamon desktop, is supported until 30 June 2028."
  "Is BOSS Linux free to download?": "Yes. BOSS is offered as a free download from the official website, bosslinux.in. Note that, unlike most Debian derivatives, C-DAC has not published the full source code of BOSS in a public repository."
  "What are the system requirements for BOSS Linux?": "BOSS 10 recommends a 64-bit (x86-64) PC with at least 2 GB of RAM, 15 GB of disk space and a 1 GHz processor. Releases since BOSS 7.0 no longer support 32-bit PCs."
  "Is BOSS Linux used in Tamil Nadu?": "Yes. Laptops given to students under Tamil Nadu's Ulagam Ungal Kaiyil scheme, announced in 2026, dual-boot Windows 11 and BOSS. BOSS was also preinstalled on the laptops of the state's earlier free laptop scheme, which began in 2011."
  "Is BOSS Linux the same as Maya OS?": "No. BOSS is a Debian-based distribution from C-DAC that the public can download. Maya OS is an Ubuntu-based system reported to be used internally by India's Ministry of Defence, and it is not publicly available."

releases:
  BOSS 10.0 Pragya: https://bosslinux.in/
---

**BOSS Linux** (Bharat Operating System Solutions) is India's national Linux distribution. It is developed by C-DAC (Centre for Development of Advanced Computing) in Chennai, a research organisation under the Ministry of Electronics and Information Technology, and is based on [Debian](/distribution/debian). BOSS is built for Indian government offices, schools and users who want a desktop in their own language, and it ships with the [Cinnamon](/desktop/cinnamon) desktop and a set of e-governance tools. The newest version is **BOSS 11.0**, published on the official downloads page in November 2026, while **BOSS 10 "Pragya"** (first released in March 2024) remains available and supported.

## History of BOSS Linux

BOSS began as a deliverable of the National Resource Centre for Free/Open Source Software (NRCFOSS), a government programme to promote free software in India. The first version, BOSS 1.0, was released in January 2006, and C-DAC has kept the project going ever since, with a new major release every two to three years.

<!-- VERIFY: BOSS 1.0 release date. Wikipedia's release table gives January 2006, while its infobox gives 10 January 2007 as the initial release. -->

Over that time BOSS has followed Debian's technology changes:

- **BOSS 5.0 "Anokha"** supported version 4.1 of the Linux Standard Base (LSB), and BOSS has been certified by the Linux Foundation as LSB compliant.
- **BOSS 6.0 "Anoop"** (2015) moved to systemd, switched to Firefox and Pidgin, and replaced the older SCIM input framework with IBus for typing in Indian scripts.
- **BOSS 7.0 "Drishti"** (2017) dropped 32-bit support and shipped GNOME 3.22.
- **BOSS 8.0 "Unnati"** (2019) replaced GNOME with Cinnamon, the desktop BOSS has used since.
- **BOSS 9.0 "Urja"** (2022) moved to Linux 5.10. Its support ended on 30 June 2026.
- **BOSS 10.0 "Pragya"** (2024) is supported until 30 June 2028. An updated BOSS 10.2 live image followed in November 2026.
- **BOSS 11.0** (November 2026) is the newest release.

## BOSS 11

C-DAC added **BOSS 11.0** to the official [downloads page](https://bosslinux.in/downloads) in late November 2026. The installation image (`BOSS-11.0-amd64-DVD-V2-24112026.iso`) is for 64-bit PCs and is published with an OpenPGP signature, SHA-256 and SHA-512 checksums, and a verification guide. A few days earlier, C-DAC also published an updated **BOSS 10.2** live image (`BOSS-10.2-DE-amd64-DVD-live-20112026.iso`), which you can try without installing; the live session's username is `boss` and the password is `live`.

At the time of writing, C-DAC has not published release notes or an announcement for BOSS 11, and the rest of the official site still describes BOSS 10 as the latest desktop release. If you need a release with documented features and a published support date, BOSS 10 is the safer choice for now.

<!-- VERIFY: BOSS 11 codename, Debian base, kernel and desktop environment once C-DAC publishes release notes (or by booting the ISO). -->

## What's new in BOSS 10 "Pragya"

BOSS 10 is a refresh of the whole system on a newer Debian base, keeping the Cinnamon desktop with its traditional taskbar and start menu layout. It is positioned as a complete e-governance stack built on free software, meaning that the tools a government office needs for everyday work are meant to be included out of the box rather than added later.

<!-- VERIFY: which e-governance tools BOSS 10 bundles (for example digital signature and smart card token drivers); not confirmed from an official source. -->

<!-- VERIFY: Debian base release and kernel for BOSS 10. Secondary sources report Linux 6.1 (consistent with Debian 12 "bookworm"), but no official release notes were reachable; bosslinux.in was offline when this page was written. -->

If you still run BOSS 9.0 "Urja", plan an upgrade: it reached end of support in June 2026, so move to BOSS 10 or BOSS 11.

## Indian language support

Language support is the main reason BOSS exists. The distribution is localised into 19 languages, including Hindi, Bengali, Tamil, Telugu, Malayalam, Kannada, Marathi, Gujarati, Punjabi, Odia, Assamese, Urdu, Sanskrit, Konkani, Kashmiri, Maithili, Manipuri and Bodo, as well as Indian English. Typing in Indian scripts is handled by the IBus input framework, so you can switch between English and an Indian keyboard layout from the panel without installing anything extra.

<!-- VERIFY: exact list and count of languages in BOSS 10 (Wikipedia lists 19; some secondary sources claim 22). -->

For comparison, most international distributions such as [Ubuntu](/distribution/ubuntu) and [Linux Mint](/distribution/linuxmint) also include Indian fonts and input methods but BOSS is localised by an Indian team specifically for Indian users and government offices.

## BOSS editions

C-DAC publishes BOSS in several editions for different users:

- **BOSS Desktop**: the main edition for homes and offices, covered on this page.
- **EduBOSS**: an education edition for Indian schools, bundled with educational software for students.
- **BOSS Server**: a server edition for Intel and AMD hardware.
- **BOSS MOOL**: an experimental project that reworks the Linux kernel with object-oriented design.

Other editions have included **Secure BOSS**, which adds access control and security policies for sensitive environments. Check the download page for which editions are current, because the EduBOSS and server editions follow their own release schedule.

<!-- VERIFY: current EduBOSS and BOSS Server version numbers. -->

## Installing BOSS Linux

BOSS 10 is distributed as a 64-bit ISO image for x86-64 PCs. Releases since 7.0 no longer support 32-bit hardware, and there is no ARM build. The recommended system requirements are:

| Component | Recommended |
|---|---|
| Processor | 1 GHz or faster, 64-bit (x86-64) |
| Memory | 2 GB RAM |
| Storage | 15 GB of free disk space |

Write the ISO to a USB drive with a tool such as balenaEtcher or `dd`, boot from it and follow the graphical installer. Because BOSS uses Debian's APT package manager, software is installed and updated the same way as on Debian and its other derivatives.

## BOSS in Tamil Nadu's student laptop scheme

C-DAC says BOSS has been deployed on more than six million devices. The largest single deployment is in Tamil Nadu, where the state government has handed out laptops to students for more than a decade.

When Tamil Nadu launched its free laptop scheme in 2011, the technical specifications issued by ELCOT (Electronics Corporation of Tamil Nadu) required BOSS to be preinstalled alongside Windows. The state's new scheme, **Ulagam Ungal Kaiyil**, announced in January 2026, keeps that approach: each laptop dual-boots **Windows 11 and BOSS**. According to press reports, the scheme covers 20 lakh (2 million) laptops for students of government institutions, distributed in phases, with Rs 2,000 crore set aside for the first 10 lakh units. Acer, Dell and HP won the tender to supply laptops with an Intel Core i3 or AMD Ryzen 3 processor, 8 GB of RAM and a 256 GB SSD.

The choice of BOSS has drawn criticism from the Free Software Foundation Tamil Nadu (FSFTN). The group objects to students being given a distribution whose source code is not public, and it recalls that students on the 2011 laptops struggled with Wi-Fi and touchpad drivers and had no official support centre to turn to. FSFTN has asked the government to test BOSS thoroughly on the new hardware, to leave the bootloader unlocked so students can install another distribution, and to consider building a state-maintained education distribution, following the example of Kerala's [KITE GNU/Linux](/distribution/kite).

<!-- VERIFY: BOSS version preinstalled on the 2026 Ulagam Ungal Kaiyil laptops. -->

## Security and the source code question

BOSS runs on many Indian government computers, which has made it a target. In 2025, security researchers reported a spear-phishing campaign by the Pakistan-linked APT36 group (also known as Transparent Tribe) that used malicious `.desktop` shortcut files to infect BOSS systems at Indian government and defence organisations. The attack relied on users opening an attachment, not on a flaw in BOSS itself, and the standard advice applies: be careful with email attachments and restrict which programs can run.

A more lasting concern is transparency. BOSS is built from free software, but C-DAC has never published the full source code of BOSS in a public repository, as most Debian-based distributions do. That makes it harder for outside developers to audit the system or contribute to it, and it is one reason BOSS has a small community compared with projects such as [Pardus](/distribution/pardus) in Turkey.

## Who should use BOSS Linux?

BOSS makes the most sense for:

- **Indian government offices and public institutions** that are encouraged to use it and need its e-governance tools.
- **Users who want a desktop in an Indian language** with the translation work already done.
- **Students and teachers** in schools that use EduBOSS.

If you are outside those groups, a mainstream Debian- or Ubuntu-based distribution with Cinnamon, such as [Linux Mint](/distribution/linuxmint), offers a similar desktop with a larger community, more documentation and faster updates. Schools in Kerala may also want to look at [KITE GNU/Linux](/distribution/kite), the state's own education distribution.

For more national and regional distributions, see our [guide to government Linux distributions](/government-linux-distributions/).
