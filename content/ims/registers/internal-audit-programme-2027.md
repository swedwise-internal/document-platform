---
document_id: SW-IMS-REG-007
title: Internal Audit Programme 2027
doc_type: form
version: "1.0"
status: draft
classification: internal
owner: IMS Owner
effective_date: "[TBD]"
review_date: "[TBD]"
standard:
  - ISO 9001
  - ISO 14001
  - ISO 27001
required_for_certification: true
related_documents:
  - SW-IMS-PRO-003
  - SW-IMS-PRO-004
  - SW-IMS-PRO-005
  - SW-IMS-TRN-005
  - SW-IMS-ROLE-002
  - SW-IMS-MAN-009
  - SW-IMS-REG-008
  - SW-IMS-REC-001
---

# Internal Audit Programme 2027

**Document ID**: SW-IMS-REG-007-v1.0
**Effective Date**: [TBD]
**Review Date**: [TBD]
**Owner**: IMS Owner (COO)
**Approved by**: [TBD — Management Team, per SW-IMS-PRO-003 section 6.3]

## 1. Purpose

This is the audit programme that SW-IMS-PRO-003 (Internal Audit Procedure) section 6 asks the IMS Owner to
prepare each year. It covers the 2027 audit cycle, the first one Swedwise runs. It plans every one of the 26
processes in the process register at least once, sets how often each is audited from its risk, and says
which units may audit which processes so that no auditor audits their own unit's work.

No audit has been held yet and no internal auditor has been trained. Until the Management Team approves
this programme, it is a draft proposal.

## 2. Basis

| Input | Source | State on 2026-10-29 |
|---|---|---|
| Process register (26 processes, owners as jobs) | Nexta `docs/management-system/processes.json` | Measured 2026-10-28; owners settled 2026-10-29 (CISO and communication owner still proposed) |
| Clause coverage | Nexta `docs/management-system/coverage-iso-harmonized-structure.json` | 15 of 26 Harmonized Structure clauses described, 11 partly, 0 met |
| Units and headcount | CompanyIT `declarations/organisation.toml`, `jobs.toml`; Entra, enabled member accounts by department and employee type, 2026-11-30 | Professional Services 24 employees and 9 subcontractors, Sales 5, Operations 2, Finance 2; CEO, business developer and HR sit outside the units (12 accounts carry no department) |
| Risk register | SW-IMS-REG-001 | Template only; no assessed risks. The risk ratings below are this programme's own judgement and must be re-checked once the register is filled |
| Previous audits and nonconformities | — | None (first cycle) |
| Auditor pool | SW-IMS-TRN-005, SW-IMS-ROLE-002 | No trained internal auditor yet |

Clause references are numbers of the ISO Harmonized Structure (clauses 4–10, shared by ISO 9001, 14001 and
27001). The standards' own sub-clauses, such as ISO 9001 8.2–8.7 and ISO 27001 Annex A, are not in the
Harmonized Structure file yet. Each audit plan adds them from the SIS-subscribed text when it is written.
No requirement text is copied here.

## 3. How the risk-based frequency works

| Risk level | Audits in 2027 | When a process gets this level |
|---|---|---|
| **High** | Twice (a first audit and a follow-up audit in the second half of the year) | A certification auditor looks at it first, a failure reaches customers or their information directly, or the process has a known structural gap (no procedure of its own, two competing procedures) |
| **Medium** | Once | Important to the management system, but no known structural gap and limited direct customer exposure |
| **Low** | Once (first cycle). From 2028, every 18 months if the 2027 audit is clean | Stable, low exposure, few records |

Every process is audited at least once in 2027, whatever its level, because this is the first cycle and
SW-IMS-PRO-003 section 6.1 requires all processes to be audited in each cycle.

## 4. Independence: who may audit what

### 4.1 Rules

1. **An auditor never audits a process owned by their own unit.** The process owner's unit is set by the
   owner's job in `jobs.toml`.
2. **An auditor never audits a process they perform steps in**, even when another unit owns it. Examples:
   project managers (Operations) run project delivery, which the CSO owns, so they do not audit project
   delivery or customer onboarding. A consultant who did presale on a deal does not audit sales records that
   include that deal.
3. **The COO does not audit.** The COO is the IMS Owner, owns 18 of the 49 processes (and is the CISO),
   and manages this programme. SW-IMS-PRO-003 section 5.2 already bars the IMS Owner from auditing document
   control and the overall IMS.
