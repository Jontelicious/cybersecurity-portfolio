# RouterVM v2 — Alpine Network Segmentation and Recovery

**Project type:** Personal cybersecurity homelab / Network security engineering  
**Environment:** Linux Mint 22.3, KVM/QEMU, libvirt, Alpine Linux 3.24.3  
**Technologies:** nftables, dnsmasq, OpenRC, IPv4/IPv6 networking, systemd, Linux network namespaces, SSH  
**Evidence checkpoints:** 18–20 November and 2 December 2026  
**Status:** Seven-zone deployment baseline accepted; selected services, security controls and recovery verified. Production forwarding qualification remains incomplete.

## 1. Objective and context

RouterVM v2 is a separate Alpine Linux router project developed for my primary Linux Mint cybersecurity homelab.

The objective is to provide purpose-separated networks for educational security testing, software development, personal workloads, malware analysis and restricted administration.

The design prioritizes default-deny security boundaries, predictable recovery, limited management exposure and repeatable verification.

Unlike the original Debian RouterVM used for coursework, RouterVM v2 is a longer-term infrastructure project with seven distinct network roles.

The Fedora laptop's Debian RouterVM fallback is also a separate deployment and is not included in the verification results presented here.

## 2. Technical environment

The production RouterVM v2 is a lightweight Alpine Linux guest running through KVM/QEMU and system libvirt.

| Component | Documented configuration |
| --- | --- |
| Guest operating system | Alpine Linux 3.24.3 |
| CPU | 1 virtual CPU |
| Memory | 512 MiB |
| Virtual disk | 8 GiB qcow2 |
| Firmware | OVMF UEFI |
| Management | Dedicated virtual interface with restricted SSH |
| Firewall | nftables |
| DHCP/DNS | dnsmasq |
| Service management | OpenRC |
| Hypervisor | Linux Mint primary KVM/libvirt host |

The guest disk is not independently encrypted. Host storage and guest-specific protection have different security implications.

### Seven network roles

| Zone | Intended responsibility |
| --- | --- |
| WAN test | Controlled upstream network testing |
| Study | Authorized educational and penetration-testing exercises |
| Dev | Development and coding-agent workloads |
| Private | Separately protected personal workloads |
| Malware | Highly restricted malware-analysis environment |
| Work | Future work-related workloads |
| Management | Router administration |

The recorded production inventory includes seven persistent libvirt network definitions and corresponding RouterVM NIC attachments.

The management network has a dedicated host-side bridge and a restricted SSH endpoint.

**Deployment distinction:** These network definitions and interfaces exist in the recorded baseline. That does not establish that every intended workload has been attached, migrated or comprehensively tested.

## 3. Architecture and security design

### Default-deny routing baseline

RouterVM v2 uses nftables policies to control access to the router and traffic forwarded between network zones.

The documented baseline includes:

- Default-drop INPUT and FORWARD behavior.
- Restricted SSH administration through the management interface.
- Scoped DHCP and DNS INPUT exceptions for Study and Dev.
- Explicit restrictions involving the Malware zone.
- Persistent and effective firewall configuration checks.
- Guest IPv4 and IPv6 forwarding disabled at the accepted deployment baseline.

The disabled-forwarding posture prevents the baseline from being described as a fully operational inter-zone router.

It also creates an important verification distinction: unsuccessful cross-zone traffic with forwarding disabled does not independently establish that nftables would enforce the same restriction once forwarding is enabled.

### Management isolation

The dedicated management network limits administration to the intended interface rather than exposing SSH broadly across the study networks.

Recorded inspections established the configured management-only SSH listener and default-drop firewall behavior.

These observations support the selected management configuration, not comprehensive resistance to management-plane compromise.

### Validation environment

A separate `RouterVM-v2-Validation` guest was used for controlled experiments.

This allowed startup, firewall, forwarding and recovery behavior to be examined without treating the experiments as completed production policy qualification.

Validation results are attributed to the validation guest unless a separate production observation supports the claim.

## 4. Study and Dev DHCP/DNS implementation

On 18 November 2026, the production Alpine guest was configured to provide DHCP and local DNS on the Study and Dev networks.

dnsmasq was registered with OpenRC, and the scoped service configuration was checked.

A controlled guest-reboot sequence was followed by tests using disposable clients.

The recorded post-reboot observations included:

