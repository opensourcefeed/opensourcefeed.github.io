---
layout: post
title: "Government Linux Distributions: A Country-by-Country Guide"
categories: [linux, kite, pardus, rosa, deepin, nixos, boss]
tags: [government-linux, digital-sovereignty, astra-linux, alt-linux, kylin, openkylin, uos, pardus, kite-linux, boss-linux, maya-os, red-star-os, gendbuntu, limux, nova, canaima, huayra, gooroom, nixos, securix, bureautix, dawo, gobmis, goblin, devuan]
description: "Which countries build their own Linux? From Astra Linux, Kylin and Pardus to KITE GNU/Linux and new NixOS desktops in France and the Netherlands."
image: /assets/images/post-images/government-linux/government-linux-distributions-map.webp
---

Governments have been building, funding or mandating their own Linux distributions for more than two decades. Some want to stop depending on foreign software vendors, some want to cut licence costs in schools, and some need an operating system they can certify for classified work. The results range from systems running on hundreds of thousands of desktops to projects that quietly disappeared after a change of government. The newest wave comes from Europe, where France and the Netherlands are building government desktops on [NixOS](/distribution/nixos).

This guide covers the best-known **government Linux distributions**: who builds each one, what it is based on, whether you can download it, and why some projects lasted while others were abandoned.

![World map highlighting countries with government-built or government-backed Linux distributions, with logos of Pardus, KITE GNU/Linux, ROSA, Kylin Software, UOS, BOSS Linux, GobMis, Canaima and Nova](/assets/images/post-images/government-linux/government-linux-distributions-map.webp)

## Built, endorsed or just used? Three kinds of government Linux

"Government Linux" describes three quite different situations, and mixing them up leads to wrong conclusions:

- **Government-built:** a state agency, state university or state-owned company develops the distribution itself. Examples: [Pardus](/distribution/pardus) (Turkey), [KITE GNU/Linux](/distribution/kite) (Kerala, India), GobMis (Misiones, Argentina), [BOSS Linux](/distribution/boss) (India), Nova (Cuba), Red Star OS (North Korea), and the NixOS-based Sécurix (France) and DAWO (Netherlands).
- **Government-endorsed or certified:** a company builds the system, and the state certifies it, lists it on an approved-software register or requires agencies to buy domestic software. Examples: Astra Linux, ALT Linux and [ROSA Linux](/distribution/rosa) in Russia; Kylin and UOS in China.
- **Government-used:** an agency adopts an existing distribution, usually [Ubuntu](/distribution/ubuntu), and customises it for internal use. Examples: GendBuntu at the French Gendarmerie and the former LiMux project in Munich.

## Government Linux distributions at a glance

| Country / region | Distribution | Base | Type | Free download | Status |
|---|---|---|---|---|---|
| Russia | Astra Linux | [Debian](/distribution/debian) | Certified commercial | Common Edition only | Active |
| Russia | ALT Linux | Independent (Sisyphus) | Domestic vendor | Yes (community builds) | Active |
| Russia | [ROSA Linux](/distribution/rosa) | Independent | Domestic vendor | Yes (ROSA Fresh) | Active |
| China | Kylin OS | Independent | State-owned vendor | No | Active |
| China | openKylin | Independent | Community (industry-backed) | Yes | Active |
| China | UOS | [deepin](/distribution/deepin) / Debian | Domestic vendor | No (deepin is free) | Active |
| Turkey | [Pardus](/distribution/pardus) | Debian | Government-built | Yes | Active |
| India | [BOSS Linux](/distribution/boss) | Debian | Government-built | Yes | Active |
| India | Maya OS | Ubuntu | Government-built (defence) | No | Internal only |
| India (Kerala) | [KITE GNU/Linux](/distribution/kite) | Ubuntu | State government | Yes | Active |
| South Korea | Gooroom | Debian | Government-funded platform | Yes | Unclear |
| North Korea | Red Star OS | Fedora | Government-built | No | Not distributed abroad |
| Cuba | Nova | Ubuntu | Government-built | Formerly | Unclear |
| Venezuela | Canaima | Debian | Government-built | Yes | Active |
| Argentina | Huayra | Debian | Government-built (education) | Formerly | Appears inactive |
| Argentina (Misiones) | GobMis / GobLin | [Devuan](/distribution/devuan) | Provincial government | Yes | Active |
| France | GendBuntu | Ubuntu | Government-used | No | Active, internal |
| France | Sécurix / Bureautix | [NixOS](/distribution/nixos) | Government-built | Public code (MIT) | Alpha |
| Netherlands | DAWO | [NixOS](/distribution/nixos) | Government-built | Public code | Pilot |
| Germany (Munich) | LiMux | Ubuntu | Government-used | No | Ended 2017–2020 |
| Spain (Extremadura) | gnuLinEx | Debian | Regional government | Formerly | Ended |
| Spain (Andalusia) | Guadalinex | Ubuntu | Regional government | Formerly | Ended 2018 |