4. **The CEO does not audit.** The CEO chairs the management review and owns the top-management processes.
5. **Only trained auditors lead an audit.** A lead auditor has passed SW-IMS-TRN-005 (passing score 85%,
   valid 24 months). A trainee may join an audit team as a second auditor.
6. **External auditor where no internal one can be independent.** This applies to audits of the
   top-management processes and of the IMS Owner's own management of the system (section 6, audits
   A-2027-12 and A-2027-13). The programme proposes an external auditor for these; the Management Team
   decides.

### 4.2 Process owners by unit

| Owner's unit | Owner job(s) | Processes | Count |
|---|---|---|---|
| Top management (no unit) | CEO | strategic-planning, management-review, communication, authorities-and-mandates, corporate-governance, engagement-and-organisational-health, work-environment | 7 |
| Operations | COO | risk-management, context-and-interested-parties, compliance-obligations, monitoring-and-measurement, internal-audit, nonconformity-and-corrective-action, document-control, it-infrastructure, internal-it-support, information-and-records, physical-security, ai-use, business-travel-and-safety, internal-initiatives, saas-operations (future) | 15 |
| Operations | COO (Quality Lead) | continual-improvement, customer-feedback, quality-control | 3 |
| Professional Services | CSO | customer-onboarding, project-delivery, saas-service-delivery (future), support-and-incidents, competence-and-training, resource-allocation, delivery-portfolio, delivery-to-support-handover, service-orders-and-minor-changes, support-knowledge-and-problems | 10 |
| Sales & Marketing | CCO | sales, account-management, partners-and-vendors, demand-generation, market-and-customer-needs, customer-relationship-risk, licence-business | 7 |
| Finance | CFO | invoicing-and-finance, procurement-and-suppliers, emergency-preparedness, liquidity | 4 |
| HR / People & Culture (no unit, reports to the CEO) | HR / People & Culture | hr-management, absence-and-rehabilitation, salary-terms-and-benefits | 3 |
| | | **Total** (the process register, 2026-11-30) | **49** |

### 4.3 Which units may audit which

Read across: may an auditor from the row's unit audit processes owned by the column's unit?

