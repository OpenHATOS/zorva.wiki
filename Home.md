# Zorva wiki

This wiki holds the design documents and research of
[OpenHATOS/zorva](https://github.com/OpenHATOS/zorva). For the purpose of
the project, read
[Mission, vision and purpose](https://github.com/OpenHATOS/zorva/blob/main/docs/MISSION.md).
For user and administrator documentation, go to
<https://openhatos.github.io/zorva/>.

## Design documents

- [PRD index](PRD-Index): product requirements documents.
- [RFC index](RFC-Index): design proposals.
- [ADR index](ADR-Index): architecture decision records.

## Plans

- [CI migration plan](CI-Migration-Plan) describes the checks for the MDM and EEP import.
- [Device telemetry implementation plan](Plan-Device-Telemetry) gives the tasks for RFC-0004.
- [Windows client support plan](Plan-Windows-Clients) covers local protection and fleet management for Windows 10 and 11.
- [Deep scan implementation plan](Plan-Deep-Scan) gives the roadmap and the phase 1 tasks for RFC-0010.
- [Deep scan phase 2 implementation plan](Plan-Deep-Scan-Phase-2) gives the tasks for the analyzer and the static run.
- [Deep scan phase 3 implementation plan](Plan-Deep-Scan-Phase-3) gives the tasks for the dynamic run and the network profiles.
- [Deep scan phase 4 implementation plan](Plan-Deep-Scan-Phase-4) gives the tasks for the console, the agent and the hash lists.
- [Deep scan phase 5 implementation plan](Plan-Deep-Scan-Phase-5) gives the tasks for `zorva-cli run-script`.
- [Deep scan phase 6 implementation plan](Plan-Deep-Scan-Phase-6) gives the tasks for the optional AI step.
- [Deep scan phase 7 implementation plan](Plan-Deep-Scan-Phase-7) gives the tasks for the QEMU backend.
- [Deep scan phase 8 implementation plan](Plan-Deep-Scan-Phase-8) gives the tasks for the optional public hash lookups.

## Deep scan research

- [Research: deep scan spikes](Research-Deep-Scan-Spikes). Tests of install script downloads, the guest image and presigned URL limits for RFC-0010.

## Device telemetry research

- [Research: device telemetry and OpenObserve](Research-Device-Telemetry-and-OpenObserve). OTel metrics, OpenObserve facts, transport and privacy.

## Compliance research

- [CMMC, DFARS and FedRAMP](CMMC-DFARS-and-FedRAMP) is part of the compliance research library.
- [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling) is part of the compliance research library.
- [Compliance Overview: U.S. DoD and NIST Requirements for OpenHATOS MDM](Compliance-Overview) is part of the compliance research library.
- [Compliance Reference Library](Compliance-Reference-Library) is part of the compliance research library.
- [Compliance Sources](Compliance-Sources) is part of the compliance research library.
- [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity) is part of the compliance research library.
- [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) is part of the compliance research library.
- [DoD Policy, RMF and Zero Trust](DoD-Policy-RMF-and-Zero-Trust) is part of the compliance research library.
- [NIST Risk Management, Controls and Baselines](NIST-Risk-Management-and-Controls) is part of the compliance research library.
- [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements) is part of the compliance research library.

## Source summaries

- [DoW Control Systems / Operational Technology SRG, Version 2](Ref-DoW-Control-Systems-OT-SRG-V2) gives the source summary.
- [NIST IR 8432: Cybersecurity of Genomic Data](Ref-NIST-IR-8432) gives the source summary.
- [NIST IR 8476: 3rd High-Performance Computing Security Workshop](Ref-NIST-IR-8476) gives the source summary.
- [NIST SP 1800-16: Securing Web Transactions: TLS Server Certificate Management](Ref-NIST-SP-1800-16) gives the source summary.
- [NIST SP 1800-19: Trusted Cloud: VMware Hybrid Cloud IaaS](Ref-NIST-SP-1800-19) gives the source summary.
- [NIST SP 800-153: Guidelines for Securing Wireless LANs](Ref-NIST-SP-800-153) gives the source summary.
- [NIST SP 800-203: 2017 Annual Report, NIST/ITL Cybersecurity Program](Ref-NIST-SP-800-203) gives the source summary.
- [NIST SP 800-219 Rev. 1: macOS Security Compliance Project (mSCP)](Ref-NIST-SP-800-219r1) gives the source summary.
- [NIST SP 800-223: High-Performance Computing Security](Ref-NIST-SP-800-223) gives the source summary.
- [NIST SP 800-238: FY2025 Annual Report, NIST Cybersecurity and Privacy Program](Ref-NIST-SP-800-238) gives the source summary.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](Ref-NIST-SP-800-53r5) gives the source summary.
- [NIST SP 800-70 Rev. 5: National Checklist Program for IT Products](Ref-NIST-SP-800-70r5) gives the source summary.

## Endpoint protection research

- [Enterprise Endpoint Protection Research](Endpoint-Protection-Research). History and main features of endpoint protection.
- [Vendor & Tool Landscape](Vendor-and-Tool-Landscape). Commercial platforms and open-source tools.
- [Core Capabilities & Detection Techniques](Core-Capabilities-and-Detection-Techniques). Prevention, detection, response, and recovery.
- [OS Telemetry & Agent Architecture](OS-Telemetry-and-Agent-Architecture). Operating system telemetry and agent design.
- [Enterprise Operations & Standards](Enterprise-Operations-and-Standards). Fleet operations and standards for security events.
