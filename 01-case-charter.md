# Case Charter: Northgate Logistics Suspected Data Exfiltration

> **Learning project.** This is a fictional scenario built for portfolio purposes. All names, companies, and data are invented. Nothing here is legal advice.

| Field | Detail |
|---|---|
| **Case ID** | NGL-2027-001 |
| **Case title** | Suspected exfiltration of customer data by departing employee |
| **Prepared by** | Brittnie Amanda, Investigation Project Manager |
| **Date prepared** | 2026-28-12 |
| **Version** | 1.0 (Draft) |
| **Classification** | Confidential: Legal Hold / Attorney-Client Privileged (simulated) |
| **Status** | Planning |

---

## 1. Background

Northgate Logistics is a fictional mid-sized freight and warehousing company with roughly 180 employees. It stores customer shipping manifests, pricing contracts, and contact lists in a CRM and on shared network drives.

On December 26 during the holidays, the IT Security team received an automated alert from a data loss prevention (DLP) tool showing an unusually large file transfer from a sales employee's workstation. The employee, Andrew Reyes (fictional), a Senior Account Manager, had submitted a resignation notice nine days earlier and is reported to be joining a direct competitor.

Northgate's General Counsel has authorized a formal internal investigation.

## 2. Allegation

It is alleged that Andrew Reyes copied confidential customer data and pricing information from company systems to removable media or personal cloud storage in the weeks before resignation, in possible violation of the employee's confidentiality agreement and company acceptable use policy.

**Important:** This is an allegation, not a finding. The investigation is intended to establish facts objectively. It is not intended to prove guilt.

## 3. Objectives

1. Determine whether company data was copied, transferred, or deleted by the subject's workstation account.
2. Identify **what** data, **when**, **how** (USB, email, cloud upload, print), and **how much**.
3. Preserve all relevant digital evidence in a forensically sound, defensible manner.
4. Produce a technical report for legal counsel and an executive summary for leadership.
5. Deliver findings within the agreed timeline and budget.

## 4. Scope

### In scope
- Forensic image of the subject's company-issued laptop (simulated using a public sample disk image)
- Analysis of file system activity, USB device history, browser history, email artifacts, cloud-sync traces, and deleted files
- Review of relevant log sources (simulated): DLP alerts, email gateway logs, VPN logs
- Timeline reconstruction of key events
- Chain-of-custody documentation for all evidence items

### Out of scope
- The subject's personal devices or personal accounts (no legal authority)
- Live monitoring or surveillance of the subject
- Employment or disciplinary decisions (owned by HR and Legal)
- Civil litigation strategy or criminal referral decisions (owned by Legal)
- Recovery of the data from third parties or the competitor

## 5. Legal Authority and Authorization

| Item | Status |
|---|---|
| Written authorization from General Counsel | Obtained (simulated) |
| Company acceptable use and monitoring policy signed by employee | Confirmed on file (simulated) |
| Legal hold issued to preserve relevant data | Issued [date] |
| Confidentiality agreement reviewed by Legal | Complete |
| Jurisdiction and privacy requirements reviewed | Complete (simulated) |

*Investigators act only within the scope authorized by Legal. Any scope change requires written approval (see Section 12).*

## 6. Stakeholders and Roles

| Role | Name (fictional) | Responsibility |
|---|---|---|
| **Executive Sponsor** | Dana Whitfield, COO | Approves budget, receives executive summary |
| **Legal Counsel** | Priya Nair, General Counsel | Authorizes scope, directs the investigation, owns legal decisions |
| **Investigation Project Manager** | [Your Name] | Plans, tracks, coordinates, and reports |
| **Lead Forensic Examiner** | [Your Name], in a learning capacity | Acquisition, analysis, technical report |
| **HR Representative** | Marcus Ellis, HR Director | Employment context, employee relations |
| **IT Liaison** | Sam Okafor, IT Manager | Provides device access and log exports |
| **Information Security** | Lena Torres, Security Analyst | DLP alert context, log sources |

**Communication rule:** Case information is shared on a strict need-to-know basis. All updates go to Legal and the Executive Sponsor only.

## 7. Methodology and Standards

The investigation follows these public frameworks as guidance:

- **NIST SP 800-86**: Guide to Integrating Forensic Techniques into Incident Response
- **ISO/IEC 27037**: Guidelines for identification, collection, acquisition, and preservation of digital evidence
- **ACPO Good Practice Principles for Digital Evidence**: no alteration of original evidence, documented actions, and a repeatable audit trail

