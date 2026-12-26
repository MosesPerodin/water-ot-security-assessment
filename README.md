# Water Utility OT/ICS Cybersecurity Assessment

**An evidence-backed security assessment of a water utility's operational technology (OT) network — conducted end-to-end in a purpose-built, Purdue-aligned lab and delivered the way an assessor would deliver it to a utility board.**

**Author:** Moses R. Perodin, MBA — 10+ years in water/wastewater utility operations (Virginia Class 1 Wastewater Operator, Class 3 Drinking Water Operator), now specializing in OT/ICS cybersecurity. CompTIA Security+ · CISA ICS300/401 · CompTIA SecOT+ in progress.
[LinkedIn](https://www.linkedin.com/in/moses-r-perodin-mba-a78375b/)

**Subject:** Shenandoah Valley Water Authority — a fictional community water system, modeled on the process and network realities of a real one. All findings were produced in an isolated lab; no real utility was assessed.

> **Short on time?**
> - **Hiring managers / executives (10 min):** [Client Deliverable Report](docs/artifacts/Artifact-8-Client-Deliverable-Report.md)
> - **Technical reviewers:** [Network Segmentation Assessment](docs/artifacts/Artifact-3-Segmentation-Assessment.md) and [Threat Detection Assessment](docs/artifacts/Artifact-6-Threat-Detection-Assessment.md)
> - **Compliance / GRC reviewers:** [Water Sector Cyber Risk Package](docs/artifacts/Artifact-7-Water-Sector-Cyber-Risk-Package.md) (AWIA RRA/ERP, AWWA, EPA, NIST/IEC crosswalk)

---

## Results at a glance

The assessment established a measured baseline, implemented segmentation and detection controls, then **repeated the same tests** to verify the controls actually worked.

| Control area | Before | After (verified by retest) |
|---|---|---|
| PLC exposure from Engineering zone | 5 open service ports, including ICS protocols (Modbus, EtherNet/IP, S7comm) | 1 — SSH via jump host only |
| Historian database exposure | Directly reachable from Engineering | Closed; access only via authorized conduit |
| PLC administrative credentials | Vendor default password, confirmed working | Replaced; old credentials verified dead |
| Network segmentation | Firewall config present on all hosts, **silently unenforced on two** | Four zones, default-deny inbound, live enforcement confirmed |
| Intrusion detection | Suricata reporting healthy while inspecting **zero packets** (14,000+ restart crash loop) | Interface and rule-path defects fixed; positive-control verified |
| Administrative access | SSH reachable from full Engineering subnet | Restricted to a single jump host |

**Still open, stated plainly:** no MFA anywhere in the OT environment, no tested backup/recovery for control-system configuration, no named owner or change control for OT cybersecurity, unencrypted HMI web interface, and no wire-level detection for SSH credential guessing (host-level logging verified as a compensating control, 8/8 test attempts captured). An assessment that only reports wins isn't an assessment.

### The central lesson: configuration is not enforcement

Three times in this project, security configuration existed in the correct files, looked correct on inspection, and was doing nothing:

1. Firewall rules for the PLC and historian sat unenforced because the VM network interfaces had `firewall=0` set.
2. The IDS reported `active` while crash-looping on a nonexistent capture interface.
3. A custom detection rule was silently ignored due to a rule-path mismatch — no error, anywhere.

None of these would have been caught by reviewing documentation. All three were caught by testing whether the control did what it claimed. That distinction — operational state over configuration — is the methodology this portfolio demonstrates, and it generalizes directly to real utility environments: a policy applied in a management console is not evidence it is active on the wire.

---

## Architecture (after remediation)

```mermaid
flowchart TB
    subgraph ENG["Engineering — Purdue L3 — 192.168.30.0/24"]
        EWS["Engineering workstation"]
        JUMP["Jump host<br/>192.168.30.10"]
        KALI["Assessment host (Kali)"]
    end
    subgraph SUP["Supervisory — Purdue L2 — 192.168.20.0/24"]
        HMI["HMI / SCADA<br/>192.168.20.100"]
        HIST["Historian (PostgreSQL)<br/>192.168.20.101"]
    end
    subgraph FIELD["Field / Control — Purdue L1 — 192.168.10.0/24"]
        PLC["PLC (OpenPLC)<br/>192.168.10.100"]
    end
    subgraph MON["Monitoring — Purdue L3 (security) — 192.168.40.0/24"]
        SUR["Suricata IDS + log collector<br/>192.168.40.100"]
    end
    HMI -- "Modbus TCP / 502 — supervisory control" --> PLC
    HMI -- "PostgreSQL / 5432 — process data logging" --> HIST
    JUMP -- "SSH / 22 — admin only" --> PLC
    JUMP -- "SSH / 22 — admin only" --> HMI
    JUMP -- "SSH / 22 — admin only" --> HIST
    PLC -- "syslog / 514" --> SUR
    HMI -- "syslog / 514" --> SUR
    HIST -- "syslog / 514" --> SUR
    EWS -- "syslog / 514" --> SUR
```

Every zone boundary is default-deny inbound; the arrows above are the only authorized cross-zone conduits. Full conduit table, Purdue overlay, and stated lab limitations (no industrial DMZ, no Level 0, single PLC): [Zone/Conduit Diagram](docs/diagrams/Zone-Conduit-Purdue-Overlay.md). Firewall policies as exported from the live host: [`configs/firewall/`](configs/firewall/network-segmentation/).

---

## How this assessment was conducted

- **Consequence-based findings.** Findings are ranked by what they let someone do to the physical process — interrupt treatment, manipulate a dosing setpoint, mask an alarm — not by raw CVSS score. In OT, the question is not "what can an attacker reach easiest" but "what happens to the water if they get there."
- **Evidence for every claim.** Each finding and each remediation traces to captured command output in [`docs/case-studies/`](docs/case-studies/001-network-segmentation/). Re-verification repeats the original test's commands, flags, and source hosts; where methodology changed mid-assessment, the change is disclosed rather than smoothed over.
- **Testing restraint.** All scanning used deliberately conservative timing. Aggressive scanning can destabilize legacy controllers; an assessment that disrupts the process it protects has failed regardless of what it finds.
- **Unresolved is a legitimate result.** Two investigations (a PLC→historian egress anomaly; a port-mirroring fault four layers deep) were documented and paused rather than chased indefinitely or quietly dropped. Two false-positive conclusions were caught and corrected in place.

Full methodology: [Assessment Methodology](docs/project-knowledge/ASSESSMENT-METHODOLOGY.md) · Lab build: [Lab Topology](docs/project-knowledge/LAB-TOPOLOGY.md) · Authoritative finding status: [Findings Register](docs/project-knowledge/FINDINGS-REGISTER.md)

---

## Deliverables

| Deliverable | What it establishes |
|---|---|
| [Client Deliverable Report](docs/artifacts/Artifact-8-Client-Deliverable-Report.md) | Executive synthesis for a utility board/GM; findings ordered by operational consequence |
| [Network Segmentation Assessment](docs/artifacts/Artifact-3-Segmentation-Assessment.md) | Before/after segmentation, verified by repeat testing; origin of the core technical findings |
| [Threat Detection Assessment](docs/artifacts/Artifact-6-Threat-Detection-Assessment.md) | Suricata deployment, detection-coverage evaluation, positive-control verification |
| [Asset Inventory & Criticality](docs/artifacts/Artifact-4-Asset-Inventory-Criticality.md) | Consequence-based criticality ranking; feeds the risk assessment's asset register |
| [MITRE ATT&CK for ICS — Oldsmar Case Study](docs/artifacts/Artifact-5-ATTCK-Oldsmar-Case-Study.md) | Blue-team retrospective on the 2021 Oldsmar water-treatment incident, lessons applied to this architecture |
| [Water Sector Cyber Risk Package](docs/artifacts/Artifact-7-Water-Sector-Cyber-Risk-Package.md) | Integration layer for the regulatory package below |
| ↳ [AWIA Risk & Resilience Assessment](docs/artifacts/RRA-Shenandoah-Valley-Water-Authority.md) | AWIA §2013 RRA for the fictional authority |
| ↳ [Emergency Response Plan](docs/artifacts/ERP-Shenandoah-Valley-Water-Authority.md) | Cyber incident response provisions |
| ↳ [AWWA Cybersecurity Assessment](docs/artifacts/AWWA-Assessment-Shenandoah-Valley-Water-Authority.md) | AWWA framework self-assessment |
| ↳ [EPA Cybersecurity Checklist](docs/artifacts/EPA-Checklist-Shenandoah-Valley-Water-Authority.md) | EPA 817-B-23-001 evaluation |
| ↳ [NIST 800-53 ↔ IEC 62443 Crosswalk](docs/artifacts/Crosswalk-NIST80053-IEC62443-Shenandoah-Valley.md) | Control mapping between IT and OT frameworks |
| [ICS401V Operations Linkage](docs/operations-linkage/ICS401V-Operations-Linkage.md) | How plant-operations experience translates into assessment judgment |
| [Port-Mirroring Investigation Handoff](docs/artifacts/Artifact-6-Mirroring-Investigation-Handoff.md) | A paused, fully documented debugging investigation — included deliberately |

### Frameworks applied

IEC 62443 (zones/conduits, security levels) · NIST SP 800-82 (OT control guidance) · NIST SP 800-53 (control catalogue) · Purdue Model · MITRE ATT&CK for ICS · AWIA §2013 · EPA 817-B-23-001 · AWWA Cybersecurity Guidance

### Tools

Proxmox VE (lab + `pve-firewall`) · OpenPLC · Suricata · Wireshark · Nmap · Kali Linux · PostgreSQL (historian)

---

## About the author

I spent 10+ years operating and supervising water and wastewater treatment systems — municipal utilities in Georgia (City of Atlanta, DeKalb County), industrial pretreatment in Virginia, and water systems on U.S. military installations overseas (Camp Justice, U.S. Naval Base Diego Garcia, with KBR; U.S. Army Garrison Kwajalein Atoll, with DynCorp) — before specializing in the cybersecurity of those same systems. This portfolio is where the two halves meet: assessment work grounded in how treatment processes actually fail, how operators actually use SCADA/HMI systems, and what manual fallback looks like when automation is lost.

- **CompTIA Security+** (June 2025) · **CISA ICS300** (July 2026) · **CISA ICS401V** (July 2026) · **CompTIA SecOT+** in progress
- **Virginia Class 1 Wastewater Operator** · **Virginia Class 3 Drinking Water Operator**
- **MBA**, Georgia Southern University (Parker College of Business)
- [LinkedIn](https://www.linkedin.com/in/moses-r-perodin-mba-a78375b/)

## License & disclaimer

[MIT License](LICENSE). Shenandoah Valley Water Authority is fictional. Its network, findings, and evidence were produced in an isolated lab for training and portfolio purposes; nothing here describes or was tested against a real utility's systems.
