<p align="center">
  <img src="https://raw.githubusercontent.com/maverickaayush/maverickaayush/main/assets/profile.svg" alt="Aayush Yadav’s animated terminal profile card" width="100%" />
</p>

<p align="center">
  <a href="https://aayush-yadav.dev/"><img src="https://img.shields.io/badge/Portfolio-aayush--yadav.dev-00ff41?style=flat-square&labelColor=0a0e14" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/aayush-yadav-477028370/"><img src="https://img.shields.io/badge/LinkedIn-aayush--yadav-00ff41?style=flat-square&logo=linkedin&logoColor=white&labelColor=0a0e14" alt="LinkedIn" /></a>
  <a href="https://tryhackme.com/p/maverickaayush"><img src="https://img.shields.io/badge/TryHackMe-maverickaayush-00ff41?style=flat-square&logo=tryhackme&logoColor=white&labelColor=0a0e14" alt="TryHackMe profile" /></a>
  <a href="https://tryonus.tech"><img src="https://img.shields.io/badge/ONUS-tryonus.tech-00ff41?style=flat-square&labelColor=0a0e14" alt="ONUS" /></a>
</p>

## ~$ whoami

I'm Aayush Yadav, a second-year B.Tech CSE (Cybersecurity) student at Bennett University. I study how Android and embedded devices communicate, with a focus on Bluetooth, firmware reverse engineering, and Linux systems. I also build security tools that use deterministic rules for scoring and compliance decisions, with optional AI assistance for explanations and configuration mapping.

## ~$ cat experience.log

- **Research Intern, SPRITZ Security and Privacy Research Group, University of Padua** (Dec 2026–present). Contributing to early-stage research on Google Quick Share and device-to-device communication under Prof. Mauro Conti.
- **Deputy Minister of Digital Infrastructure, SCSET Student Cabinet, Bennett University** (Aug 2026–present). Lead digital infrastructure initiatives for the student body overseeing 24 technical clubs and chapters.
- **Cybersecurity Project Intern, IIT Kanpur Computer Centre** (Jun–Jul 2026). Designed and built ONUS during a supervised internship and later released it as open source.
- **Founder & CEO, Clinkl** (since Jul 2025). Lead a student team building an adtech marketplace for brands and creators.

## ~$ ls research/

- **Galaxy M30 Bluetooth Security Lab.** Built an Android and Linux lab on an owned Samsung Galaxy M30. Validated Bluetooth LE scanning and Classic L2CAP echo across three controller handoffs, including a 100/100 echo run corroborated by a second device’s HCI log. Published the lab code and research kernel build provenance. [Lab repository](https://github.com/maverickaayush/m30-security-lab) · [Kernel source diffs](https://github.com/maverickaayush/m30-kernel-diff)
- **Bluetooth earbud firmware research.** Statically analyzed eight firmware images across JieLi AC710N and BES2300 SoCs. Built a custom firmware unpacker and used Ghidra and JADX to trace Bluetooth protocol handlers and companion app OTA flows. Published a catalog of vendor packages and checksums. [Firmware catalog](https://github.com/maverickaayush/earbud-firmware-catalog)

## ~$ ls projects/

- **ONUS.** Self-hosted, open-source vulnerability assessment platform that brings findings from eight scanning modules into one report. Uses deterministic CVSS v3.1 scoring and optional local AI for remediation guidance. Added to OWASP’s community scanning tool directory in 2026. [Source](https://github.com/maverickaayush/ONUS) · [Hosted ONUS](https://tryonus.tech) · [OWASP listing PR](https://github.com/OWASP/www-community/pull/1306)
- **Valsec.** Local-first network configuration auditor for Cisco IOS/IOS-XE, Juniper Junos, and Fortinet FortiOS. Evaluates configurations against CIS, NIST SP 800-53, DISA STIG, and ISO/IEC 27001 mappings. Tracks drift and supports approval-gated remediation with configuration diffs and rollback where supported. [Source](https://github.com/maverickaayush/Valsec)
- **SentryBash.** Linux host auditing and controlled remediation in Bash. Previews changes, takes backups, requires approval, and re-audits after applying fixes. [Source](https://github.com/maverickaayush/sentrybash)
- **Stock Exchange Simulator.** Java 21 limit-order book with price-time matching across multiple symbols and a Swing trading terminal. [Source](https://github.com/maverickaayush/stock-exchange-simulator)

## ~$ cat achievements.log

- Filed 25 responsible disclosure reports as of November 2026. Kickbacks.ai publicly credited a business logic report and awarded a $100 reward for a separate finding. [Security acknowledgements](https://kickbacks.ai/security-acknowledgements)
- Contributed CI and documentation improvements to Meshery, a CNCF project. [E2E reporting PR](https://github.com/meshery/meshery/pull/22328) · [Security documentation PR](https://github.com/meshery/meshery/pull/22048)
- Reached the top 4% globally on TryHackMe and a 124-day streak in November 2026. [TryHackMe profile](https://tryhackme.com/p/maverickaayush)
- Selected to participate in HackPrinceton in 2026.

## ~$ ls skills/

- **Embedded and wireless** · Bluetooth HCI, L2CAP, RFCOMM, BLE/GATT, BlueZ, Ghidra, JADX, Wireshark
- **Systems and languages** · Linux, Android, C, Python, Kotlin, Bash, Java, TypeScript
- **Tooling** · FastAPI, PostgreSQL, Celery, Redis, Next.js, Docker, GitHub Actions

## ~$ tail -n 5 advisories.log

Latest critical, GitHub-reviewed advisories. Refreshed daily by a GitHub Action.

<!-- ADVISORIES:START -->
- `CRITICAL` [CVE-2026-15978](https://github.com/advisories/GHSA-cpqq-22v3-2wfm) | SGLang: Unauthenticated model weight exfiltration and tampering through distributed weight-t... | 2026-12-30
- `CRITICAL` [CVE-2026-162279](https://github.com/advisories/GHSA-7r39-x8rp-x2hf) | debug: Remote debugger cookie is not checked for some kinds of clients | 2026-12-30
- `CRITICAL` [CVE-2026-162280](https://github.com/advisories/GHSA-wg5r-4h8f-3w25) | debug: Remote rdbg cookie can be bypassed by sending the unauthenticated '-' sentinel | 2026-12-30
- `CRITICAL` [CVE-2026-64625](https://github.com/advisories/GHSA-rc5x-vh5v-473f) | AVideo has an incomplete fix for CVE-2026-45578: execAsync() re-wrapping in sh -c "…" | 2026-12-30
- `CRITICAL` [GHSA-764j-84wf-2r33](https://github.com/advisories/GHSA-764j-84wf-2r33) | brotlic-sys has out-of-bounds write in bundled brotli C decoder | 2026-12-29

<sub>Source: GitHub Advisory Database | synced 2027-01-02 10:24 UTC</sub>
<!-- ADVISORIES:END -->

## ~$ ./connect

[Portfolio](https://aayush-yadav.dev/) · [LinkedIn](https://www.linkedin.com/in/aayush-yadav-477028370/) · [TryHackMe](https://tryhackme.com/p/maverickaayush)