### Investigation phases
1. **Identification:** confirm what devices and data sources are relevant
2. **Preservation:** legal hold, evidence log, chain of custody
3. **Acquisition:** forensic image with hash verification
4. **Analysis:** examine artifacts and correlate events
5. **Reporting:** technical report and executive summary
6. **Review:** lessons learned and case closure

## 8. Deliverables

| # | Deliverable | File | Audience |
|---|---|---|---|
| 1 | Case charter | `01-case-charter.md` | All stakeholders |
| 2 | Evidence log | `02-evidence-log.xlsx` | Legal, examiner |
| 3 | Chain-of-custody template | `03-chain-of-custody-template.md` | Legal, examiner |
| 4 | Analysis notes | `04-analysis-notes.md` | Examiner, peer reviewer |
| 5 | Event timeline | `05-timeline.xlsx` | Legal, examiner |
| 6 | Technical report | `06-technical-report.md` | Legal counsel |
| 7 | Executive summary | `07-executive-summary.pdf` | COO, leadership |

## 9. Timeline and Milestones

Total duration: **4 weeks** (part-time).

| Week | Milestone | Output |
|---|---|---|
| 1 | Planning and setup | Charter approved, evidence log and custody form created, tools installed |
| 2 | Acquisition | Sample disk image downloaded, hash verified, custody entries logged |
| 2-3 | Analysis | Artifacts examined, notes recorded, findings documented |
| 3 | Timeline | Event timeline built and cross-checked |
| 4 | Reporting | Technical report and executive summary drafted, peer-reviewed |
| 4 | Closure | Final review, lessons learned, repository published |

Progress is tracked on the GitHub Projects board linked in the README.

## 10. Assumptions

- Legal has authorized the investigation and the scope in Section 4.
- The employee's laptop is available and has not been reimaged.
- Retention of relevant logs is sufficient to cover the period of interest.
- A public sample disk image is used to stand in for the laptop. Its contents will be mapped to the fictional scenario for realism. Findings reflect that dataset only.
- Examiner time is limited to approximately [X] hours per week.

## 11. Constraints

- **Budget:** $0. Only free and open-source tools are used (FTK Imager, Autopsy, spreadsheet software).
- **Time:** four-week window.
- **Data:** public and fictional data only. No real evidence or personal information.
- **Skills:** the examiner is building experience. Findings are peer-reviewed where possible.

## 12. Change Control

Any change to scope, timeline, or deliverables requires:
1. A written change request describing the change and the reason
2. Approval from Legal Counsel (scope) and the Executive Sponsor (timeline or budget)
3. An update to this document with a new version number and entry in the log below

### Change log

| Version | Date | Change | Approved by |
|---|---|---|---|
| 1.0 | 2026-28-12 | Initial draft | n/a |

## 13. Project Risks

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Evidence is altered or contaminated during handling | Low | High | Write blocker (simulated), hash verification, documented chain of custody |
| R2 | Scope creep into personal data or accounts | Medium | High | Strict scope statement, Legal approval for any change |
| R3 | Key logs have already rolled over or been deleted | Medium | Medium | Request exports immediately, document gaps in the report |
| R4 | Leak of investigation details | Low | High | Need-to-know access, marked confidential |
| R5 | Findings are inconclusive | Medium | Medium | Report what is and isn't supported by evidence, avoid speculation |
| R6 | Schedule slips due to learning curve | Medium | Low | Weekly milestone check, buffer in week 4 |

## 14. Evidence Handling Principles

1. The original evidence is **never** modified. All analysis is done on verified copies.
2. Every item receives a unique ID, a description, a source, and a hash value.
3. Every transfer or access is recorded on a chain-of-custody form.
4. All examiner actions are logged with date, time, and tool version.
5. Findings distinguish **fact** (what the evidence shows) from **interpretation** (what it may mean).

## 15. Success Criteria

- [ ] All evidence items logged with matching hash values
- [ ] Complete chain-of-custody records with no gaps
- [ ] Timeline covers the full period of interest with sourced entries
- [ ] Technical report is reproducible: another examiner could follow the steps
- [ ] Executive summary is understandable by a non-technical reader in under five minutes
- [ ] All deliverables completed within four weeks

## 16. Approvals

| Role | Name | Signature | Date |
|---|---|---|---|
| Executive Sponsor | Dana Whitfield | _(simulated)_ | |
| Legal Counsel | Priya Nair | _(simulated)_ | |
| Investigation PM | Brittnie Amanda | _(simulated)_ | |

---

*Disclaimer: This document is part of a educational portfolio project. It uses fictional people and a fictional company. It is not legal advice and should not be used as a template for a real investigation without review by qualified legal counsel.*
