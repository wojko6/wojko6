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

| Upstream project | Contribution | Status |
| --- | --- | --- |
| [KVitals](https://github.com/yassine20011/kvitals) | Polish localization and expanded internationalization coverage; 244 translated messages, including 60 new entries, across 9 source files | [Merged PR #136](https://github.com/yassine20011/kvitals/pull/136) — December 2, 2026; latest checked GitHub release v3.4.0 predates the merge; distribution availability remains unverified |
| [Serein](https://github.com/ViceVerse-cz/Serein) | Polish Fluent catalog completion and refinement; 2,817/2,817 message IDs covered at the tested revision, 22,536 formatting cases passed in local validation | [Merged PR #1189](https://github.com/ViceVerse-cz/Serein/pull/1189) |
| Serein | Two missing Polish favorite GIF search strings | [Merged PR #1236](https://github.com/ViceVerse-cz/Serein/pull/1236) |
| [Helium](https://github.com/imputnet/helium) | Polish translation review suggestions, credited as co-author in the maintainer's review batch | [Merged PR #2529](https://github.com/imputnet/helium/pull/2529) · [credited commit](https://github.com/imputnet/helium/commit/d7482b6d2315a0a8e10ffeaf3d64e325b5eaf474) |

**Selected accepted contributions:** 3 authored and merged pull requests and 1 credited co-authorship across 3 upstream projects.

These are scoped contributions to upstream projects, not ownership of those applications. AI-assisted review is paired with documented validation and human acceptance where applicable.

## Current engineering work and labs

Bounded local acceptance and experimental work are distinguished from general production readiness and public source releases:

- **OpenXplorer (December 13):** local Fedora R4.2 RPM installation and bounded context-menu acceptance confirmed; maintenance mode. No general deployment or public source release is claimed. R4.2 rollback, Meta+E and pinned icon were not separately requalified. [Fedora project status](https://github.com/wojko6/fedora-workstation-setup/blob/main/PROJECT-STATUS.md).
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