- Successful DHCP leases on both Study and Dev.
- Expected local DNS resolver addresses.
- Lease duration of 43,200 seconds.
- No advertised default gateway.
- Successful local DNS over UDP and TCP.
- REFUSED responses for the selected public DNS query.
- Cleanup of the temporary client resources.

These results establish bounded post-guest-reboot service functionality.

They do not demonstrate internet egress from Study or Dev, since the tested clients did not have an advertised default gateway.

The full post-boot transcript for one intermediate checkpoint was unavailable for independent reconciliation; the subsequent client validation provides separate functional evidence.

## 5. Mint host-reboot recovery

On 19 November 2026, a controlled Linux Mint host reboot tested preservation and recovery behavior.

### Automatic validation-guard restoration

Earlier attempts had found that the host's runtime validation-guard tables did not survive reboot automatically.

A dedicated host systemd service was subsequently enabled to restore and verify the two approved nftables guard tables.

After the November 19 reboot:

- A changed host boot identity was recorded.
- The service journal reported successful restoration.
- Both expected nftables tables matched the required structure.
- Only the two approved tables were added.
- The validation VM and networks remained inactive.
- Existing host firewall and VM protections were preserved within the checked scope.

This resolved the earlier persistence failure for the tested reboot.

It does not prove that every possible alternative libvirt startup path is guarded.

### Controlled production recovery

The seven production networks and Alpine RouterVM were then started manually through a guarded procedure.

The recorded checks confirmed:

- The original Debian RouterVM and AgentVM remained stopped.
- The host validation guards remained intact.
- Management SSH connected.
- Networking, nftables, sshd and dnsmasq were running.
- The intended default-drop policy was loaded.
- Guest IPv4 and IPv6 forwarding remained disabled.
- Expected service listeners and configuration identities matched.

This establishes **guarded manual recovery**, not automatic startup of the production RouterVM.

### Study/Dev functional regression

Disposable Study and Dev clients were tested following the Mint host reboot.

Both obtained the expected DHCP and DNS configuration. Local DNS queries succeeded over UDP and TCP.

Cross-zone ICMP received no replies, but forwarding remained disabled. These results therefore do not independently establish nftables forwarding enforcement.

Earlier failed attempts involving DHCP test-harness permissions were preserved as unsuccessful test executions, not reclassified as production DHCP failures.

Cleanup and host guard checks passed after the successful regression.

## 6. Isolated forwarding-enforcement experiment

On 20 November 2026, a separate experiment tested whether nftables would block Study-to-Dev forwarding when guest IPv4 forwarding was temporarily enabled.

This experiment ran on `RouterVM-v2-Validation`, not the production router.

Disposable clients were attached to two isolated validation networks.

### Verification results

| Check | Study → Dev | Dev → Study |
| --- | --- | --- |
| Local router positive control | 4/4 successful | 4/4 successful |
| Cross-zone ICMP requests | Three sent | Three sent |
| Cross-zone ICMP replies | Zero | Zero |
| Matching nftables DROP counter | 0 → 3 packets | 0 → 3 packets |
| Counter byte increase | 252 bytes | 252 bytes |

The guest's IPv4 forwarding was temporarily enabled under a bounded recovery arrangement, while IPv6 forwarding remained disabled.

The matching DROP counters, paired with the unsuccessful ICMP probes, support actual nftables enforcement for these two directions in the validation environment.

This is stronger evidence than observing unanswered ICMP requests while forwarding is disabled.

### Restoration and cleanup

The experiment revealed an additional kernel-configuration consideration.

Changing the IPv4 forwarding setting also changed the recorded `accept_redirects` value from zero to one.

The setting was explicitly restored, and the complete recorded network sysctl baseline subsequently matched.

The following were also verified:

- Guest forwarding restored to IPv4/IPv6 disabled.
- Original firewall configuration and root crontab identities preserved.
- Temporary guest files removed.
- Disposable host network namespaces and links removed.
- Validation recovery marker disarmed.
- Host firewall guards and existing VM states preserved.
- Selected raw evidence snapshots archived with verified checksums.

These results demonstrate controlled experiment cleanup and baseline restoration at the recorded checkpoint.

They do not establish independently tested recovery from every watchdog or failure condition.

## 7. December 2 deployment baseline

The C9-S milestone accepted the isolated deployment baseline using previously collected technical evidence and configuration reviews.

The accepted scope included seven-zone topology and NIC correlation, restricted management SSH, selected preservation checks, firewall configuration identity and forwarding disabled by default.

### Policy interpretation versus live enforcement

