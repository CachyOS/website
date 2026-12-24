---
title: CachyOS Recap 2026 and Merry Christmas
excerpt: A year of community growth, faster packages and the first CachyOS Server Edition images
category: Information
tags:
  - information
---

What a year it has been! Our Discord server has grown to over **50,000 members** and our subreddit to over **100,000**. Since last Christmas, you've clicked our direct ISO download links **more than two million times**. We crossed that mark on December 20, even before counting SourceForge. We also kept a promise we made in last year's recap and released the first **CachyOS Server Edition** images.

We shipped six ISO releases, revamped the Package Installer, added support for Easy Anti-Cheat Linux v2 and made it possible to recover a broken installation without a live USB. Here's a look back at what we built together.

## Sponsors and Donations

We're grateful to our new and existing sponsors for helping us deliver CachyOS worldwide.

* **Galenius Nodes** joined us this year and provides an AMD Ryzen 9 7950X server for our GitHub Actions runners.
* **[Zyner](https://zyner.org/)**, a non-profit association for IT enthusiasts, also joined us this year and runs our tier 1 mirror in Sweden.
* **Framework** [increased its monthly Patreon contribution](https://discuss.cachyos.org/t/announcement-framework-is-tripling-its-support-for-cachyos/37042/) from $250 to **$850** in October.
* **CDN77** delivered over 24 PB of packages and images through its worldwide network.
* **Cloudflare** provides Cloudflare Pro for [cachyos.org](https://cachyos.org/).

Thank you to everyone who supported us on Patreon or made a donation this year!

Our CDNs handled nearly three times the traffic we reported in last year's recap. If you enjoy using CachyOS and can spare a few euros this Christmas, please consider [making a donation](https://wiki.cachyos.org/support/donation/). Your support helps keep our build servers and mirrors running as demand grows.

## Features and Changes

### Kernel & Performance

* **Kernel** – `linux-cachyos` now publishes tagged releases in a dedicated Linux repository instead of shipping a single combined patch. The kernel can be built with Rust together with ThinLTO, and the `nvidia-580xx` modules are now prebuilt for our kernels.
* **GCC** – We tuned branch misprediction costs for modern Intel and AMD CPUs and backported an x86 fix that lets GCC use profile data to unroll larger loops.
* **LLVM** – We now build LLVM, Clang and `llvm-bolt` from one PKGBUILD. We also backported instruction scheduling fixes for AMD Zen 3 and Zen 4.
* **Compression** – On x86-64-v3, `lz4 -d` ran up to 21% slower than the generic build because Clang vectorized the XXH32 checksum loop. We closed the gap by backporting a fix that keeps that loop scalar. We also fixed the xxHash vectorization setting in `zstd` and optimized 7-Zip's Deflate decoder for `znver4`.
* **Memory management** – `systemd-oomd` is back! After we removed it last year, it returned with a new configuration that acts on swap usage without killing your entire desktop session.
* **System tuning** – Writeback is now capped on slow disks and USB drives, REISUB works out of the box, and the wireless regulatory domain is set automatically based on your timezone.
* **Power saving** – On Intel hybrid CPUs, our improved `intel-lpmd` now follows your power profile out of the box. TuneD with dedicated CachyOS profiles is available as an alternative to `power-profiles-daemon`.

### Profile-guided optimization

One of our biggest projects this year was improving how we build the packages you use every day. With **profile-guided optimization (PGO)**, we run a specially built version of a program and feed the results back to the compiler. What we run matters. For example, we now train Git on a tree with around 70,000 files so the compiler sees how Git handles large repositories.

We compared builds with and without PGO on a Ryzen 9 9950X. Several tests measure CPU cycles per operation, including cycles per request for Valkey and nginx. Results vary with the hardware and the work each program does.

* **Valkey** averaged a **26%** gain across our tests, reaching 35% on `LRANGE`.
* **nginx** averaged a **16%** gain with PGO and ThinLTO. Request handling improved by 21–27%, while gzip and TLS workloads gained about 1–3%.
* **SQLite** improved by **7.6%** in memory and **8.7%** on disk in `speedtest1`, and by 6.7% in ClickBench.
* **PHP** now keeps its profile data between build stages. The CLI ran an application workload outside the training set about **5%** faster and `bench.php` 8% faster.
* **Shells** – Fish gained **16.7%** on average, including a 9.4% gain at startup with the CachyOS configuration. Bash gained up to **17%** on pure Bash scripts.
* **Git** gained **3–6%** on `blame`, `diff` and `log -p` in the Linux and LLVM repositories.
* **PCRE2** gained **8.2%** on average across 16 regular expression tests using the same Clang and LTO settings in both builds.
* **Compression** – We measured a **3.3%** gain for gzip and **3.5–3.8%** for zlib-ng across its native and zlib-compatible APIs. We also added an AVX2 training pass for x86-64-v3 builds on AVX-512 machines.

On an **MSI Claw**, we compared the new builds of two command-line tools with our previous x86-64-v3 packages. With Clang, ThinLTO and PGO, **[jq](https://github.com/CachyOS/CachyOS-PKGBUILDs/commit/794c3d2e799f112ecb638defc799b8404c1dd852)** gained **44.1%** in geometric mean throughput across seven workloads. With GCC PGO, **[gawk](https://github.com/CachyOS/CachyOS-PKGBUILDs/commit/3b31e16ec6500852531435b7882ea5970abe051e)** gained **10.5%** across four workloads.

We also tested **[SVT-AV1](https://github.com/CachyOS/CachyOS-PKGBUILDs/commit/03202d6ffd4c811f4bde354cb564aea56df15f89)** on the Claw. Switching from GCC with PGO to Clang with ThinLTO and PGO improved median encoding throughput on the *Bosphorus* clip by **7.1%** at preset 5, 5.1% at preset 8 and 5.4% at preset 10. On the 10-bit *Beauty* clip, the gain was 0.9% at preset 8.

We added PGO and ThinLTO to PostgreSQL and MariaDB, expanded training for Node.js and ripgrep, and corrected how Zsh, xz and zstd use their profiles.

We made LLVM's training more reliable by keeping function addresses stable across runs. The build now accepts a profile only if LLVM can identify the target function for at least **90%** of recorded indirect calls.

In a separate **Python** test, linking the interpreter statically against `libpython` improved performance by **7.9%** on average across 35 `pyperformance` benchmarks compared with dynamic linking. Both builds used extended PGO and LTO. The largest gain was 36% in `spectral_norm`.

### Recovery & Boot

* **cachyos-recovery** – You can start our [recovery environment](https://wiki.cachyos.org/features/cachyos_recovery/) from your bootloader or directly from UEFI. With a read-only snapshot of your Btrfs root subvolume, you can try the snapshot with a temporary writable layer before deciding whether to roll back. Recovery works independently of Snapper, supports LUKS and can be signed for Secure Boot with `sbctl`.
* **cachyos-drm-awaiter** – Replaces early KMS and `nvidia-module-loader`. It waits for any GPU driver to load before the display manager starts and shows a QR code if the driver fails to load.
* **Clean snapshot** – On Btrfs installations with `cachyos-snapper-support`, the installer creates a snapshot of the fresh system and keeps it out of automatic cleanup.
* **Limine** – Now the default bootloader for the Desktop Edition (and for the Handheld Edition, with automatic snapshots).

### Installer

* **Reworked installer** – Bootloader selection is now built directly into the installer, the architecture is detected before the base install (saving around 1 GB of downloads), and the installer prevents continuing if the EFI partition is too small.
* **Disk encryption** – Calamares now aligns the start and end of new LUKS partitions to 4 KiB boundaries to prevent formatting errors with `cryptsetup`.
* **Recovery** – The development version of Calamares now installs CachyOS Recovery by default.
* **Desktop previews** – The desktop selection now shows animated previews for major desktops, so you know what you get before you choose. The slideshow during the installation is now drawn and animated in QML instead of showing static images.
* **New desktops** – Added **MangoWM** and **CachyOS Hyprland Noctalia**, switched **Niri** to [Noctalia](https://github.com/noctalia-dev/noctalia-shell), and added dedicated Noctalia variants for **MangoWM** and **Niri** later in the year.
* **Plasma Login Manager** – Plasma installations and the Live ISO now use Plasma Login Manager instead of SDDM, and the Live ISO runs on **Wayland**.
* **New backend** – Calamares is moving step by step to `gucc`, the shared installer library powering our CLI installer.
* **CLI Installer** – The CLI installer was largely rewritten this year, with a typed installer state, clearer error handling and passwords redacted from its logs. It can run fully unattended from a config file, which is validated before anything is touched. LUKS and LVM handling for the bootloader was reworked, ZFS gained headless and encrypted root support, and custom package groups can now be supplied through your own net-profiles.

### Package Management

* **CachyOS Package Installer 2.0** introduced a redesigned interface and opt-in support for AUR packages, Flatpaks and AppImages. You can review PKGBUILDs and install scripts in the app, with static analysis flagging suspicious lines before each build.
* **[Package Installer 2.1](https://github.com/CachyOS/packageinstaller/releases/tag/v2.1.0)** lets you select several packages to install or remove together, review replacements, resolve conflicts and choose optional dependencies. You can approve AUR builds individually and run them in a batch. For supported AUR `-git` packages, the installer also detects new upstream commits even when the AUR version stays the same. You can now follow your desktop's color scheme or create your own theme.
* **Cachy-Update** – Now enabled by default on GNOME and KDE Plasma, and rebased onto Arch-Update v4 with a systray applet rewritten in Rust.
* **pacman** – Scriptlets and hooks now run with network isolation by default.
* **Mirrors** – Our [mirror status page](https://packages.cachyos.org/mirrors) shows when each mirror last synced. `cachyos-rate-mirrors` now uses our mirrorlist API for ranking. We welcomed mirrors in Russia, Sweden, Canada, Hungary, South Korea, India, Switzerland, Georgia and the US. We also added a geographic mirror at `download.cachyos.org` that falls back to our CDNs.

### Gaming, Graphics & Hardware

* **Easy Anti-Cheat** – CachyOS now supports **Easy Anti-Cheat Linux v2** for games that enable Linux support (requiring Secure Boot, TPM 2.0 and IOMMU). We ship a dedicated `linux-cachyos-eac` kernel signed with the CachyOS key, a signed `systemd-boot`, and prebuilt NVIDIA (`nvidia-open` and `nvidia-580xx`), ZFS and `r8125` modules. The `eac-setup` script prepares the Secure Boot chain for `systemd-boot`, Limine and rEFInd (GRUB is experimental), and `eac-status` verifies it. Your normal boot entries stay untouched, so you only boot the EAC kernel when you want to play. See the [Easy Anti-Cheat guide](https://wiki.cachyos.org/configuration/easy_anti_cheat/).
* **Proton-CachyOS** – Added FSR 4 ML Frame Generation on RDNA 3 and RDNA 4, `d7vk` support and DualSense haptic feedback, and removed a long-standing patch that degraded 1% low FPS. `proton-cachyos-slr` is now the default in `cachyos-gaming-meta`, and the native build (`proton-cachyos-native`) is now WoW64-only.
* **chwd** – Resolves driver conflicts on multi-GPU systems, significantly reduces the initramfs size for NVIDIA dGPUs, configures fingerprint readers for `sudo`, and features a `kernel-manager` backend rewritten in Rust.
* **NVIDIA Kepler** – `nouveau-fw` is now installed for older NVIDIA cards, enabling VA-API support.
* **ananicy-rules** – Thanks to our community, the number of process priority rules grew from around 1,600 to **15,800** this year. Most of the new rules are for games.

### CachyOS-Welcome

* **Easy Anti-Cheat** – The new **Set up Easy Anti-Cheat** button launches `eac-setup`. It appears when the script is installed and the system has booted in UEFI mode.
* **DNS privacy** – Added DNS over HTTPS and DNS over QUIC through `blocky`, with latency testing and automatic selection of the fastest server.
* **New tools** – One-click **WinBoat** installation for running Windows apps in a Docker VM, a VRAM management toggle for AMD and Intel GPUs, and a dedicated Troubleshooting page.
* **Accessibility** – Full keyboard navigation and many new translations.

### Handheld Edition

* Replaced `gamescope-session-plus` with **`gamescope-session-cachyos`**, forked from Valve's `gamescope-session`, enabling firmware updates for Steam Deck and Lenovo Legion Go.
* Switched to Plasma Login Manager and merged the Handheld Edition installer with the Desktop Edition installer.
* Improved detection of the ASUS ROG Ally and MSI Claw by matching their board names. We're also working on a dedicated `intel-lpmd` power profile for MSI Claw models with Intel Panther Lake processors.

### Server Edition

* The first **CachyOS Server Edition** images are available on [GitHub Releases](https://github.com/CachyOS/Server-Edition/releases/latest). We provide cloud and VM images (`.qcow2`, `.raw.zst`) and container root filesystems for Proxmox LXC, Incus and Docker/Podman.
* You can choose between generic x86-64, x86-64-v3, x86-64-v4 and `znver4` for AMD Zen 4/5 servers.
* The cloud and VM images ship `linux-cachyos-server` and the new `cachyos-server-settings` with BBR3, server I/O schedulers and tuned memory defaults. They boot on both BIOS and UEFI hosts and use `cloud-init` for initial setup. You can import them on Hetzner Cloud, DigitalOcean and Proxmox.
* For bare-metal servers, the CLI installer includes **Minimal Server**, **Web Server** (nginx), **Container Host** (Docker) and **Cockpit Managed Server** profiles. The [online profile list](https://github.com/CachyOS/New-Cli-Installer/blob/master/server-profiles.toml) adds **VPN Server** (WireGuard and Tailscale) and **Development Host** for remote development and builds. The installer sets up your SSH keys, opens the ports your profile needs in the firewall and boots into a headless system.

### More Ways to Run CachyOS

* **WSL** – CachyOS now provides an image for the Windows Subsystem for Linux – see the [CachyOS on WSL guide](https://wiki.cachyos.org/virtualization/wsl/).
* **Docker** – Added a [`cachyos/distrobox`](https://hub.docker.com/r/cachyos/distrobox) image for Distrobox.

### Website & Wiki

* The website received a full redesign with a new palette, a reworked download page and ISO downloads served through Cloudflare R2. We also published a [Trademark Policy](https://wiki.cachyos.org/policy/trademark_policy/) for the CachyOS name and logo.
* We added the files for an [OpenPGP Web Key Directory (WKD)](https://github.com/CachyOS/website/pull/97) to the website repository. WKD lets mail clients find public keys by email address.
* Our translators brought the wiki to near-complete coverage in **13 languages** in addition to English. Bulgarian, Greek, Japanese, Korean, Portuguese and Simplified Chinese joined this year. French grew from 26 to 51 pages, alongside updates to Czech, German, Polish, Russian, Slovak and Spanish.
* We also reworked the [Gaming guide](https://wiki.cachyos.org/configuration/gaming/) and added guides for Easy Anti-Cheat, [CachyOS Recovery](https://wiki.cachyos.org/features/cachyos_recovery/) and WSL.

## Stats

### Social

* Discord grew to about **51,614 members** (+151.8%).
* Our subreddit grew to about **106,000 members** (+253.3%). Over the past year, you shared 44,300 posts and 573,000 comments. The subreddit received 37.1 million views and averaged 402,000 unique visitors per month.
* Our forum grew to **21,800 members** (+156.5%).

*Growth is measured against the membership figures in [last year's recap](https://cachyos.org/blog/2025-christmas-new-year/).*

### Traffic

From December 24, 2025 through December 23, 2026, CDN77 and Cloudflare delivered **30.88 PB** of data and handled about **15.9 billion requests** between them. That's roughly 2.7 times as much data and 3.4 times as many requests as we reported for January 1 through December 23, 2025. Both years' figures exclude community mirrors.

* **CDN77** delivered **24.07 PB** and handled **9.2 billion requests**. Its top three destinations were the United States (19.7%), Germany (12%) and Brazil (6.8%). Together they accounted for **9.28 PB**, or 38.5% of CDN77 traffic.
* **Cloudflare** delivered **6.81 PB** and handled **6.67 billion requests**. It served **4.04 PB** (59.3%) from cache and saw an average of **253,316 unique IP addresses per day**, with a peak of **390,012**.
* In the 30 days from November 24 through December 23, Cloudflare delivered **1.22 PB** and handled **490 million requests**.

The **ROKFOSS PROJECT** joined our mirror network in April. Its operators reported **2.41 PB** of traffic from November 1 to December 1. Using their estimate of 2.1 PB per month for the remaining days, we put traffic from their South Korean mirrors at **about 15.7 PB** from May 13 through December 23.

That brings the estimated total for CDN77, Cloudflare and ROKFOSS to **46.6 PB**.

Our [mirror network](https://packages.cachyos.org/mirrors) now spans **42 endpoints** worldwide. Since many community mirrors don't provide traffic statistics, the actual amount of data delivered across the entire network is likely considerably higher.

### Downloads

From December 24, 2025 to the morning of December 23, 2026, [our download tracker](https://iso-stats.cachyos.org/) recorded **2,015,760 direct ISO download attempts**. Of those, **1,920,315** were for the Desktop Edition and **95,445** for the Handheld Edition. May was our busiest month with **222,960** attempts.

The tracker counts each click on **Direct**, even if the transfer never finishes. We have no data for February 3 through 14, so the total excludes those days.

[SourceForge](https://sourceforge.net/projects/cachyos-arch/files/) recorded **279,093 downloads** across all project files over the same period. Adding those file downloads to the direct ISO download attempts brings the total to **nearly 2.3 million**.

## What's Next?

In 2027, one of our main priorities is making the **Server Edition** easier to deploy. We want to work with hosting providers so you can select a CachyOS image directly when creating a server. We'll also keep tuning the packages and defaults for web servers, databases and containers.

We'll also spend more time on the **Handheld Edition**. We want to support more devices, tune power management for each model and make switching between Game Mode and the desktop more reliable.

Beyond that, we hope to partner with **OEMs** to offer CachyOS preinstalled on their devices.

Of course, we will also keep moving the installer to our new shared backend and continue our PGO, AutoFDO and Propeller optimizations.

## A Heartfelt Thank You

None of this would have been possible without you. Whether you have been with us for years, joined us as a sponsor, or installed CachyOS for the very first time this month, you are the engine behind CachyOS.

Thank you for testing, reporting, translating, donating, and pushing the boundaries of Linux performance with us.

From the entire CachyOS Team, we wish you a Merry Christmas, a relaxing holiday season, and a happy, high-performance New Year. We can't wait to show you what we have cooking for 2027!

**— The CachyOS Team**
