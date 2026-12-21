# Cybersecurity Portfolio

**Cybersecurity and penetration-testing student | Linux security · Network segmentation · Python · Security verification**

This repository documents selected work from my cybersecurity studies and independent homelab projects. My focus is on implementing security controls, testing whether they behave as intended, and documenting both the results and their limitations.

**Start here:** [Firewall Policy Verification](firewall-verification/README.md) · [RouterVM v2](projects/routervm-v2.md) · [Linux Hardening](linux-hardening/README.md)

All work is presented as educational or personal technical experience, not professional employment.

## Featured cybersecurity work

| Project | Technical focus | Documented results |
| --- | --- | --- |
| **[Firewall Policy Verification](firewall-verification/README.md)** | Python, nftables, network security testing | 14 passing live checks, four isolation timeouts corroborated by firewall counters, and no recorded failures in the documented test run. |
| **[RouterVM v2 — Alpine Network Security](projects/routervm-v2.md)** | Alpine Linux, KVM/libvirt, nftables, DHCP/DNS, controlled recovery | Seven-zone baseline documented; Study/Dev services and scoped host-reboot recovery verified. Separate validation-VM tests demonstrated counter-backed directional DROP enforcement. |
| **[Linux Mint Security Assessment & Hardening](linux-hardening/README.md)** | Linux hardening, auditing, system integrity | Lynis hardening index improved from 70 to 76; selected audit and kernel settings verified. |
| **[Fedora Portable Homelab](projects/portable-homelab.md)** | KVM/libvirt, LUKS2, BitLocker, UFW, firewalld, workload separation | Portable virtualization environment with selected encryption, routing and security controls verified; comprehensive isolation and restore testing remain incomplete. |

**Historical networking case study:** [Debian RouterVM — Network Segmentation](router-vm/README.md) — routing, NAT, DHCP/DNS and nftables; permitted connectivity and LAN3 isolation tested, including a reproducible firewall counter increase. This is separate from RouterVM v2.

## Software and engineering projects

| Project | Technical focus | Documented results |
| --- | --- | --- |
| **[APIWeave — API & Web Data Inspection Toolkit](https://github.com/Jontelicious/apiweave)** | Python CLI, HTTP and OpenAPI inspection, offline JSON comparison | Public v1.8.1 release with synthetic examples. The release notes record 151 passing regression tests and an isolated wheel build and installation check. |
| **[Cross-Agent Code Review](ai-agent-evaluation/README.md)** | Python, secure input handling, automated testing, AI-agent evaluation | Cross-review uncovered defects missed by initial passing tests; final independent verification recorded 20 passing tests. |
| **[TranscriptForge — Local-First Lecture Transcription](projects/transcriptforge.md)** | Python, local ASR, resumable processing, evidence reconciliation, llama.cpp | Processed a 137.6-minute lecture with provenance and uncertainty tracking; proposal-only local inference and synthetic tests documented. Recognition accuracy improvements on natural lectures remain unverified. |
| **[Bastion for Herdr — Community Edition](projects/herdr-bastion.md)** | JavaScript, Linux desktop customization, secure development practices, AI-assisted review | Public v1.0.0; five reported passing regression suites, live Mint verification and guarded Git fallback. Remote and Fedora compatibility remain unverified. |

Results describe the specific documented configurations and test runs. They do not establish comprehensive security assurance or imply that all subsequent configurations were tested.

## Homelab infrastructure

I maintain two separate Linux virtualization environments for cybersecurity coursework and technical experimentation.

### Linux Mint — primary homelab

The permanent Linux Mint environment uses KVM/QEMU, libvirt and virt-manager.

Its documented work includes:

- An original Debian RouterVM with routing, NAT, DHCP/DNS and segmented virtual networks.
- Firewall policy implementation and independent connectivity verification.
- Linux host hardening and system auditing.
- A separate Alpine-based RouterVM v2 implementation undergoing bounded validation.

**Documentation:** [Debian RouterVM](router-vm/README.md) · [Firewall Verification](firewall-verification/README.md) · [RouterVM v2](projects/routervm-v2.md)

### Fedora KDE — portable homelab

The separate Fedora laptop provides a portable environment for coursework and demonstrations.

Documented components include:

- A temporary Debian RouterVM fallback for selected guest connectivity.
- Kali PentestVM with vulnerable-lab forwarding controls.
- An encrypted PrivateVM with host and guest firewall protections.
- A Windows 11 MalwareVM with BitLocker, FLARE-VM tooling and an offline configuration.

Host storage encryption, virtual networking, guest security controls and isolation testing are documented separately. A configured control is not automatically treated as a completely verified security boundary.

**Documentation:** [Portable Homelab Case Study](projects/portable-homelab.md)

**The Fedora environment does not replace the Linux Mint deployment.** Each host has independent configurations, storage, networks and verification requirements.

## Education and learning

I am studying cybersecurity and penetration testing in Sweden. The repository documents practical work alongside structured training.

- **[TryHackMe — Cyber Security 101](certifications/tryhackme-cyber-security-101.md):** Completed on 22 October 2026, with 45 hours and 23 minutes recorded on the completion certificate.
- **[TryHackMe — Jr Penetration Tester](training/tryhackme-jr-penetration-tester.md):** In progress; last verified at 31% on 9 December 2026. See the dated training record for completed modules, individual rooms and subsequent checkpoints.

The Cyber Security 101 credential is a **learning-path completion certificate**, not the separate SEC1 professional certification.

[TryHackMe profile](https://tryhackme.com/p/macfarlane.jonathan)

## Technical skills and tools demonstrated

| Area | Technologies and techniques |
| --- | --- |
| Linux security | Linux Mint, Fedora, systemd, sysctl, Lynis, auditd, AIDE |
| Networking | IPv4 routing, NAT, nftables, dnsmasq, SSH, ICMP, network segmentation |
| Virtualization | KVM/QEMU, libvirt, virt-manager, virtual network bridges |
| Software engineering | Python, CLI development, Git, automated testing, code review |
| Security documentation | Test matrices, evidence preservation, technical reporting, architecture diagrams |
| Security environments | Kali Linux, isolated virtual machines, encryption and firewall controls |

These tools appear in documented educational or personal projects. Their inclusion is not a claim of professional-level expertise in every technology.

## Documentation approach

Each technical case study aims to explain:

1. The problem and intended objective.
2. The relevant environment and implementation.
3. Security assumptions and design decisions.
4. Testing methods and observed evidence.
5. Results, limitations and lessons learned.

Historical observations are labeled by environment and date. Successful individual checks are not generalized into claims of complete security.

[Technical case-study template](templates/technical-case-study.md)

## Current work and limitations

- RouterVM v2 has verified selected Study/Dev services, host-guard persistence and controlled recovery. Complete production seven-zone forwarding enforcement, additional recovery scenarios and independent backup restoration remain unverified.
- Fedora portable security controls require additional negative-path testing and backup/restore validation.
- Network monitoring and detection engineering remain [planned work](network-monitoring/README.md).
- Historical RouterVM and Linux hardening results apply to their documented configurations and dates.

## Responsible and authorized testing

The work documented here was performed in personal environments or within authorized educational activities.

This repository is intended to contain selected, sanitized technical documentation. Credentials, private keys, recovery information, confidential school-lab material and unreviewed operational evidence are excluded from intended publication.

Security findings and exploitation results are reported only to the extent supported by the available evidence.
