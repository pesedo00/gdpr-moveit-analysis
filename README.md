# MOVEit 2023 — GDPR & Supply Chain Breach Analysis

**A legal-technical case study by Edoardo Pes · Law & Technology, University of Padova**

[![Live Case Study](https://img.shields.io/badge/Live%20Case%20Study-pesedo00.github.io-red?style=flat-square)](https://pesedo00.github.io/gdpr-moveit-analysis)
[![GDPR](https://img.shields.io/badge/Topic-GDPR%20%7C%20Cybersecurity-blue?style=flat-square)]()
[![Year](https://img.shields.io/badge/Year-2026-lightgrey?style=flat-square)]()

---

## Overview

This case study dissects the **2023 MOVEit Transfer zero-day exploitation** (CVE-2023-34362) by the Cl0p ransomware group — one of the largest supply chain attacks on record, affecting **2,700+ organisations** and over **95 million individuals** worldwide.

The analysis focuses on two parallel tracks:

1. **Technical** — how the attack worked: SQL injection via the MOVEit Transfer web application, automated session token hijacking, and stealthy bulk data exfiltration
2. **Legal** — how GDPR's accountability framework applied (or struggled to apply) across multi-tier controller–processor–sub-processor chains

---

## Key Topics

- **CVE-2023-34362** — zero-day SQL injection mechanics and exploitation timeline
- **GDPR Art. 28** — Data Processing Agreement obligations in multi-tier processor chains
- **GDPR Art. 33/34** — 72-hour breach notification cascade across simultaneous victims
- **Cl0p's extortion model** — "no negotiation" mass-extortion and its regulatory implications
- **Cross-border enforcement** — UK ICO and EU DPA responses; jurisdictional fragmentation
- **Interactive compliance tool** — GDPR breach severity self-assessment (Art. 33/34/28 checker)

---

## Highlights

> *"In complex supply chain attacks, many organisations are simultaneously controllers, processors, and victims — GDPR's accountability framework was not designed for this simultaneity."*

- **Attack vector:** SQL injection → unauthenticated session token → bulk file exfiltration via MOVEit's `/human.aspx` endpoint
- **Scale:** ~2,700 organisations; ~95M individuals; Progress Software patched within 48h of disclosure
- **Regulatory complexity:** organisations receiving breach notifications from processors they didn't know they had
- **Enforcement gap:** Art. 33's 72-hour clock starts from "becoming aware" — but awareness itself was staggered across the supply chain

---

## Structure

```
/
├── index.html          # Full interactive case study
└── README.md           # This file
```

The `index.html` contains the complete analysis including:
- Executive summary & attack timeline
- Technical deep-dive (CVE mechanics, Cl0p TTPs)
- GDPR legal analysis (Arts. 28, 32, 33, 34, 82, 83)
- Regulatory enforcement landscape
- Interactive GDPR breach severity assessment tool
- Full bibliography (primary sources, regulatory docs, academic references)

---

## Disclaimer

This case study was produced for portfolio purposes as part of studies in Law & Technology at the University of Padova. It does not constitute legal advice. AI assistance (Claude, Anthropic) was used for source research, formatting, and review; all legal analysis, interpretive choices, argument construction, and editorial judgements are the author's own.

---

## Author

**Edoardo Pes**  
Law & Technology · University of Padova  
[Portfolio](https://pesedo00.github.io/en.html) · [GitHub](https://github.com/pesedo00) · [LinkedIn](https://linkedin.com/in/edoardo-pes-0a76623b2)

© 2026 Edoardo Pes
