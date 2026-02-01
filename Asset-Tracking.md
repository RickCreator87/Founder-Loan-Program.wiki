# Asset Tracking

## Purpose
The Asset Tracking System provides a transparent, auditable, and protocol‑driven method for recording all hardware, software, subscriptions, and shared resources purchased or used within the GitDigital ecosystem. It ensures:

- Clear ownership and responsibility  
- Accurate financial reporting  
- Cross‑linking with the [[Founder Loan Ledger]]  
- Compliance‑aligned documentation for taxes, audits, and future investors  
- Deterministic lifecycle management for every asset  

This system is part of the broader Founders Loan Program and GitDigital’s operational governance.

---

### Objectives
- Maintain a complete, up‑to‑date registry of all business assets  
- Track depreciation, renewal dates, and replacement cycles  
- Link asset purchases to ledger entries and approvals  
- Support multi‑founder and multi‑org scaling  
- Provide audit‑ready documentation for financial and operational reviews  

---

# Asset Categories
## Assets are grouped into standardized categories for clarity and reporting.

### 1. Hardware
Examples:
- Laptops  
- Monitors  
- Storage devices  
- Networking equipment  
- Mobile devices  

### 2. Software Licenses
Examples:
- IDEs  
- Productivity tools  
- Security tools  
- Design tools  

### 3. Subscriptions
Examples:
- Cloud services  
- Hosting  
- SaaS platforms  
- API usage plans  

### 4. Shared Resources
Examples:
- Co‑working memberships  
- Shared equipment  
- Multi‑user licenses  

---

# Asset Record Structure
## Each asset entry must include the following fields:

| Field | Description |
|-------|-------------|
| Asset ID | Unique identifier (e.g., AS-2026-0041) |
| Category | Hardware, Software, Subscription, Shared Resource |
| Name | Asset name or product title |
| Description | Purpose and usage context |
| Purchase Date | ISO‑8601 date |
| Cost | USD amount |
| Linked Ledger Entry | Entry ID from [[Founder Loan Ledger]] |
| Owner / Custodian | Founder or contributor responsible |
| Location | Physical or digital location |
| Renewal Date | For subscriptions (optional) |
| Depreciation Schedule | If applicable |
| Status | Active, Retired, Replaced, Lost, etc. |

---

# Lifecycle Stages

## 1. Acquisition
- Asset purchased  
- Draft ledger entry created  
- Asset record created  
- Cross‑link established  

## 2. Approval
- Dual‑founder approval required  
- Ledger entry locked  
- Asset record becomes active  

## 3. Active Use
- Assigned to a founder or contributor  
- Usage notes may be added  
- Renewal reminders tracked (if subscription)  

## 4. Review
Periodic review includes:
- Condition checks  
- Renewal decisions  
- Depreciation updates  
- Replacement planning  

## 5. Retirement
When an asset is no longer in use:
- Status updated to “Retired”  
- Replacement asset linked (if applicable)  
- Ledger adjustment created (if required)  

---

### Cross‑Linked Systems
Asset Tracking integrates with:

- [[Founder Loan Ledger]] — for purchase and reimbursement entries  
- [[Founder Loan Protocol]] — for approval and metadata rules  
- [[Emergency & Sponsorship Funds]] — if asset was purchased under special conditions  
- Governance Model — for ownership, responsibility, and review cycles  

---

### Compliance Requirements
- All assets must have a linked ledger entry  
- All purchases must follow dual‑founder approval  
- All renewals must be logged  
- All depreciation schedules must be consistent and documented  
- All sensitive identity fields must use placeholders until replaced securely  

---

### Reporting
The Asset Tracking System supports:

- Annual asset reports  
- Depreciation summaries  
- Renewal calendars  
- Audit exports  
- Replacement planning  

These reports can be generated manually or automated via future GitDigital bots.

---

# Footnotes
1. Asset records must never be deleted; corrections require adjustment entries.  
2. All assets must be linked to a ledger entry for financial integrity.  
3. Depreciation schedules should follow consistent accounting standards.  
4. Placeholder fields must be used for sensitive identity information.  

---

