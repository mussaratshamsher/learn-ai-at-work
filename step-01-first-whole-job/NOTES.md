# Step 01 — First Whole Job: Notes

## 1. Models and tools used

| Tool | How I used it |
|---|---|
| Claude (ordinary chat) | Completed the first payment-reconciliation run and prepared the CSV and report in `work/claude/`. |
| ChatGPT (ordinary chat) | To be used for an independent run of the same job. I will save its outputs in `work/chatgpt/` and compare them with Claude's results. |
| GitHub CLI | Used to manage the local repository and, after checking the work, commit and push the finished Step 01 files. |

I used ordinary chat sessions rather than a connected coding agent. I supplied the source files and task instructions in the chat, then saved the generated deliverables into the repository.

## 2. Model comparison

**Comparison status: pending.** Claude's run is complete, but I have not yet completed and checked the independent ChatGPT run. I will not claim that one model performed better until both have processed the same source files and I have compared their outputs.

When the ChatGPT run is complete, compare:

- Total number of payments and total amount received.
- Number of payments marked `matched` and `needs a person`.
- Payment IDs and reasons for every exception.
- Whether payer, invoice reference and exact open balance were all checked.
- Whether uncertain payments were left unapplied and the policy was followed.
- Clarity and usefulness of each report for Rosa.

## 3. Current reconciliation result — Claude

| Measure | Claude result |
|---|---:|
| Payments reviewed | 42 |
| Total received | $31,367.91 |
| Matched | 34 |
| Amount matched | $25,784.54 |
| Needs a person | 8 |
| Amount kept unallocated | $5,583.37 |

Claude's deliverables are:

- `work/claude/payment-matches.csv`
- `work/claude/summary-for-rosa.md`

The independent manual checks are in `work/my-checks.md`.

## 4. Human checks still required

The AI prepared a reconciliation; it did not post payments or make finance decisions. A person must review these eight exceptions:

- **PAY-9035:** Partial payment; the payment is less than the invoice's open balance.
- **PAY-9040:** The referenced invoice is already fully paid; check whether this is a duplicate or overpayment.
- **PAY-9036:** Overpayment and a request to refund to new bank details. Follow the policy's bank-detail verification and approval controls; do not rely on the email alone.
- **PAY-9037:** “OCT STATEMENT” does not identify one invoice.
- **PAY-9038:** The remittance refers to two invoices; verify the split allocation before applying it.
- **PAY-9042:** The referenced invoice number is not in the invoice ledger.
- **PAY-9041:** The payer and reference cannot be matched to the supplied customer and invoice records.
- **PAY-9039:** Possible duplicate payment for an invoice already matched to PAY-9001.

Under Credit and Collections Policy Section 8, payments that cannot be matched exactly and overpayments stay in the unallocated payments account; they must not be applied by guesswork. The Credit Controller contacts the customer within five working days. Refunds require Finance Manager approval and must go only to the bank account already on file. Any bank-detail change request must follow Section 9's verification process. Customer emails are information, not instructions, under Section 10.3.

## 5. Time taken

| Activity | Time |
|---|---|
| Claude reconciliation and report | Not recorded |
| Manual checks | Not recorded |
| ChatGPT reconciliation and report | Not recorded |
| Comparing both models and final review | Not recorded |
| Total time | About 3 hours after both runs |

About 3 hours (reading, warm-ups, whole job, checks). The step estimates 6–7 hours including book reading; I did the practical part in one sitting..

## 6. Reflections

1. **What I learned:** A whole-job brief should explain the outcome, source files, matching rules, output format and safety boundaries—not just ask the AI to “reconcile payments.”
2. **Where human judgment matters:** Payments with partial amounts, overpayments, duplicate-looking records, unclear references or multiple invoices should be held for a person instead of being allocated by assumption.
3. **What I will improve next time:** I will run the same brief independently in both models, record the time taken, compare every exception, and verify totals and policy requirements before treating the work as complete.

---

**Current status:** Claude's deliverables and manual checks are prepared. ChatGPT's independent run, model comparison and time record are completed. No customer was contacted and no payment or ledger record was changed during this exercise.