| Verification dimension | Recorded status |
| --- | --- |
| Static directed-path default-deny interpretation | 42/42 |
| Production forwarding-enabled path tests | 0/42 — NOT RUN |
| Separate Study/Dev validation-guest DROP experiment | PASS for two directions |
| Production seven-zone routing readiness | HELD |
| Comprehensive backup restoration | NOT VERIFIED |

The 42 successful static interpretations must not be presented as 42 successful production network tests.

Several production qualification findings remained open, covering independent containment, bridge/IPv6 applicability, forwarding transition and restoration, and disposable client allocation.

A proposed detached testing approach also remained unqualified and was deferred rather than reported as completed.

No production workload migration or live forwarding activation was authorized by this milestone.

## 8. Security considerations and limitations

### Verified or documented outcomes

The existing technical evidence supports:

- A seven-network Alpine RouterVM deployment baseline on Linux Mint.
- Restricted management SSH and observed firewall configuration.
- Study/Dev DHCP and local DNS surviving a guest reboot.
- Automatic restoration of selected host validation guards after a Mint reboot.
- Manually controlled production RouterVM recovery and scoped service tests.
- Counter-backed Study/Dev forwarding DROP enforcement in an independent validation guest.
- Restoration and cleanup of the bounded validation experiment.
- Static default-deny interpretation for 42 directed production-zone paths.

### Outstanding verification

The evidence does not establish:

- Complete live forwarding enforcement across all seven production zones.
- Production readiness for ordinary inter-zone routing.
- All permitted internet or development egress paths.
- Complete Malware-zone isolation across protocols.
- Protection against all startup and host/guest bypass paths.
- Production RouterVM autostart.
- All forwarding-transition and emergency-restoration behavior.
- Independent integrity of the complete backup set.
- Successful restoration of the production router from backup.
- Current operational status after subsequent configuration changes.

### MalwareVM network requirements

The intended Malware zone must support an offline-by-default workload.

Exceptional internet access and file transfer are requirements for future controlled sessions, not established RouterVM v2 capabilities.

Proposed safeguards include explicit authorization, limited destinations, automatic expiry, immediate cutoff, fail-closed restart, auditing and isolation from other workloads and the physical LAN.

These capabilities require separate implementation and validation before they can be described as operating controls.

## 9. Lessons learned

**Configuration evidence is not traffic evidence.** A seven-network topology and a default-drop ruleset do not demonstrate every allowed or prohibited connection path.

**A failed packet probe needs causal interpretation.** Traffic may fail because forwarding is disabled rather than because the intended nftables rule matched.

**Recovery mechanisms require real reboot tests.** A configured systemd service is not equivalent to observing it restore the intended controls after a host restart.

**Network sysctls can interact.** Changing forwarding state can affect other kernel settings, so restoration should compare the complete relevant baseline rather than one value.

**Production and validation environments need separate results.** Positive validation-guest evidence is useful engineering evidence but cannot be generalized to an untested production configuration.

**Operational compatibility is part of security.** Existing Mint virtual machines and school connectivity must remain protected during infrastructure experiments.

## 10. Supporting documentation and future work

### Related public case studies

- [Original Debian RouterVM](../router-vm/README.md)
- [Firewall Policy Verification](../firewall-verification/README.md)
- [Fedora Portable Homelab](portable-homelab.md)

These are separate environments or implementation stages. Their results must not be combined into a single verification claim.

### Evidence provenance

The detailed source material is retained in the private homelab repository and its associated technical evidence records.

It includes the RouterVM v2 architecture, validation-status report, production recovery baseline and dated experiment observations.

Raw terminal logs, internal network identifiers, authentication information and recovery artifacts are not included in this public summary.

### Next validation priorities

1. Finalize the intended allowed and denied workload traffic matrix.
2. Resolve outstanding production containment and disposable-client requirements.
3. Validate selected production forwarding-enabled paths with positive controls and matching firewall counters.
4. Qualify narrowly scoped development egress before admitting workloads.
5. Define and test MalwareVM exceptional network access separately.
6. Verify independent recovery-set integrity and an authorized restoration.

These remain future technical activities, not completed project outcomes.

## Authorization and publication

The project involves personally owned virtualization infrastructure and authorized educational security work.

No penetration testing against third-party networks, malware-network activation, production routing change or new infrastructure operation is implied by this documentation.

The recorded outcomes apply to their specific environments and dates. This case study does not claim production-grade security or comprehensive network isolation.