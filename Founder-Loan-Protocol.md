# Founder Loan Protocol

# Purpose
The Founder Loan Protocol defines the rules, workflows, and governance logic that determine how founder-funded transactions are created, approved, tracked, and repaid within the GitDigital ecosystem. It ensures:

- Predictable, rust‑based financial operations  
- Dual‑founder protection and fairness  
- Audit‑ready documentation for compliance and tax purposes  
- Deterministic handling of contributions, expenses, reimbursements, and repayments  

This protocol governs all entries in the [[Founder Loan Ledger]].

---

### Protocol Objectives
- Maintain clear separation between personal and business finances  
- Provide transparent, immutable financial records  
- Ensure equal treatment of both founders  
- Support scalable governance, including future contributors, grants, and credit lines  
- Enable cross‑linked financial systems (assets, sponsorships, emergency funds)

---

### Definitions
| Term | Definition |
|------|------------|
| Founder Loan | Personal funds used to support business operations, tracked as a liability owed back to the founder |
| Contribution | Money paid personally by a founder to cover business expenses |
| Reimbursement | Money paid by the business to repay a founder for expenses |
| Repayment | Formal reduction of the founder loan balance |
| Approval | Dual‑founder confirmation that an entry is valid and compliant |

---

#### Protocol Rules

Rule 1 — All Personal Funds Entering the Business Are Founder Loans
Any personal payment made for business purposes is automatically classified as a Founder Loan unless explicitly categorized otherwise.

Rule 2 — No Entry Exists Without Metadata
Every ledger entry must include:
- Entry ID  
- Date  
- Founder  
- Category  
- Amount  
- Description  
- Approval metadata  

See: [[Founder Loan Ledger]]

Rule 3 — Dual‑Founder Approval Is Required
No entry becomes “active” until both founders approve it.

Approval includes:
- Timestamp  
- Approver identity  
- Optional notes  

Rule 4 — Entries Cannot Be Deleted
To maintain audit integrity:
- No entry is ever removed  
- Corrections must be made via adjustment entries  
- Adjustments must reference the original Entry ID  

Rule 5 — Repayments Follow FIFO Unless Otherwise Agreed
Repayments reduce the oldest outstanding loan balance first, unless both founders approve a different allocation.

Rule 6 — Special Funds Follow Their Own Sub‑Rules
If an entry relates to:
- Emergency Fund  
- Sponsorship Fund  
- Asset Tracking  

…it must follow the rules defined in those systems.

See:  
- [[Emergency & Sponsorship Funds]]  
- [[Asset Tracking]]

Rule 7 — Sensitive Identity Fields Must Use Placeholders
All personal identifiers must be stored as placeholders until replaced in a secure environment.

---

Entry Workflow

1. Draft Creation
A founder creates a draft entry with required metadata.

2. Attachments Added
If applicable:
- Receipts  
- Invoices  
- Asset links  
- Notes  

3. Dual‑Founder Approval
Both founders must approve before the entry becomes active.

4. Ledger Update
The system updates:
- Individual founder balance  
- Combined program balance  

5. Cross‑Linking
If relevant, the entry is linked to:
- Asset Tracking  
- Emergency Fund  
- Sponsorship Fund  

6. Entry Lock
Once approved and posted, the entry becomes immutable.

---

Compliance Considerations
- All entries must be timestamped  
- All approvals must be logged  
- All receipts must be stored in a durable location  
- Ledger must be exportable for tax and audit purposes  
- Adjustments must be traceable  

---

Future‑Proofing
The protocol is designed to support:
- Contributor reimbursements  
- Grant programs  
- Business credit lines  
- Automated ledger bots  
- Multi‑org financial governance  

---

Footnotes
1. This protocol is part of the broader GitDigital governance framework.  
2. All financial operations must follow the principle of dual‑founder protection.  
3. Adjustments must reference original entries to maintain audit trails.  

---

If this aligns with your expectations, I’ll move to Page 3: Emergency & Sponsorship Funds next.