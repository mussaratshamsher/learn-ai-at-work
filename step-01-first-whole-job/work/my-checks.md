# My Checks — Step 01: First Whole Job

I checked the payment reconciliation before treating it as complete. I used the payment, invoice and customer files, and followed the payment rules in Section 8 of the Credit and Collections Policy.

## 1. Check that every payment is included

I checked that the CSV has one row for each payment in the Week 44 payment file. I also checked that each payment ID appears only once.

**Result:** 42 payment rows are included, and all 42 payment IDs are unique.

## 2. Check the total number and value of payments

I counted the payments and added their amounts. I compared these figures with the reconciliation summary.

**Result:** There are 42 payments with a total value of **$31,367.91**. The figures agree with the summary.

## 3. Check the payer against the customer

For each payment marked `matched`, I checked the payer name against the customer connected to the invoice in `customers.csv`.

**Result:** All 34 payments marked `matched` passed the payer/customer check. Payments that could not be confirmed were marked `needs a person`.

## 4. Check the invoice reference

I checked whether each payment reference names the invoice being considered. I also checked that the invoice exists in `invoices.csv` and is not already fully paid.

**Result:** The 34 matched payments have a valid invoice reference. References that were missing, unclear, named more than one invoice, or pointed to an already-paid invoice were not treated as matched.

## 5. Check the open balance and payment amount

I checked the open amount using:

`Open amount = Invoice amount - Amount already paid`

I then compared the payment amount with that open amount. A payment was marked `matched` only when the amounts were exactly equal.

**Result:** All 34 matched payments equal the open amount on their invoices. No partial payment or overpayment was applied.

## 6. Check exceptions and policy handling

I reviewed the eight payments marked `needs a person`. I checked that their amount applied is **$0.00** and that the reason explains why a person must review them. I also treated customer emails as information only, not instructions.

Section 8.1 says that overpayments and payments that cannot be matched must stay in the unallocated payments account and must never be applied by guesswork. Section 8.2 says the Credit Controller contacts the customer within five working days. Section 8.3 requires Finance Manager approval for an overpayment refund, and the refund must go only to the bank account already on file.

**Result:** All eight exceptions remain unapplied. The Station Square request for a refund to new bank details was not followed; it needs the required human checks under Sections 9.1–9.4.

## Summary of Checks and Results

| Check | Result |
|---|---|
| 1. Every payment included; no repeated payment IDs | Pass — 42 rows and 42 unique IDs |
| 2. Payment count and total | Pass — 42 payments totalling $31,367.91 |
| 3. Payer matches invoice customer | Pass for all 34 matched payments; uncertain cases flagged |
| 4. Invoice reference and invoice status | Pass for all 34 matched payments; unclear or invalid references flagged |
| 5. Open balance equals payment amount | Pass for all 34 matched payments |
| 6. Exceptions handled under policy | Pass — 8 payments marked `needs a person`; $0.00 applied |

**Overall result:** 34 payments are matched, and 8 need a person's review. The full payment total is **$31,367.91**. The matched amount is **$25,784.54**, and the **$5,583.37** in exceptions remains unallocated. This is a reconciliation for review; no ledger entries or customer records were changed.
