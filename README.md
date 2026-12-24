# Hi, I'm Wojciech Kołłątaj 👋

**Linux · Networking · IT Support · Infrastructure · Security**

I troubleshoot, maintain and document Linux workstations and network infrastructure. I focus on practical diagnostics, reliable operations, automation, access control and recovery, with explicit test criteria and rollback plans.

## Featured projects

| Project | Problem and engineering work | Evidence |
| --- | --- | --- |
| [Advanced ASUS Edge Gateway & Zero-Trust Lab](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure) | Secure remote access, recursive DNS, firewall policy, centralized monitoring and controlled upgrades on ASUS TUF-AX5400 | [Guided tour](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/blob/main/docs/START-HERE.md) · [Current status](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/blob/main/PROJECT-STATUS.md) |
| [Fedora Workstation Setup](https://github.com/wojko6/fedora-workstation-setup) | Reproducible workstation configuration, troubleshooting, localization, desktop integration and disaster recovery | [Project status](https://github.com/wojko6/fedora-workstation-setup/blob/main/PROJECT-STATUS.md) · [Recovery](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/DISASTER-RECOVERY.md) |
| [OPNsense + MikroTik Segmentation Lab](https://github.com/wojko6/OPNsense-MikroTik-Segmentation-Lab) | Routed network segmentation, stateful firewall rules, NAT, DHCP and restricted management in GNS3 | [Validation](https://github.com/wojko6/OPNsense-MikroTik-Segmentation-Lab/blob/main/docs/VALIDATION.md) |

### Selected results

- **ASUS Edge, November 20:** cross-built Entware syslog-ng 4.13.0-1 for ARMv7 and completed an attended 4.12.0-3 → 4.13.0-1 upgrade. The service ran with preserved configuration and a marked message reached Loki/Grafana. Downgrade, replay, reboot persistence, extended soak and full mTLS regression were not tested. [Engineering record](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/blob/main/docs/worklog/2026-11-20.md).
- **Fedora:** controlled physical Fedora 44 → 45 migration, KDE/Wayland, version-aware localization and local AppBay/Krema integration. Fedora 44/GNOME remains the last accepted reproducible restore baseline; Fedora 45/KDE clean-room restore is HOLD. [Upgrade worklog](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/WORKLOG-2026-11-10.md) · [AppBay/Krema](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/kde-appbay-krema-launchpad-2026-11-11.md).
- **Browser efficiency lab:** bounded hardware-decoding tests and memory measurements on Fedora, with remaining security/compatibility questions explicitly recorded. [November 28 evidence](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/labs/browsers/results/2026-11-28-brave-origin-efficiency.md).
- **Network lab:** verified Internet connectivity for the downstream MikroTik network while access to the trusted management LAN was blocked as designed. [Test evidence](https://github.com/wojko6/OPNsense-MikroTik-Segmentation-Lab).

## Open-source contributions

**21 authored and merged pull requests across 6 upstream repositories, plus 1 credited co-authorship** (as of December 24, 2026).

My upstream work focuses on internationalization, Polish localization, UI feedback, and scoped integration improvements.

| Project | Contribution | Verified evidence |
| --- | --- | --- |
| [Serein](https://github.com/ViceVerse-cz/Serein) | Fluent localization, native tray and runtime settings, sign-in, slash commands, voice feedback, Polish calendar and date handling, Polish Hunspell spell-checking and ISO-8859-2 dictionary decoding | 8 merged PRs: [#1189](https://github.com/ViceVerse-cz/Serein/pull/1189), [#1236](https://github.com/ViceVerse-cz/Serein/pull/1236), [#1530](https://github.com/ViceVerse-cz/Serein/pull/1530), [#1533](https://github.com/ViceVerse-cz/Serein/pull/1533), [#1581](https://github.com/ViceVerse-cz/Serein/pull/1581), [#1592](https://github.com/ViceVerse-cz/Serein/pull/1592), [#1596](https://github.com/ViceVerse-cz/Serein/pull/1596), [#1606](https://github.com/ViceVerse-cz/Serein/pull/1606). PRs #1530, #1533 and #1581 are credited in [nightly .141](https://github.com/ViceVerse-cz/Serein/releases/tag/v1.0.0-nightly.20261223.141) (pre-release). #1592 is credited in [nightly .142](https://github.com/ViceVerse-cz/Serein/releases/tag/v1.0.0-nightly.20261223.142) (pre-release). The .142 tag excludes [#1596](https://github.com/ViceVerse-cz/Serein/compare/38c29e6fa5125c966d5457ea03276311a3ea00bd...v1.0.0-nightly.20261223.142) and [#1606](https://github.com/ViceVerse-cz/Serein/compare/40be06c9c4f06a09a10149131fc9582f1e442cbd...v1.0.0-nightly.20261223.142). |
| [Nexus Launcher](https://github.com/domsvoboda/nexus-launcher) | Polish and native UI localization, language-specific Xbox achievement caches, Microsoft sign-in locale | 4 merged PRs: [#745](https://github.com/domsvoboda/nexus-launcher/pull/745), [#775](https://github.com/domsvoboda/nexus-launcher/pull/775), [#777](https://github.com/domsvoboda/nexus-launcher/pull/777), [#784](https://github.com/domsvoboda/nexus-launcher/pull/784). [0.6.4 release credit](https://github.com/domsvoboda/nexus-launcher/releases/tag/native-v0.6.4) for achievements and sign-in. After 0.6.4, #784 merged into develop and the maintainer integrated all eight commits into main via [`d563ba42`](https://github.com/domsvoboda/nexus-launcher/commit/d563ba420b1a903245b21117a13d69b699dfd9fe). |
| [Nexus Backend](https://github.com/domsvoboda/nexus-backend) | Locale-aware support for Xbox achievement text and Microsoft sign-in | 2 merged PRs: [#58](https://github.com/domsvoboda/nexus-backend/pull/58), [#59](https://github.com/domsvoboda/nexus-backend/pull/59), included in [0.2.24](https://github.com/domsvoboda/nexus-backend/releases/tag/nexus-backend-v0.2.24). |
| [Heronite](https://github.com/RafaelGoulartB/Heronite) | Polish localization, clearer software and Scoop descriptions, and revised browser, font and GPU labels | 3 merged PRs: [#651](https://github.com/RafaelGoulartB/Heronite/pull/651), [#720](https://github.com/RafaelGoulartB/Heronite/pull/720), [#727](https://github.com/RafaelGoulartB/Heronite/pull/727). [v2.3.0](https://github.com/RafaelGoulartB/Heronite/releases/tag/v2.3.0) credits the Polish translation. [v2.4.0](https://github.com/RafaelGoulartB/Heronite/releases/tag/v2.4.0) includes #651 and predates #720 and #727. |
| [OpenXplorer](https://github.com/AKolenda/openxplorer) | Added 18 Polish messages for archive, startup and related options, then 111 more entries to complete the Polish catalog at the reviewed revision | 2 merged PRs. [v2.1.9](https://github.com/AKolenda/openxplorer/releases/tag/v2.1.9) credits [#643](https://github.com/AKolenda/openxplorer/pull/643) and [v2.1.10](https://github.com/AKolenda/openxplorer/releases/tag/v2.1.10) credits [#645](https://github.com/AKolenda/openxplorer/pull/645). Both changes are in v2.1.10. |
| [KVitals](https://github.com/yassine20011/kvitals) | Polish localization and broader i18n coverage; 244 translated messages, including 60 new entries, across 9 source files, followed by the Polish GPU memory (VRAM) threshold label (245 translated messages) | 2 merged PRs: [#136](https://github.com/yassine20011/kvitals/pull/136), [#141](https://github.com/yassine20011/kvitals/pull/141). Latest checked release [v3.4.0](https://github.com/yassine20011/kvitals/releases/tag/v3.4.0) predates both merges; distribution availability remains unverified. |
| [Helium](https://github.com/imputnet/helium) | Polish translation review; credited co-authorship | [Merged PR #2529](https://github.com/imputnet/helium/pull/2529) · [co-authored commit](https://github.com/imputnet/helium/commit/d7482b6d2315a0a8e10ffeaf3d64e325b5eaf474). |

[All authored and merged upstream PRs](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Awojko6+-user%3Awojko6&type=pullrequests)

The original [Serein catalog validation](https://github.com/ViceVerse-cz/Serein/pull/1189) covered 2,817/2,817 message IDs and passed 22,536 formatting cases at the tested revision.

Merge status, release availability and runtime validation are tracked separately. Contributions are scoped to the linked upstream work; application ownership is not implied. AI-assisted review is paired with documented validation and human acceptance where applicable.

## Current engineering work and labs

These local tests and experiments do not establish general production readiness or a public source release.

- **OpenXplorer (December 20):** Fedora R5 (2.1.6) is the recorded local installation, in maintenance. Cargo check/RPM/SRPM, launch and bounded visual acceptance were reported; full regression was not repeated, file operations and rollback are NOT_TESTED, source-to-package provenance remains HOLD. Upstream 2.1.10 is distinct from this local baseline. [Fedora project status](https://github.com/wojko6/fedora-workstation-setup/blob/main/PROJECT-STATUS.md).
- **Historical OpenXplorer R4.2 (December 13):** local Fedora R4.2 RPM installation and bounded context-menu acceptance confirmed; maintenance mode. No general deployment or public source release is claimed. R4.2 rollback, Meta+E and pinned icon were not separately requalified. [Fedora project status](https://github.com/wojko6/fedora-workstation-setup/blob/main/PROJECT-STATUS.md).
- **Historical OpenXplorer R3 (December 7):** local Fedora r3 deployment and file-manager migration accepted within the operator-tested scope; maintenance mode. The laboratory matrix passed 160/160 before deployment, and later default-handler migration passed 5/5 bounded checks. Shared KDE bus, full regression and actual rollback launch remain unqualified. The earlier Finder experiment is discontinued. No general deployment or public source release is claimed.
- **Graphite Desktop:** cross-toolkit integration deferred; the earlier Graphite Finder experiment is discontinued.
- **[Homelab Control Center](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/tree/main/experiments/fedora/homelab-control-center-v0.1):** manually launched, loopback-only read-only telemetry dashboard. V0.3 source merged; later experiments remain [draft](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/338), not permanently deployed.
- **[Local AI coding-agent security lab](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/blob/main/docs/worklog/2026-10-26.md):** Ollama/Qwen, allowlisted host tools, isolated Podman, SELinux and independent semantic test gates. Bounded control and injected-input tests passed 16/16 each; other trials exposed reliability issues. [C.63 source record](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/347), no model production-action authority.
- **ORCA + OpenCode local-agent lab (December 7):** local inference and WordCraft CLI/MCP document operations passed in bounded tests, including supervised editing and source preservation. A smaller tool catalog reduced initial context consumption; fast editing remained partial, exact output equivalence failed in that trial, and autonomous editing failed under resource pressure. A deterministic document adapter is under qualification. Runtime isolation remains partial, independent audit pending; production and deployment HOLD.

## Technical toolkit

- **Systems:** Fedora Linux, GNOME, KDE Plasma, Wayland, systemd, SELinux, Secure Boot, Btrfs, Restic
- **Networking:** TCP/IP, routing, DNS/DNSSEC, DHCP, NAT, iptables/nftables, Tailscale, OPNsense, MikroTik
- **Monitoring and diagnostics:** Wireshark, tshark, tcpdump, syslog-ng, Grafana, Loki, Alloy, VictoriaMetrics
- **Automation and labs:** Bash, Python, Git, GitHub Actions, Podman, QEMU, GNS3, VirtualBox, VMware

## Opportunities and contact

I'm interested in **IT Support / Help Desk, junior system or network administration, infrastructure operations and entry-level security roles**. My portfolio emphasizes troubleshooting real systems, reproducible procedures, safe changes and clear evidence.

- **GitHub:** [github.com/wojko6](https://github.com/wojko6)
- **Email:** wojtekkotaj6@gmail.com

*Technical claims are scoped to the linked project documentation and dated validation results. Lab prototypes and proposed changes are not presented as production features.*
