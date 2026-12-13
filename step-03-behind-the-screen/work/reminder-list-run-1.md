# Payment Reminder List — Draft Run 1 

**Run type:** Simulated — manual run using the free route  
**As of:** Monday, 2 November 2026  
**Policy version:** Copperleaf Credit and Collections Policy v4.0  
**Files used:**
- `step-02-three-deliverables/work/claude/figures.csv`
- `copperleaf/policies/credit-and-collections-policy.md`
- `customers.csv`
- `payment-matches.csv`

**DRAFT ONLY — SEND NOTHING, CONTACT NOBODY.**

A person must review and send every customer message. No automated reminders are permitted (§5.3).

---

## 1. Highest stage reached per overdue invoice

| Days overdue | Stage reached | Action / Responsible person | Invoice | Customer | Open amount |
|---:|---|---|---|---|---:|
| **72** | Account hold | Credit Controller proposes; Finance Manager approves | INV-4141 | Harbourline Hotels Group | $1,414.76 |
| **58** | Final notice | Finance Manager signs and sends | INV-4161 | Harbourline Hotels Group | $1,115.12 |
| **38** | Phone call | Credit Controller calls accounts contact | INV-4193 | Harbourline Hotels Group | $2,583.78 |
| **37** | Phone call | Credit Controller calls accounts contact | INV-4196 | Pocket Espresso Bar | $210.07 |
| **36** | Phone call — pending verification | Check payment allocation before chasing | INV-4197 | Westgate College Catering | $1,395.69 |
| **29** | Second reminder | Credit Controller sends reminder and account statement | INV-4207 | Harbourline Hotels Group | $2,852.39 |
| **29** | Second reminder | Credit Controller sends reminder and account statement | INV-4206 | Pocket Espresso Bar | $129.15 |
| **19** | Friendly reminder | Credit Controller drafts email | INV-4217 | Seven Bridges Hostel | $341.14 |
| **17** | Friendly reminder — payment check | Verify unapplied payment before chasing | INV-4220 | Riverside Deli | $495.46 |
| **16** | Friendly reminder | Credit Controller drafts email | INV-4221 | Maple Court Care Home | $1,487.44 |
| **15** | Friendly reminder | Credit Controller drafts email | INV-4224 | Westgate College Catering | $3,037.99 |
| **9** | Friendly reminder | Credit Controller drafts email | INV-4231 | Westgate College Catering | $941.00 |
| **8** | Friendly reminder | Credit Controller drafts email | INV-4234 | Fig & Honey Patisserie | $187.61 |

### Reconciliation of the list

| Category | Invoices | Amount |
|---|---:|---:|
| Account hold | 1 | $1,414.76 |
| Final notice | 1 | $1,115.12 |
| Phone calls | 3 | $4,189.54 |
| Second reminders | 2 | $2,981.54 |
| Friendly reminders | 6 | $6,490.64 |
| **Total** | **13** | **$16,191.60** |

**Payment-verification exceptions included in the total:** $1,891.15.

- INV-4197: $1,395.69
- INV-4220: $495.46

**Remaining balance excluding these two pending-verification invoices:** $14,300.45 across 11 invoices.

These figures represent open balances in `figures.csv`, not confirmed amounts ready for collection.

---

## 2. Important account-level actions

### Harbourline Hotels Group

Four overdue invoices:

- INV-4141 — 72 days — $1,414.76
- INV-4161 — 58 days — $1,115.12
- INV-4193 — 38 days — $2,583.78
- INV-4207 — 29 days — $2,852.39

**Combined overdue amount: $7,966.05.**

Treat these as one account conversation rather than four unrelated customer chases.

Required actions:

1. Credit Controller proposes the account hold.
2. Rosa, Finance Manager, approves the hold.
3. Amira, Owner, is informed the same day because Harbourline's credit limit is $25,000, above $10,000.
4. Rosa signs and sends the final notice for INV-4161.
5. Credit Controller handles the phone call and second reminder for the remaining invoices at their respective stages.

No new credit orders should be delivered while the account is on hold (§4.1–4.3).

### Westgate College Catering

Three overdue invoices:

- INV-4197 — 36 days — $1,395.69
- INV-4224 — 15 days — $3,037.99
- INV-4231 — 9 days — $941.00

**Combined overdue amount: $5,374.68.**

Payment PAY-9038 ($2,838.61) references both INV-4197 and INV-4256.

The amounts are:
- INV-4197: $1,395.69
- INV-4256: $1,442.92
- Combined: $2,838.61

The payment remains unapplied. The Credit Controller must verify the customer's allocation and the ledger before chasing INV-4197. Do not allocate the payment automatically.

The other two invoices remain subject to the normal reminder schedule.

---

## 3. Excluded and pending-verification invoices

| Invoice | Customer | Amount | Reason |
|---|---|---:|---|
| INV-4199 | Brickyard Bistro | $1,084.06 | Disputed; reminders stop until dispute is settled (§6.2). |

### Payments requiring human verification

**INV-4220 — Riverside Deli**

- Open invoice: $495.46
- Payment: PAY-9037, $495.46
- Reference: `OCT STATEMENT`
- Issue: Payment reference does not identify a particular invoice.

The Credit Controller must contact the customer within five working days to identify the payment (§8.1–8.2). Do not assume that it belongs to INV-4220 simply because the amounts match.

If the payment is confirmed, properly allocated and reflected in the ledger, update the reminder list before sending.

**INV-4197 — Westgate College Catering**

- Open invoice: $1,395.69
- Payment: PAY-9038, $2,838.61
- Issue: Payment references two invoices and requires human confirmation and allocation.

Do not chase INV-4197 until the payment has been investigated and the ledger updated.

---

## 4. Policy and approval responsibilities

| Action | Responsible person |
|---|---|
| Prepare friendly reminders | Credit Controller |
| Prepare second reminders and statements | Credit Controller |
| Make collection phone calls | Credit Controller |
| Propose account hold | Credit Controller |
| Approve account hold | Finance Manager (Rosa) |
| Sign and send final notice | Finance Manager (Rosa) |
| Notify Owner about Harbourline hold | Finance Manager |
| Verify unapplied payments | Credit Controller |
| Review AI-prepared work | Person using the draft |

No AI tool may send reminders automatically. Every customer message must be checked and sent by a person (§5.2–5.3, §10.4, §11).

---

## 5. Final checks before sending

1. Check the current ledger for subsequent payments and credits.
2. Resolve PAY-9038 before chasing INV-4197.
3. Resolve PAY-9037 before chasing INV-4220.
4. Confirm that disputed INV-4199 remains excluded.
5. Confirm the Harbourline hold approval and Owner notification.
6. Ensure Rosa signs the final notice for INV-4161.
7. Check whether any reminders have already been sent.
8. Have the responsible person review and send each approved message.

---

**Run status:** Simulated — Draft only.  
**Invoices listed:** 13  
**Gross open amount:** $16,191.60  
**Payment-verification exceptions:** 2  
**Disputed invoices excluded:** 1  
**Messages sent:** 0

*Generated for Step 03 of the CCAO-F Bootcamp. All calculations are based on the supplied figures.csv and the position at 2 November 2026. No ledger changes, customer contact or payment allocations have been made.*