# Jaydip Hadiya 👋

**Digital Forensics & Incident Response Specialist | Endpoint, Mobile & Telecom Forensics**

📍 United Arab Emirates · ✉️ [jaydiphadiya0233@gmail.com](mailto:jaydiphadiya0233@gmail.com) · [LinkedIn](https://linkedin.com/in/jaydip-hadiya) · [GitHub](https://github.com/hadiya-jaydip) · [Org: Hacking Devil](https://github.com/Hacking-Devil)

---

## Open-Source Contributions & Activity

### Merged Upstream Pull Requests
| Repository | Pull Request | Summary | Status | Date |
| --- | --- | --- | --- | --- |
| [`iannini25/open-security-agent`](https://github.com/iannini25/open-security-agent) | [#97](https://github.com/iannini25/open-security-agent/pull/97) | Unit tests for `sigma_check.py` validation gates (`S01`–`S06`, multi-document rules, ATT&CK v19 tags) | ✅ **Merged** | 2026-12-27 |

### Maintained Organization & Public Repositories
| Repository / Org | Role | Description |
| --- | --- | --- |
| [**`Hacking-Devil`**](https://github.com/Hacking-Devil) | Founder / Admin | Open-source DFIR, telecom forensics, detection engineering & defensive security org ([`.github`](https://github.com/Hacking-Devil/.github) community templates & policies) |
| [**`Free_PDF_Edditor`**](https://github.com/hadiya-jaydip/Free_PDF_Edditor) | Author | Client-side, private PDF editor suite built with React & Vite (editing, OCR, converters, and local security vault) |
| [**`Free-OCR`**](https://github.com/hadiya-jaydip/Free-OCR) | Author | Fast OCR web app for extracting text from images and PDFs |
| [**`ScanMint-Updates`**](https://github.com/hadiya-jaydip/ScanMint-Updates) | Author | Public update distribution feed (`version.json` and signed release APKs) for ScanMint - Fast PDF Scanner |
| [**`dubai-police-deepfake-forensics`**](https://github.com/hadiya-jaydip/dubai-police-deepfake-forensics) | Author | Research hub & forensic detection blueprint for deepfake detection (Dubai Police project initiative) |
| **`cdr-pro`** *(private)* | Author | *TeleTrace Sentinel*: Telecom CDR / Tower Dump / IPDR / SDR investigation suite (`.NET 10`, ASP.NET Core Minimal APIs, SQLite WAL/FTS5, DuckDB/Parquet, WebView2 geo-mapping) |

### In-Progress Security & DFIR Patch Research *(prepared locally — not yet submitted upstream)*
| Repository | Issue | Lang | Branch Summary |
| --- | --- | --- | --- |
| `google/osv-scanner` | [#3427](https://github.com/google/osv-scanner/issues/3427) | Go | Synchronize `text.DisableColors()` calls via `sync.Once` to eliminate data race |
| `Graylog2/graylog2-server` | [#28846](https://github.com/Graylog2/graylog2-server/issues/28846) | Java | Guard unset `CK_PORT` before unboxing in `GelfOutput.buildTransport` + JUnit 5 test |
| `OWASP/Nettacker` | [#2073](https://github.com/OWASP/Nettacker/issues/2073) | Python | Cast `HostsLog.date` to `String` before `.like()` in `search_logs()` |
| `intelowlproject/IntelOwl` | [#4303](https://github.com/intelowlproject/IntelOwl/issues/4303) | Python | Mask `apikey`/`passwd`/`pwd` aliases and recurse into tuples in `mask_recursive()` |
| `google/timesketch` | [#3992](https://github.com/google/timesketch/issues/3992) | Python | Preserve histogram buckets with Unix epoch `0` key in `explore.py` |
| `elastic/detection-rules` | [#7423](https://github.com/elastic/detection-rules/issues/7423) | Python / TOML | Match CrowdStrike FDR `\Device\HarddiskVolume*` paths & nullable parent exe across 3 Windows rules |
| `Vigil-SOC/vigil` | [#7553](https://github.com/Vigil-SOC/vigil/issues/7553) | Python | Support longest literal dotted keys in `http_push` `resolve_path()` |
| `stanfrbd/cyberbro` | [#276](https://github.com/stanfrbd/cyberbro/issues/276) | Python | Add opt-in Keenable search engine + mocked unit tests |
| `logtide-dev/logtide` | [#208](https://github.com/logtide-dev/logtide/issues/208) | TypeScript | Add per-storage-engine (`timescale`, `clickhouse`, `mongodb`) buffer defaults |
| `mvt-project/androidqf` | [#155](https://github.com/mvt-project/androidqf/issues/155) | Go | Add Android 17 QPR2+ cellular security event collector + mock-ADB tests |
| `infosec4tc-hub/cs365-sarab` | [#6](https://github.com/infosec4tc-hub/cs365-sarab/issues/6) | Python | Add `sarab report --json` structured output + unit tests |

> **Full GitHub activity:** [View merged PRs](https://github.com/pulls?q=is%3Apr+author%3Ahadiya-jaydip+is%3Amerged) · [View repositories](https://github.com/hadiya-jaydip?tab=repositories) · [View Hacking Devil org](https://github.com/Hacking-Devil)

---

### Experience

**Cyber Police Department (Government Cyber Operations)** — *Forensics Analyst & IT Systems Specialist (IT Consultant)*
*March 2022 – Present · Bhavnagar, India*
- Perform disk analysis, bit-stream imaging, artifact extraction, and endpoint triage on computers, mobile devices, and removable media using **Cellebrite UFED, FTK Imager, Autopsy, EnCase, The Sleuth Kit, KAPE, Magnet AXIOM, and Velociraptor** while maintaining hash integrity and chain of custody.
- Analyze telecom records (**CDR, IPDR, SDR**) and network logs to reconstruct timelines, identify indicators of compromise (IoCs), and prepare court-ready forensic findings for **50+ cybercrime cases**.
- Administer Windows and Linux forensic workstations, resolve hardware and software issues, and query investigative databases using **SQL and Python**.
- Led technical deployment, hardware and software configuration, and end-user support across a **46-member team** for a district-level Police Management & Case Tracking System rollout.

**DSP Office, Bhavnagar** — *Cybersecurity Consultant (Remote)*
*March 2022 – September 2022 · Bhavnagar, India*
- Developed incident response playbooks and risk mitigation strategies for local cyber operations.

**GMIT College** — *Cyber Security Trainer*
*May 2021 – October 2021 · Bhavnagar, India*
- Delivered hands-on workshops on cybersecurity, digital forensics, and foundational security practices.

---

### Technical Skills

- **Digital Forensics:** Cellebrite UFED, FTK Imager, AccessData FTK, Autopsy, EnCase, The Sleuth Kit, KAPE, Magnet AXIOM, Velociraptor, Oxygen Forensic Detective, Bulk Extractor
- **Telecom & Network Analysis:** CDR / IPDR / SDR Analysis, Wireshark, TCPDump, Nmap, Scapy
- **Systems & Scripting:** Python, C# / .NET, SQL, PowerShell, Linux Administration, Windows Administration, IT Hardware & Software Support
- **Frameworks & Standards:** MITRE ATT&CK, Chain of Custody, ISO/IEC 27037, NIST SP 800-86, NIST SP 800-61, UAE PDPL & Cybercrime Law Concepts

---

### CV & DFIR Highlights

- **District-Level Police Management & Case Tracking Rollout** — Streamlined digital evidence logging, incident tracking, and reporting workflows across multiple operational units to improve turnaround time and data integrity.
- **ScamLens & Offline IPDR Session Analysis Tool (Android / Python)** — Built security-focused tools including an Android MVP concept for the Google AdMob App Incubator Hackathon and an offline telecom log session analyzer.

---

### Education

- **Gyanmanjari Institute of Technology** — B.E. in Information Technology *(Aug 2020 – Jun 2023 · CGPA: 7.76)*
- **Sir Bhavsinhji Polytechnic Institute** — Diploma in Information Technology *(Aug 2017 – Aug 2020 · CGPA: 6.63)*

---

### Training, Coursework & Languages

- **Training & Coursework:** IBM Cybersecurity Training (Penetration Testing, Incident Response, Forensics & Cyber Threat Intelligence); EC-Council CEHv12 iLearn Courseware; Machine Learning Using Python; CEH Concepts (Cryptoknight101)
- **Languages:** English (Professional Working Proficiency) · Hindi (Full Professional Proficiency) · Gujarati (Full Professional Proficiency)
