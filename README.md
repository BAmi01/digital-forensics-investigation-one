[README.md](https://github.com/user-attachments/files/36935159/README.md)
# Digital Forensics Investigation Case File: Northgate Logistics

A project-managed digital forensics investigation of a fictional insider data theft case, built to demonstrate evidence handling, investigation planning, and clear reporting to both legal and executive audiences.

> **Disclaimer:** This is an educational portfolio project. All people, companies, and events are fictional. Analysis uses publicly available sample disk images. It is not legal advice and is not a template for real investigations. This is an educational portfolio project. 

---

## Project Overview

**The Scenario:** Northgate Logistics, a fictional freight company, receives a data loss prevention alert showing a large file transfer from a departing sales employee's laptop. The General Counsel authorizes an investigation into whether confidential customer data was exfiltrated.

**My role:** Investigation Project Manager and examiner, responsible for planning, evidence handling, analysis, and reporting.

**My Goal:** Run the investigation the way a professional team would: scoped by a charter, documented with chain of custody, analyzed with standard tools, and reported in two formats for two audiences.

## Investigation Questions

1. Was company data copied from the subject's workstation?
2. What data, when, and by what method (USB, email, cloud upload, print)?
3. Was any data deleted or concealed?
4. What does the evidence support, and what does it not?

## Tools and Standards

| Category | Used |
|---|---|
| Imaging and hash verification | FTK Imager |
| Analysis | Autopsy |
| Timeline and logs | Spreadsheet software |
| Project tracking | GitHub Projects (Kanban board) |
| Sample evidence | [NIST CFReDS](https://cfreds.nist.gov/) / [Digital Corpora](https://digitalcorpora.org/) public datasets |
| Frameworks | NIST SP 800-86, ISO/IEC 27037, ACPO Good Practice Principles |

## Methodology

```
Identify → Preserve → Acquire → Analyze → Report → Review
```

1. **Identify:** define scope, sources, and legal authority (charter)
2. **Preserve:** evidence log and chain-of-custody forms
3. **Acquire:** verify the sample image with hash values
4. **Analyze:** file system, USB history, browser, email, cloud-sync, and deleted-file artifacts
5. **Report:** technical report for counsel and executive summary for leadership
6. **Review:** document lessons learned

## Repository Structure

```
forensic-case/
├── README.md
├── 01-case-charter.md
├── 02-evidence-log.xlsx
├── 03-chain-of-custody-template.md
├── 04-analysis-notes.md
├── 05-timeline.xlsx
├── 06-technical-report.md
└── 07-executive-summary.pdf
```

## Project Status

| # | Deliverable | Status |
|---|---|---|
| 01 | Case charter | ✅ Complete | 12/28/26
| 02 | Evidence log | ⬜ Not started |
| 03 | Chain-of-custody template | ⬜ Not started |
| 04 | Analysis notes | ⬜ Not started |
| 05 | Event timeline | ⬜ Not started |
| 06 | Technical report | ⬜ Not started |
| 07 | Executive summary | ⬜ Not started |

*Update this table as work progresses. Commit history shows the process.*

## Timeline

| Week | Focus |
|---|---|
| 1 | Charter, evidence log, custody form, tool setup |
| 2 | Acquisition and hash verification |
| 2-3 | Artifact analysis |
| 3 | Timeline reconstruction |
| 4 | Reports, peer review, closure |

## Evidence Handling Principles

- Original evidence is never modified. Analysis uses verified copies.
- Every item has a unique ID, description, source, and hash.
- Every access or transfer is recorded on a custody form.
- Findings separate **facts** (what the evidence shows) from **interpretation**.

## Skills Demonstrated

**Project management**
- Writing a charter with scope, stakeholders, risks, assumptions, and change control
- Milestone planning and progress tracking
- Stakeholder communication across legal, HR, IT, and executive audiences
- Risk identification and mitigation

**Digital forensics**
- Chain of custody and evidence logging
- Forensic imaging and hash verification
- Artifact analysis: USB history, browser activity, deleted files, and more
- Event timeline reconstruction
- Objective, fact-based reporting

**Frameworks and documentation**
- NIST SP 800-86, ISO/IEC 27037, ACPO principles
- Technical report writing and plain-language executive summaries

## Lessons Learned

*To be completed at project closure. Planned sections: what went well, what was harder than expected, what I would do differently, and how this connects to real-world cybercrime investigations.*

## Related Project

This case pairs with **[Cybercrime Incident Response and Law Enforcement Coordination Plan](#)** *(link once published)*, which covers how Northgate would respond to a business email compromise and coordinate with law enforcement.

## About

Created by **Brittnie Amanda** | bgtechbee92@gmail.com 

*Feedback and suggestions are welcome via GitHub issues.*