| Auditor's unit ↓ / Owner's unit → | Top management (7) | Operations (18) | Professional Services (10) | Sales & Marketing (7) | Finance (4) | HR (3) |
|---|---|---|---|---|---|---|
| **Professional Services** (24 employees, 9 subcontractors) | Second auditor only, beside an external lead | Yes | **No** | Yes, except a presale consultant on sampled deals | Yes | Yes |
| **Sales & Marketing** (5) | Second auditor only, beside an external lead | Yes | Yes, except account managers on hand-overs they took part in | **No** | Yes | Yes |
| **Operations** (3; not the COO) | No | **No** | Not project delivery or customer onboarding (project managers and the Head of PMO perform them); not support-and-incidents (its incident procedure is the CISO's, proposed COO); yes for competence-and-training and resource-allocation | Yes | Yes | Yes |
| **Finance** (2) | No | Yes | Yes | Yes | **No** | Yes |
| **HR / People & Culture** | No | Yes | Yes, except competence-and-training (HR takes part in the training record) | Yes | Yes | **No** |
| **Business developer** (reports to the CEO) | No | Yes | Yes | Yes, except deals they worked on | Yes | Yes |
| **External auditor** | Yes | Yes | Yes | Yes | Yes | Yes |

**Professional Services is the main source of auditors.** It has 24 employees and 9 subcontractors and owns 10 of the 49 processes, so
trained consultants can take part in audits of 39 of them (all but its own ten), and lead
32 (the seven top-management processes need an external lead). The ten Professional Services
processes need auditors from Sales & Marketing, Finance, HR, the business developer or, for two of them,
Operations.

### 4.4 Proposed auditor pool for 2027

| Pool member (job) | Unit | Number | Trained by | Can lead |
|---|---|---|---|---|
| Consultant or group manager | Professional Services | [to confirm: 3–4 proposed] | SW-IMS-TRN-005, January 2027 | Audits of Operations, Sales, Finance and HR processes |
| Account manager or marketing lead | Sales & Marketing | [to confirm: 1 proposed] | SW-IMS-TRN-005, January 2027 | Audits of Professional Services processes, except hand-overs they took part in |
| Finance employee, HR / People & Culture or business developer | Finance / CEO's office | [to confirm: 1 proposed] | SW-IMS-TRN-005, January 2027 | Audits of Professional Services processes |
| External auditor | — | [to confirm: engagement and budget] | Qualified lead auditor | A-2027-12, A-2027-13 |

SW-IMS-TRN-005 is written for a pool of 3–5 people. At least two pool members must come from outside
Professional Services, or the six Professional Services processes cannot be audited twice where they are
rated High. Each auditor does at least one audit a year (SW-IMS-PRO-003 section 5.4), and no auditor should
lead more than four [to confirm: limit] so that consulting work is not crowded out.

## 5. Process risk ratings

| # | Process | Owner (job) | Risk | Why this level | Audits in 2027 |
|---|---|---|---|---|---|
| 1 | strategic-planning | CEO | Medium | Sets the objectives everything else is measured against. It has no procedure of its own, but its outputs are few and easy to sample | A-2027-13 (Q4) |
| 2 | management-review | CEO | Medium | Has never been held. The audit can only find records after the first reviews (Q1 and Q3) | A-2027-13 (Q4) |
| 3 | communication | CEO | Low | Little direct customer or security exposure | A-2027-13 (Q4) |
| 4 | risk-management | COO | Medium | The risk register is a template with no assessed risks, and certification Stage 1 looks for it early. Rated Medium rather than High because the readiness audit already checks that it has started | A-2027-02 (Q1) |
| 5 | context-and-interested-parties | COO | Medium | The scope still names one SaaS service hosted at Entiros and the 2015 editions. The interested parties register SW-IMS-REG-006 is a new draft (2026-10-29) with no review behind it | A-2027-02 (Q1) |
| 6 | compliance-obligations | COO | Medium | GDPR and customer contract obligations are material. The compliance obligations register SW-IMS-REG-010 is drafted (2026-11-02); no evaluation of compliance is held yet | A-2027-02 (Q1) |
| 7 | monitoring-and-measurement | COO | Medium | No KPI is measured today (see SW-IMS-REG-008). Audited late so a year of figures exists | A-2027-12 (Q4) |
| 8 | internal-audit | COO | Medium | Can only be audited once this programme has run | A-2027-12 (Q4) |
| 9 | nonconformity-and-corrective-action | COO | **High** | Two procedures described the same process; merged into SW-IMS-PRO-005 as a proposal on 2026-10-29, not yet confirmed. Every other audit's findings depend on it working | A-2027-01 (Q1, choice of procedure), A-2027-12 (Q4) |
| 10 | document-control | COO | **High** | Some IMS documents are approved in the source history, but none is registered in the hub (test hub 2026-11-30: no registered policy or document version) and no xECM version link is verified yet, so control in the system of record cannot be shown yet. A certification auditor looks here first | A-2027-01 (Q1 readiness), A-2027-09 (Q3) |
| 11 | it-infrastructure | COO | **High** | Customer and employee information. ISO 27001 controls sit here. The owner is also the CISO, so there is no second line inside Operations | A-2027-03 (Q2), A-2027-14 (Q4) |
| 12 | continual-improvement | COO | Low | Depends on records the other processes produce. The improvement register SW-IMS-REG-005 does not exist | A-2027-10 (Q3) |
| 13 | customer-feedback | COO | Medium | No survey is run and the complaint register is a form only. It faces the customer | A-2027-10 (Q3) |
| 14 | sales | CCO | Medium | No procedure, but the work runs in the hub (deal, quote, locked quote versions, contract), which gives good records | A-2027-06 (Q2) |
| 15 | account-management | CCO | Low | No procedure. Records in HubSpot and the hub's customer register | A-2027-06 (Q2) |
| 16 | partners-and-vendors | CCO | Medium | No procedure. Partners and vendors (OpenText, Salesforce and others) shape what we sell and how customer information is handled. The policies do not yet separate partners from ordinary suppliers | A-2027-06 (Q2) |
| 17 | customer-onboarding | CSO | Medium | Steps exist in SW-QMS-PRO-001 section 6.3. Audited together with project delivery | A-2027-04 (Q2), A-2027-15 (Q4) |
| 18 | project-delivery | CSO | **High** | The central customer delivery process: consulting time was 39 % of revenue in 2025 and 36 % in January–November 2026 (Fortnox vouchers in Nexta, accounts 3011, 3511, 3992). The manual says `[TBD]`, and SW-QMS-PRO-001 covers the consulting lifecycle only in part | A-2027-04 (Q2), A-2027-15 (Q4) |
| 19 | saas-service-delivery | CSO | Future | Own customer SaaS is future (the CEO 2026-11-29); internal Azure and Matrix operation is audited under it-infrastructure. Rated and planned when a customer service goes live | — |
| 20 | support-and-incidents | CSO | **High** | Customer-facing. Its procedure SW-QMS-PRO-003 is a draft, and it points to a security incident procedure that another owner (CISO) holds | A-2027-05 (Q2), A-2027-16 (Q4) |
| 21 | competence-and-training | CSO | Medium | Training records are the evidence for clause 7.2 and 7.3 across the whole company | A-2027-08 (Q3) |
| 22 | resource-allocation | CSO | Low | The procedure SW-QMS-PRO-006 is a draft; the hub's workload and resource plan hold the records | A-2027-08 (Q3) |
| 23 | invoicing-and-finance | CFO | Medium | The procedure SW-IMS-PRO-014 is a draft. Run in the hub and Fortnox. Errors reach customers directly | A-2027-07 (Q2) |
| 24 | procurement-and-suppliers | CFO | Medium | The purchasing procedure SW-IMS-PRO-015 is a draft; the supplier security assessment has its own procedure | A-2027-07 (Q2) |
| 25 | emergency-preparedness | CFO | Low | Office-based company, few records. The environmental part is audited with it | A-2027-11 (Q3) |
| 26 | hr-management | HR | Medium | A policy and no procedure. Joiners and leavers drive access rights (ISO 27001) | A-2027-08 (Q3) |
| 27 | authorities-and-mandates | CEO | Medium | Approval orders and authorities decide who may commit the company and approve IMS documents (SW-IMS-POL-002); the deputy CISO cover adds a time-limited mandate | A-2027-13 (Q4) |
| 28 | corporate-governance | CEO | Low | Board and owner reporting under Storskogen's rules; few records, held by the board's own minutes | A-2027-13 (Q4) |
| 29 | engagement-and-organisational-health | CEO | Low | Engagement measurement and follow-up; feeds competence and work environment | A-2027-13 (Q4) |
| 30 | work-environment | CEO | Medium | Systematic work environment management is a legal obligation (SW-IMS-REG-010); no procedure of its own yet | A-2027-13 (Q4) |
| 31 | internal-it-support | COO | Medium | Joiner, mover and leaver access and endpoint support carry ISO 27001 controls (SW-ISMS-PRO-012) | A-2027-03 (Q2) |
| 32 | information-and-records | COO | Medium | Classification, retention and disposal (SW-ISMS-POL-007, SW-ISMS-POL-004); customer and personal data | A-2027-03 (Q2) |
| 33 | physical-security | COO | Low | Three offices, keys and cards (SW-ISMS-POL-008); few incidents expected | A-2027-14 (Q4) |
| 34 | ai-use | COO | Medium | AI policy and customer requirements on AI (CO-020 to CO-022); new process with a draft mandate (AI policy 1.1) | A-2027-14 (Q4) |
| 35 | business-travel-and-safety | COO | Low | Travel is the largest measured environmental aspect (EA-03 to EA-05); audited with environmental performance | A-2027-11 (Q3) |
| 36 | internal-initiatives | COO | Low | Internal projects and improvement initiatives; records in the hub | A-2027-10 (Q3) |
| 37 | quality-control | COO | Medium | Quality objectives and follow-up of deliveries; the COO is Quality Lead (2026-11-29) | A-2027-10 (Q3) |
| 38 | saas-operations | COO | Future | Own customer SaaS is future (the CEO 2026-11-29) | — |
| 39 | delivery-portfolio | CSO | Medium | Prioritises the whole project portfolio (SW-QMS-PRO-006); audited with project delivery | A-2027-04 (Q2) |
| 40 | delivery-to-support-handover | CSO | Medium | The hand-over decides what support knows and has agreed to (SW-QMS-PRO-001, SW-QMS-PRO-003) | A-2027-05 (Q2) |
| 41 | service-orders-and-minor-changes | CSO | Low | Standard orders and small changes through change management (SW-IMS-PRO-008) | A-2027-05 (Q2) |
| 42 | support-knowledge-and-problems | CSO | Low | Problem management and the knowledge base (SW-ISMS-PRO-011); audited with the support follow-up | A-2027-16 (Q4) |
| 43 | demand-generation | CCO | Low | Marketing and lead qualification; records in HubSpot | A-2027-06 (Q2) |
| 44 | market-and-customer-needs | CCO | Low | Market and customer needs feed the offering (clause 4.1, 4.2) | A-2027-06 (Q2) |
| 45 | customer-relationship-risk | CCO | Medium | Serious customer escalations cross functions and can reach contract and security obligations | A-2027-06 (Q2) |
| 46 | licence-business | CCO | **High** | The largest revenue stream: licences were 60 % of revenue in 2025 and 61 % in January–November 2026 (Fortnox vouchers in Nexta, accounts 3309, 3311, 3512, 3990). Orders between partner and customer with the invoice basis (SW-QMS-PRO-004, SW-QMS-PRO-007); errors reach customers and partners | A-2027-06 (Q2), A-2027-17 (Q4) |
| 47 | liquidity | CFO | Medium | Cash flow forecast and liquidity risk (SW-IMS-PRO-014) | A-2027-07 (Q2) |
| 48 | absence-and-rehabilitation | HR | Medium | Absence and rehabilitation hold health data (GDPR special category) and legal duties | A-2027-08 (Q3) |
| 49 | salary-terms-and-benefits | HR | Medium | Payroll, pension and insurance terms; personal data and legal obligations (SW-IMS-REG-010) | A-2027-08 (Q3) |

Count: 6 High, 27 Medium, 14 Low and 2 future (not audited in 2027). That makes 17 audits, with the 6 High processes covered twice.

## 6. Programme 2027

An audit covers one process or several processes owned by the same unit, so that one independent auditor can
take the whole audit. "Lead auditor" names the job the lead is drawn from, never a person.

| Audit | Quarter | Processes | Risk | HS clauses | Standards | Lead auditor drawn from | Not eligible to audit |
|---|---|---|---|---|---|---|---|
| **A-2027-01 Readiness audit** | Q1 (Feb) | document-control; roles and responsibilities across the IMS; the merged nonconformity procedure SW-IMS-PRO-005 in use | High | 4.4, 5.3, 7.5.1, 7.5.2, 7.5.3 | 9001, 14001, 27001 | Trained consultant, Professional Services; or external [to confirm] | Anyone in Operations; CEO |
| A-2027-02 | Q1 (Mar) | risk-management, context-and-interested-parties, compliance-obligations | Medium | 4.1, 4.2, 4.3, 6.1 | 9001, 14001, 27001 | Trained consultant, Professional Services | Anyone in Operations; CEO |
| A-2027-03 | Q2 | it-infrastructure (first), internal-it-support, information-and-records | High / Medium | 6.3, 7.1, 7.5.3, 8.1 (+ ISO 27001 Annex A sample) | 27001, 9001 | Trained consultant with IT security background, Professional Services | Anyone in Operations; CEO |
| A-2027-04 | Q2 | project-delivery, customer-onboarding (first), delivery-portfolio | High / Medium | 7.1, 7.2, 8.1, 9.1 | 9001, 27001 | Trained auditor from Sales & Marketing, Finance, HR or the business developer | Professional Services; project managers and Head of PMO (Operations); account managers who made the sampled hand-overs |
| A-2027-05 | Q2 | support-and-incidents (first), delivery-to-support-handover, service-orders-and-minor-changes | High / Medium / Low | 7.4, 8.1, 9.1, 10.2 | 9001, 27001 | Trained auditor from Sales & Marketing, Finance or HR | Professional Services; Operations (incident procedure owner) |
| A-2027-06 | Q2 | sales, account-management, partners-and-vendors, demand-generation, market-and-customer-needs, customer-relationship-risk, licence-business (first) | High / Medium / Low | 6.1, 8.1, 9.1 | 9001, 27001 | Trained consultant, Professional Services (not presale on sampled deals) | Sales & Marketing; business developer for deals they worked on |
| A-2027-07 | Q2 | invoicing-and-finance, procurement-and-suppliers, liquidity | Medium | 7.1, 8.1, 9.1 | 9001, 14001, 27001 | Trained consultant, Professional Services; or Sales & Marketing auditor | Finance |
| A-2027-08 | Q3 | competence-and-training, resource-allocation, hr-management, absence-and-rehabilitation, salary-terms-and-benefits | Medium / Low | 7.1, 7.2, 7.3 | 9001, 14001, 27001 | Trained auditor from Sales & Marketing or Finance | Professional Services; HR (owns hr-management) |
| A-2027-09 | Q3 | document-control (follow-up) | High | 7.5.1, 7.5.2, 7.5.3 | 9001, 14001, 27001 | Trained consultant, Professional Services (a different one from A-2027-01 where possible) | Operations; CEO |
| A-2027-10 | Q3 | customer-feedback, continual-improvement, quality-control, internal-initiatives | Medium / Low | 9.1, 10.1 | 9001 | Trained consultant, Professional Services | Operations |
| A-2027-11 | Q3 | emergency-preparedness, business-travel-and-safety and environmental performance (aspects, travel, equipment) | Low | 6.1, 8.1, 9.1 | 14001, 27001 | Trained consultant, Professional Services | Finance (CFO is owner and Environmental Lead); Operations (owns business-travel-and-safety) |
| A-2027-12 | Q4 | internal-audit, monitoring-and-measurement, nonconformity-and-corrective-action (follow-up) | Medium / High | 9.1, 9.2.1, 9.2.2, 10.2 | 9001, 14001, 27001 | External auditor proposed (audits the IMS Owner's own management of the system); otherwise a trained consultant who has not led a 2027 audit | Operations; anyone who led a 2027 audit being sampled |
| A-2027-13 | Q4 | strategic-planning, management-review, communication, authorities-and-mandates, corporate-governance, engagement-and-organisational-health, work-environment | Medium / Low | 5.1, 5.2, 6.2, 7.4, 9.3.1, 9.3.2, 9.3.3 | 9001, 14001, 27001 | External auditor proposed, with a trained Professional Services or Sales auditor as second auditor | Operations (COO prepares the review); CEO |
| A-2027-14 | Q4 | it-infrastructure (follow-up), physical-security, ai-use | High / Medium / Low | 6.3, 7.1, 8.1 (+ Annex A sample) | 27001 | Trained consultant, Professional Services (a different one from A-2027-03 where possible) | Operations |
| A-2027-15 | Q4 | project-delivery, customer-onboarding (follow-up) | High | 8.1, 9.1, 10.2 | 9001 | Trained auditor from Sales & Marketing, Finance, HR or the business developer | As A-2027-04 |
| A-2027-16 | Q4 | support-and-incidents (follow-up), support-knowledge-and-problems | High / Low | 8.1, 9.1, 10.2 | 9001, 27001 | Trained auditor from Sales & Marketing, Finance or HR | As A-2027-05 |
| A-2027-17 | Q4 | licence-business (follow-up) | High | 8.1, 8.2, 9.1 | 9001, 27001 | Trained consultant, Professional Services | Sales & Marketing; business developer for deals they worked on |

**Audits with seven processes.** A-2027-06 is planned as one audit whose sample follows the customer chain from lead to licence and follow-up, with its own sample for customer relationship risk and partner responsibilities. A-2027-13 is planned as two review passes, each with its own time and sample: (1) strategic direction, authorities and the management review; (2) communication, work environment and organisational health. Each stays one audit only if the audit plan shows competence, independence and allotted time for both parts; otherwise it is split.

**Timing against certification.** The certification date is open (the CEO 2026-11-29: during 2027). The readiness audit, the first management review and the certification body's Stage 1 are aligned when the body and the date are chosen.

**Coverage check.** All 47 processes in the 2027 scope appear at least once; the two customer SaaS processes are future and are planned when a service goes live. All 26 assessable Harmonized Structure clauses
are covered at least once: 4.1–4.4, 5.1–5.3, 6.1–6.3, 7.1–7.4, 7.5.1–7.5.3, 8.1, 9.1, 9.2.1, 9.2.2,
9.3.1–9.3.3, 10.1, 10.2.

**Locations.** SW-IMS-PRO-003 and SW-IMS-MAN-004 name Karlstad, Stockholm and Uddevalla.
These are the offices Swedwise has today (annual report 2025, insurance letter 2025–2026). Each audit plan samples at least one office other than the
head office during the year, as well as remote work and work at customer sites.

## 7. The readiness audit (A-2027-01)

The first audit of the cycle, in Q1 2027 before the first management review (SW-IMS-REC-001). It asks one
question: can the management system be run as written? The answer is input to the review.

| Check | Evidence the auditor looks for | State on 2026-10-29 |
|---|---|---|
| Documents are approved and in force | Approval record, version, effective and review dates on each IMS document | 0 of 128 approved; dates `[TBD]` |
| One document ID per document | No two documents share an ID; references resolve | Collisions found (examples: SW-IMS-PRO-003 is both the audit procedure and, in SW-IMS-PRO-006, the root-cause reference; SW-IMS-FRM-005 is both the risk register form and, in SW-IMS-PRO-003, the corrective action request; SW-IMS-REG-003 is both the objectives register and the corrective action register; the KPI register is SW-IMS-REG-004 in SW-IMS-PRO-006 but SW-IMS-REG-008 here; SW-ISMS-REG-001 is the asset register's ID but the Statement of Applicability's in SW-IMS-MAN-006, while SW-IMS-MAN-009 gives the asset register SW-ISMS-REG-002) |
| Obsolete documents withdrawn | Document review log SW-IMS-FRM-001 | No log entries |
| Every IMS role has a job and a named person | Appointment record, role descriptions, SW-IMS-MAN-005 | Jobs settled 2026-10-29 for all roles except CISO and communication owner (proposed). No role has a named person |
| The manual names the IMS Owner | SW-IMS-MAN-005 section 4.2.3 | Says `[TBD]` and "may be the Quality Lead"; the organisation chart shows the 2025 units |
| One nonconformity procedure | Decision record | SW-IMS-PRO-005 is the one procedure; SW-IMS-PRO-009 obsolete (owner 2026-11-07) |
| Records have a home | Location column in each procedure's records table | `[TBD]` in every procedure checked |
| Staff know where the documents are | Interviews with 3–5 people across units | Not yet checked |

**Readiness audit outcome:** findings are raised as for any audit (SW-IMS-PRO-003 section 8.4). A
"Major" here means the IMS cannot yet be shown to a certification body. It does not trigger the
30-day clock until the Management Team has chosen the nonconformity procedure.

## 8. Before the first audit

| # | Action | Owner (job) | By |
|---|---|---|---|
| 1 | Management Team approves this programme | IMS Owner (COO) presents; Management Team approves | January 2027 [to confirm] |
| 2 | Select the auditor pool (section 4.4) and confirm independence per member | IMS Owner (COO), with CSO and CCO releasing time | January 2027 |
| 3 | Run SW-IMS-TRN-005 for the pool | IMS Owner (COO) | January 2027 |
| 4 | Decide external auditor for A-2027-12 and A-2027-13, and budget | Management Team | Q1 2027 management review |
| 5 | Decide where audit records live (audit plans, reports, findings). The hub's `management.audits` is proposed for release 1.3 and not built | IMS Owner (COO) | Before A-2027-01 |
| 6 | Notify auditees at least two weeks before each audit (SW-IMS-PRO-003 section 6.3) | Lead auditor | Per audit |

## 9. Programme review

The IMS Owner reviews this programme every quarter (SW-IMS-PRO-003 section 6.2) and after each management
review. A process moves up a level after a major nonconformity, a significant incident or complaint, or a
change of scope. The programme's own results are measured in SW-IMS-REG-008 (KPI-IMS-01 and KPI-IMS-02).

## Document Control

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-10-29 | IMS Owner (drafted in session) | First audit programme: 26 processes, 16 audits, independence rules, readiness audit |
| 1.0 (revised draft) | 2026-11-30 | IMS Owner (drafted in session) | All 49 processes of the register: 23 added to the existing 16 audits by owner unit, the two customer SaaS processes future (the CEO 2026-11-29), CISO = COO decided, document-control risk restated as measured |
| 1.0 (revised draft) | 2026-11-30 | IMS Owner (drafted in session) | Existing draft procedures named in rows 20, 22, 23 and 24; xECM registration stated as not verified; how A-2027-06 and A-2027-13 are sampled; timing against certification open |
| 1.0 (revised draft) | 2026-11-30 | IMS Owner (drafted in session) | Headcount re-measured in Entra (Professional Services 24 employees and 9 subcontractors, not 50); unverified revenue share removed from project-delivery |
| 1.0 (revised draft) | 2026-11-30 | IMS Owner (drafted in session) | Revenue split read from the Fortnox vouchers in Nexta (licences 60–61 %, consulting 36–39 %): licence-business raised to High with a Q4 follow-up audit A-2027-17; project-delivery states its measured share |

---

**Approval**

| Role | Name | Signature | Date |
|---|---|---|---|
| IMS Owner | | | |
| Management Team Representative | | | |