## Why governments build their own Linux distribution

The same motives come up in almost every country:

- **Digital sovereignty:** not depending on a foreign company that could stop selling licences, change its terms, or be subject to another country's sanctions and surveillance laws.
- **Security certification:** defence and intelligence agencies want an operating system whose source code they can audit and certify for classified data.
- **Cost:** schools and public offices run tens or hundreds of thousands of PCs, and per-seat licence fees add up quickly.
- **Language support:** a national distribution can ship complete localisation for languages that commercial vendors treat as a low priority.
- **Local industry:** funding a domestic OS also funds local developers, support companies and hardware makers.

## Russia: Astra Linux, ALT Linux and ROSA

Russia has the largest group of domestic Linux distributions. An official import-substitution policy, together with a Ministry of Digital Development register of approved Russian software, pushes ministries and state companies to replace foreign operating systems. That pressure has grown sharply since 2022.

### Astra Linux

[Astra Linux](https://astralinux.ru/) is developed by RusBITech-Astra, today part of Astra Group, and is the best-known Russian distribution outside the country. It uses a Debian package base (the 1.8 generation is built on Debian 12 "bookworm") and adds its own mandatory access control, auditing and file-integrity checking. Its default desktop is **Fly**, a Qt-based environment designed to feel familiar to Windows users.

There are two editions:

- **Special Edition** is a paid product for x86-64, ARM and Russia's Elbrus processors. It is certified by the Russian Ministry of Defence, the FSTEC (Federal Service for Technical and Export Control) and the FSB for handling classified information up to "top secret". It comes in three protection levels named after Russian cities: Oryol, Voronezh and Smolensk. This is the edition used across government, defence and state-owned companies.
- **Common Edition** is a free, x86-64-only version without security certification. It has received far less attention than Special Edition; its last major update, 2.12.46, dates from 2023.

### ALT Linux

[ALT Linux](https://www.basealt.ru/en) comes from Basealt (Bazalt SPO) and descends from one of the oldest Russian Linux communities. Unlike Astra, it is not a Debian derivative. It is built from its own **Sisyphus** repository, using RPM packages managed with APT. Basealt sells certified editions to ministries, the tax service and state companies, and it also publishes free community builds. According to Russian business media, the state telecom operator Rostelecom has been acquiring a stake in the company.

### ROSA Linux

[ROSA Linux](/distribution/rosa) is developed by STC IT ROSA and grew out of the Mandriva codebase. It offers the free **ROSA Fresh** desktop edition alongside certified commercial editions for government customers. Our [ROSA Linux page](/distribution/rosa) lists its releases and screenshots.

![ROSA Fresh 2021.1 application menu on the KDE Plasma desktop](/assets/images/post-images/government-linux/rosa-fresh-application-menu.webp)

## China: Kylin, openKylin and UOS

China has funded domestic operating systems since the early 2000s, with the stated aim of becoming independent of foreign technology. Reporting in 2024 and 2025 described orders for several government agencies to stop using Windows and move to either **Kylin** or **UOS**. The policy covers government bodies; it is not a ban on Windows for private companies or home users.

### Kylin OS and openKylin

[Kylin](https://www.kylinos.cn/) began in 2001 at the National University of Defense Technology (NUDT). Early versions were based on FreeBSD before the project switched to Linux. Today it is developed by Kylin Software, part of the state-owned China Electronics Corporation (CEC). **KylinOS V11**, released in August 2025, uses Linux kernel 6.6 and targets government, finance, energy, education and healthcare. Kylin Software claims around 16 million installations, a figure that has not been independently verified.

[openKylin](https://www.openkylin.top/index.php?lang=en), launched in July 2022, is the open-source community project behind Kylin, backed by Chinese hardware and software companies. It uses the Qt-based **UKUI** desktop and supports domestic processors from Loongson and Phytium as well as x86 and ARM.

Do not confuse either with **Ubuntu Kylin**, an official Ubuntu flavour for Chinese users that started in 2013. The names overlap, but they are separate projects.

### UOS (UnionTech)

[UOS](https://www.uniontech.com/) is developed by UnionTech, a company formed by state-owned investors together with Wuhan Deepin Technology, the team behind [deepin](/distribution/deepin). UOS is the commercial, certified version of deepin, which is itself based on Debian. UnionTech sells UOS to government and enterprise customers in China, while the free deepin community edition remains available worldwide.

![deepin desktop with the Control Center, the community base for China's UOS](/assets/images/post-images/government-linux/deepin-desktop.webp)

## Turkey: Pardus

[Pardus](/distribution/pardus) is one of the oldest government-built distributions still in active development. It was created by TÜBİTAK, Turkey's national research council. After using its own package manager in the 2000s, the project moved to a **Debian** base with Pardus 2013. In October 2024 development moved from TÜBİTAK ULAKBİM to TÜBİTAK BİLGEM's Software Technologies Research Institute.

The current major release, [Pardus 25 "Bilge"](https://pardus.org.tr/en/pardus-25-release-note/), is based on Debian 13 "trixie" and receives security updates until mid-2030. Pardus is free to download in Xfce and GNOME editions and is used in Turkish public institutions and schools. Our [Pardus page](/distribution/pardus) collects its releases.

![Pardus desktop with the Pardus leopard wallpaper](/assets/images/post-images/government-linux/pardus-desktop.webp)

## India: BOSS Linux and Maya OS

### BOSS Linux

**[BOSS Linux](/distribution/boss)** (Bharat Operating System Solutions) is developed by C-DAC, a research organisation under India's Ministry of Electronics and Information Technology. It is based on Debian and focuses on support for Indian languages. **BOSS 10 "Pragya"** was released in March 2024 with the Cinnamon desktop, and in November 2026 C-DAC quietly added a **BOSS 11.0** image and an updated BOSS 10.2 live image to its downloads page, without release notes. BOSS has been promoted for government offices and schools. Its biggest deployment is in Tamil Nadu, where student laptops under the state's Ulagam Ungal Kaiyil scheme (2026) dual-boot Windows 11 and BOSS, but it has not achieved wide adoption beyond the public sector. Unlike most Debian derivatives, BOSS does not publish its full source code in a public repository.

### Maya OS

**Maya OS** was reported in August 2023 as the Indian Ministry of Defence's replacement for Windows on its internet-connected computers. According to press reports, it is based on Ubuntu and ships with an endpoint protection system called **Chakravyuh**. Maya OS is not publicly available, and nearly all public information about it comes from news reports quoting officials rather than from technical documentation.

## Regional governments: KITE GNU/Linux, GobMis, gnuLinEx, Guadalinex and LiMux

National governments are not the only ones building distributions. Some of the most successful, and most instructive, projects come from states, regions and cities.

### KITE GNU/Linux (Kerala, India)

[KITE GNU/Linux](/distribution/kite) is built by [Kerala Infrastructure and Technology for Education (KITE)](https://kite.kerala.gov.in/KITE/), a state-owned company under Kerala's Department of General Education. The project began under the name IT@School and is based on Ubuntu LTS releases. We covered [IT@School GNU/Linux 18.04](/1-it-at-school-linux-18.04/), [KITE GNU/Linux 20.04](/it-at-school-linux-20.04/) and [KITE GNU/Linux 22.04](/kite-linux-2204-and-opensource-education/), which was released in August 2024 for the roughly three lakh (300,000) computers in Kerala's public schools.

KITE stands out among government distributions because its goal is education rather than security. It bundles educational software such as GeoGebra, GCompris and programming tools, includes full Malayalam support, and offers a lite edition for older hardware. Indian media have estimated that using free software instead of proprietary licences saves Kerala's public schools around ₹3,000 crore.

![GeoGebra running on KITE GNU/Linux, the Ubuntu-based OS for Kerala's public schools](/assets/images/post-images/government-linux/kite-gnu-linux-geogebra.webp)

### GobMis and GobLin (Misiones, Argentina)

[GobMis GNU/Linux](https://distro.misiones.gob.ar/) is developed by the government of Misiones, a province in north-eastern Argentina, through its directorate for management modernisation and e-government. It is built for the province's public offices and is based on [Devuan](/distribution/devuan), the Debian derivative without systemd. The current release, **GobMis 5.0 "Yetapá"**, is based on Devuan 6 (Debian 13) and was built in March 2026 with Linux kernel 6.18.

GobMis is designed around office work. It ships LibreOffice as the standard office suite, in line with a provincial decree (1800/07) that requires the OpenDocument Format (ODF) in the provincial administration. It also includes the Nextcloud client, OpenVPN, the AutoFirma digital-signature tool, Thunderbird and Firefox ESR. The project states that the system contains no telemetry and that updates come from the province's own repository. It is free to download as a live ISO of about 3.8 GB.

What makes the project unusual is its companion, [GobLin GNU/Linux](https://distro.misiones.gob.ar/goblin/en-index.html), short for "Linux for Governments". GobLin uses the same Devuan base and software selection, but it is offered to any public administration that wants to move to Linux, with its website in Spanish, English and Portuguese. GobLin is listed on the European Commission's Joinup platform for interoperable public-sector software, and according to the project it won the u-GOB 2022 award in the digital transformation and government innovation category. Few government distributions are designed from the start to be reused by other governments.

### gnuLinEx (Extremadura) and Guadalinex (Andalusia)

Spain's regional governments were early adopters. **gnuLinEx**, launched by the government of Extremadura in the early 2000s on a Debian base, ran in the region's schools and public offices and became an international reference for public-sector Linux. Development ended around 2012, and the regional government formally dropped the requirement to use it in 2024.

**Guadalinex**, created by the government of Andalusia, later moved to an Ubuntu base. The regional government discontinued it in 2018, and its education edition was replaced around 2021 by EducaAndOS.

### LiMux (Munich, Germany)

**LiMux** was the city of Munich's Ubuntu-based desktop, deployed on roughly 15,000 workstations during the 2000s and 2010s. In November 2017 the city council voted to move back to Windows 10 by 2020, with reported migration costs of about €49 million. LiMux supporters argued the decision was political rather than technical; critics pointed to compatibility problems with specialised software. Either way, LiMux became the most-cited example of how fragile a public-sector migration is without long-term political backing.

## Government-used Ubuntu: GendBuntu in France and Schleswig-Holstein

The French **Gendarmerie Nationale** took a different route. Instead of building a distribution from scratch, it customised Ubuntu as **GendBuntu**. The migration was decided in 2008; by June 2024, about 97% of the force's workstations (more than 103,000 machines) ran GendBuntu, and the fleet moved to Ubuntu 24.04 LTS at the end of 2024. GendBuntu is not available to the public, but it is widely cited as the largest Linux desktop deployment in a European government.

In Germany, the state of **Schleswig-Holstein** is following a similar path. It is moving around 30,000 public-sector PCs from Windows to Linux and from Microsoft Office to LibreOffice and Nextcloud, with most of the work due by 2029. The state presents the move as a question of digital sovereignty rather than only cost.

## Europe's new wave: NixOS-based government desktops

The most recent government Linux projects in Europe share an unexpected base: [NixOS](/distribution/nixos). NixOS describes the entire system in declarative configuration files, so the same configuration produces the same machine every time. For an administration that has to manage, audit and rebuild hundreds or thousands of identical workstations, that reproducibility is the main attraction. Both projects build on NixOS rather than forking it, and both publish their code.

### Sécurix and Bureautix (France)

In April 2026, France's interministerial digital directorate, **DINUM**, announced a plan to reduce the state's dependence on non-European software, starting with moving its own [roughly 250 workstations from Windows to Linux](https://www.numerique.gouv.fr/sinformer/espace-presse/souverainete-numerique-reduction-dependances-extra-europeennes/). Each ministry was also asked to draw up its own plan for reducing such dependencies.

The technical work is published as two projects:

- **[Sécurix](https://github.com/cloud-gouv/securix)** is a hardened NixOS configuration for system administrators. It applies the secure-administration guidelines of ANSSI, France's national cybersecurity agency, and replaces password logins with FIDO2 hardware security keys, with TPM2 support. It is MIT-licensed and, according to its [documentation](https://cloud-gouv.github.io/securix/en/), is meant as a base for centrally managed workstations rather than a standalone distribution.
- **[Bureautix](https://github.com/cloud-gouv/bureautix-example)** is a reference template for ordinary office workstations, with KDE Plasma and a choice of office suites (LibreOffice, ONLYOFFICE and WPS Office). Organisations are expected to fork it and adapt it to their needs.

Both are at an early stage: Sécurix is still labelled alpha, and DINUM has not published a full timetable or budget for the wider migration.

### DAWO (Netherlands)

The Dutch government's **DAWO** (Digitaal Autonome Werkomgeving Overheid, "Digital Autonomous Work Environment for Government") goes further. It aims to provide a complete government workplace: the operating system, an office suite, collaboration and cloud services, and IT management tools, all built around a NixOS client. The project is linked to the Ministry of the Interior and Kingdom Relations (BZK), and its code is public on the government's own [code.overheid.nl](https://code.overheid.nl/MinBZK) forge and on [Codeberg](https://codeberg.org/DAWO). The [official project site](https://dawo.overheid-a.nl/) is in Dutch.

In July 2026, the interdepartmental commission that oversees central government business operations made a standardised, sovereign digital workplace an official requirement and tasked the government IT providers SSC-ICT, DICTU and DUO-ICT with building it. Eight municipalities are piloting DAWO through the Association of Netherlands Municipalities (VNG), and the team has said it hopes to release a first stable version in 2027.

According to press coverage, the team also looked at openSUSE and Fedora but rejected them because of their links to SUSE and to Red Hat, which is owned by IBM. NixOS, which began as a research project at Utrecht University, has no single company controlling it. Reports have connected the project's urgency to the 2025 US sanctions on the International Criminal Court in The Hague, which cut the court's chief prosecutor off from Microsoft services, although that was the press's framing rather than an official statement.

## Latin America: Nova, Canaima and Huayra

- **Nova (Cuba):** developed at the University of Information Sciences (UCI) in Havana. The first versions were based on Gentoo before the project moved to Ubuntu. The most recent version is Nova 9.0, released in October 2023, but the project website appears to have been unmaintained since 2024.
- **[Canaima](https://canaima.softwarelibre.gob.ve/) (Venezuela):** a Debian-based distribution backed by the Venezuelan government and used on school laptops and in public administration. The 8.x "Kavanayén" series is based on Debian 13, and a 9.0 beta has been announced.
- **Huayra (Argentina):** a Debian-based system built for the Conectar Igualdad programme, which gave netbooks to public secondary school students. Development passed to the state company Educ.ar. The last major release, Huayra 6.0 from 2023, is based on Debian 11, and the project appears to be inactive. At the provincial level, Argentina is still active: the province of Misiones develops [GobMis and GobLin](#gobmis-and-goblin-misiones-argentina) on a Devuan base.

## South Korea: Gooroom

South Korea's government funded the [Gooroom](https://www.gooroom.kr/) platform, a Debian-based OS designed around web and cloud applications. Gooroom 2.0 is based on Debian 10. Around 2019 and 2020, the Ministry of the Interior and Safety and the Ministry of National Defense trialled Gooroom-based systems as part of a plan to reduce dependence on Windows. Commercial vendors such as Hancom and TmaxSoft later built their own products on the Gooroom platform. Current deployment figures are not public.

## North Korea: Red Star OS

**Red Star OS** is the most unusual entry on this list. It is developed by North Korea's Korea Computer Center and is derived from Fedora. Early versions imitated Windows XP; version 3.0, introduced in 2012, closely resembles macOS. North Korean media reported a version 4.0 in 2019, but little is known about it. Red Star OS has never been officially distributed outside North Korea; what the rest of the world knows comes from copies that leaked abroad.

In 2015, security researchers Florian Grunow and Niklaus Schiess of ERNW presented an analysis of Red Star OS 3.0 at the 32nd Chaos Communication Congress ([talk recording](https://media.ccc.de/v/32c3-7174-lifting_the_fog_on_red_star_os)). They found that:

- the system **watermarks files**, including documents and media on USB drives connected to it, by embedding an identifier derived from the computer's hard disk. This makes it possible to trace who created or opened a file.
- a background service **checks the integrity of system files** and reboots the machine if it detects changes, which stops users from disabling these features.
- the bundled antivirus scanner uses signatures that even the root user cannot read.

Red Star OS shows that a Linux base alone does not make an operating system free in any meaningful sense: the same open-source components used elsewhere for transparency were used here for surveillance and control. We do not link to downloads of Red Star OS. There is no legitimate source for it, and it should not be installed on a computer that holds personal data.

## Why some government distributions fail

The projects that ended share a few patterns:

- **Politics changes faster than IT:** LiMux, gnuLinEx and Guadalinex each lost support after a change in political priorities, not because the software stopped working.
- **Specialised software is the hard part:** tax, health and legal systems often depend on Windows-only applications. Migrations stall on these, not on the desktop itself.
- **Maintaining a whole distribution is expensive:** a small team cannot keep up with security updates for an entire OS. The long-lived projects, such as Pardus, KITE GNU/Linux and GendBuntu, build on Debian or Ubuntu and keep their own changes small.
- **Closed development undermines trust:** several government distributions do not publish their source code or development plans, which removes the transparency that was supposed to be the main argument for open source.

The projects that last tend to have a narrow purpose, such as schools, a police force or certified defence systems, and they stay close to a major upstream distribution.

## How to try a government Linux distribution

If you are curious, the easiest options are the ones published as free downloads:

- **[Pardus](/distribution/pardus):** a polished Debian 13 desktop with Xfce or GNOME, and a good choice for a first look.
- **[KITE GNU/Linux](/distribution/kite):** shows what a complete education-focused desktop looks like.
- **[BOSS Linux](/distribution/boss):** a Debian-based desktop from India's C-DAC with Cinnamon and support for Indian languages.
- **[deepin](/distribution/deepin):** the community base of China's UOS, with its own DDE desktop.
- **GobLin:** a Devuan-based office desktop that the province of Misiones offers to any government, and to anyone curious about a systemd-free government system.
- **[ROSA Fresh](/distribution/rosa)** and **openKylin:** for a look at Russian and Chinese desktop design.
- **Sécurix and Bureautix:** if you already run [NixOS](/distribution/nixos), you can read and reuse the French government's public configurations.

Try them in a virtual machine or from a live USB stick first. Commercial editions such as Astra Linux Special Edition, Kylin OS and UOS are licensed products aimed at organisations in their home countries.

## Frequently asked questions

### Which countries have their own Linux operating system?

Many do. Turkey (Pardus), India (BOSS Linux and Maya OS), China (Kylin and UOS), Russia (Astra Linux, ALT Linux and ROSA), Cuba (Nova), Venezuela (Canaima) and North Korea (Red Star OS) all have government-built or government-backed distributions. Regional examples include KITE GNU/Linux in Kerala, GobMis in the Argentine province of Misiones, and the former gnuLinEx and Guadalinex in Spain. In Europe, France (Sécurix) and the Netherlands (DAWO) are building government desktops on NixOS.

### Why are governments choosing NixOS?

NixOS defines the whole system in declarative configuration files, so administrators can reproduce, review and roll back every workstation from the same code. That suits large, audited fleets. In the Dutch case, reports also say NixOS was chosen because no single company controls it, unlike openSUSE or Fedora.

### Can I download government Linux distributions?

Some of them. Pardus, KITE GNU/Linux, BOSS Linux, Canaima, GobMis and GobLin are free to download, as are the community projects deepin, openKylin and ROSA Fresh. Astra Linux Special Edition, Kylin OS and UOS are commercial products. Maya OS and GendBuntu are internal systems, and Red Star OS has never been officially released outside North Korea.

### Is a government Linux distribution safe to use?

It depends on the project. Distributions that publish their source code and build on Debian or Ubuntu, such as Pardus or KITE GNU/Linux, can be inspected like any other open-source system. Distributions without public source code, or ones built for state surveillance such as Red Star OS, cannot be trusted in the same way.

### What is the largest government Linux desktop deployment?

Large deployments include Kylin and UOS in Chinese government offices, Astra Linux in Russian state institutions, GendBuntu on more than 103,000 workstations at the French Gendarmerie, and KITE GNU/Linux on about 300,000 school computers in Kerala. Exact numbers are hard to compare because most come from the vendors or governments themselves.

### Why did Munich stop using Linux?

Munich's city council voted in 2017 to replace its Ubuntu-based LiMux desktop with Windows 10. Officials cited compatibility and usability problems, while LiMux supporters argued the decision was mainly political. The project is often cited as a warning that public-sector migrations need long-term political support.
