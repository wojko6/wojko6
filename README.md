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
| [KVitals](https://github.com/yassine20011/kvitals) | Polish localization and expanded internationalization coverage; 244 translated messages, including 60 new entries, across 9 source files | [Merged PR #136](https://github.com/yassine20011/kvitals/pull/136) — December 2, 2026; release availability not yet verified |
| [Serein](https://github.com/ViceVerse-cz/Serein) | Polish Fluent catalog completion and refinement; 2,817/2,817 message IDs covered at the tested revision, 22,536 formatting cases passed in local validation | [Merged PR #1189](https://github.com/ViceVerse-cz/Serein/pull/1189) |
| Serein | Two missing Polish favorite GIF search strings | [Merged PR #1236](https://github.com/ViceVerse-cz/Serein/pull/1236) |
| [Helium](https://github.com/imputnet/helium) | Polish translation review suggestions, credited as co-author in the maintainer's review batch | [Merged PR #2529](https://github.com/imputnet/helium/pull/2529) · [credited commit](https://github.com/imputnet/helium/commit/d7482b6d2315a0a8e10ffeaf3d64e325b5eaf474) |

**Selected accepted contributions:** 3 authored and merged pull requests and 1 credited co-authorship across 3 upstream projects.

These are scoped contributions to upstream projects, not ownership of those applications. AI-assisted review is paired with documented validation and human acceptance where applicable.

## Current engineering labs

Experimental work, not production deployments or standalone public source releases:

- **Graphite Desktop / OpenXplorer:** shared desktop design, Rust/GTK4 file-manager localization and context-menu refinement, staged KDE integration. The November 30 LAB checkpoint reports 2,922 audited Polish keys, 8/8 bounded operator GUI acceptance and 17/17 packaging checks using stubs. Real private-bus integration, portals and migration remain unverified. [Dated engineering record](https://github.com/wojko6/fedora-workstation-setup/blob/5c9c7e2040c97a036a508e13ed9806488283790e/docs/WORKLOG-2026-11-30.md) · [Documentation PR #77](https://github.com/wojko6/fedora-workstation-setup/pull/77). Finder remains the current default.
- **[Homelab Control Center](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/tree/main/experiments/fedora/homelab-control-center-v0.1):** manually launched, loopback-only read-only telemetry dashboard. V0.3 source merged; later experiments remain [draft](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/338), not permanently deployed.
- **[Local AI coding-agent security lab](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/blob/main/docs/worklog/2026-10-26.md):** Ollama/Qwen, allowlisted host tools, isolated Podman, SELinux and independent semantic test gates. Bounded control and injected-input tests passed 16/16 each; other trials exposed reliability issues. [C.63 source record](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/347), no model production-action authority.
- **ORCA + OpenCode local-agent lab (December 6):** integrated ORCA 1.4.292 and OpenCode 2.4.5 with a locally hosted Qwen 3.5 9B model through llama.cpp, then connected WordCraft MCP. Verified local agent execution, a real MCP command-catalog tool call, and read-only analysis of a synthetic DOCX document (headings, table and document metadata). Document editing/export, parallel agents and long-running stability remain untested. Experimental workstation lab; not a production deployment.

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
