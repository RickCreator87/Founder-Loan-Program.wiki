# Founder Loan Ledger

---

## Founder Loan Ledger

### Purpose
The Founder Loan Ledger is the authoritative, audit‑ready record of all personal funds contributed by founders to support GitDigital operations. It ensures:

- Transparent tracking of every dollar entering the business  
- Clear separation between personal and business finances  
- Dual‑founder protection and fairness  
- Compliance‑aligned documentation for taxes, audits, and future investors  

This ledger is part of the broader Founders Loan Program.  
See: [[Home]]

---

### Ledger Structure
Each entry in the ledger follows a deterministic schema to ensure consistency and auditability.

#### Required Fields
| Field | Description |
|-------|-------------|
| Entry ID | Unique identifier (e.g., FL-2026-0012) |
| Date | ISO‑8601 date of transaction |
| Founder | Which founder contributed or received funds |
| Category | Expense, Contribution, Reimbursement, Repayment |
| Amount | USD amount (positive = business owes founder; negative = repayment) |
| Description | Clear explanation of the transaction |
| Linked Asset | Optional — hardware/software tracked in Asset Registry |
| Receipt / Proof | Optional — link to uploaded file or folder |
| Approval Metadata | Timestamp + approving founder |

---

### Categories

1. Contribution
Personal funds used to pay for business expenses.  
Increases founder loan balance.

2. Business Expense (Paid Personally)
Operational costs paid out‑of‑pocket.  
Examples include:
- Hardware  
- Software subscriptions  
- Travel  
- Infrastructure fees  

3. Reimbursement
Business pays back the founder.  
Decreases founder loan balance.

4. Repayment
Formal repayment of the founder loan.  
Decreases founder loan balance.

---

### Entry Lifecycle
Every ledger entry follows a predictable lifecycle:

1. Draft Entry Created  
2. Receipt / Proof Attached (if applicable)  
3. Dual‑Founder Approval  
4. Entry Locked  
5. Ledger Balance Updated  
6. Cross‑Linked to:
   - Asset Tracking (if hardware/software)  
   - Sponsorship Fund (if contributor‑related)  
   - Emergency Fund (if urgent operational need)  

See: [[Approval Workflow]]

---

#### Ledger Balance Calculation
The ledger balance is computed as:

`
Total Contributions
+ Personal Expenses Paid
- Reimbursements
- Repayments
= Current Founder Loan Balance
`

Each founder has an individual balance, plus a combined program balance.

---

Cross‑Linked Systems
This ledger integrates with:

- [[Founder Loan Protocol]] — rules governing entries  
- [[Asset Tracking]] — for hardware/software purchases  
- [[Emergency & Sponsorship Funds]] — for special allocations  
- [[Governance Model]] — approval and oversight  

---

Footnotes
1. All sensitive identity fields must use placeholders until replaced in a secure environment.  
2. Ledger entries should never be deleted; corrections must be made via adjustment entries.  
3. This ledger is designed to be compatible with future business credit and grant programs.

---

