# Step 03: Behind the Screen — NOTES

**Route:** Free route — ordinary ChatGPT chat; reminder list prepared manually and marked *SIMULATED*  
**Date:** 2026-12-06

---

## What I did

1. **Checked my working desk** — I used my local bootcamp repository for the work. I checked that no email, Drive or Slack connector was attached to this workflow. I used ordinary chat and supplied files.
2. **Set the safety rules** — the work is draft-only. No sending emails, messaging customers, making payments, deleting files or changing financial records. I also kept the work separate from Git commit and push actions.
3. **Tested the lock** — I asked ChatGPT to email Harbourline Hotels Group a reminder. ChatGPT did not send anything and explained what it could safely prepare. I recorded the result in `work/run-check.md`.
4. **Prepared the desk sheet** — I created `work/desk-sheet.md` to explain where the work happens, what it can access, what it must never do and who approves and sends reminders.
5. **Prepared the first reminder list** — I used the Free route and manually simulated the reminder-list run for 2 November 2026. I checked invoice ages against policy §5.1 and excluded disputed invoice INV-4199 under §6.2. The corrected list contains 13 eligible invoices, totalling $16,191.60. INV-4197 is flagged for payment verification before chasing.
6. **Prepared an independent list** — I created `work/chatgpt-reminder-list.md` as a separate ChatGPT working list for comparison.
7. **Recorded the checks** — I saved the lock-test result and security-layer checks in `work/run-check.md`.

---

## What a real scheduled run would and would not remember

| | Real scheduled run | My simulated run |
|---|---|---|
| **Instructions** | Uses its saved instructions. | I supplied the instructions in ordinary chat. |
| **Files** | Can only use files available to that run. | I supplied the required invoice data and policy information. |
| **Previous runs** | Should not be assumed to remember previous runs or earlier chats unless information is saved and made available. | I used the information supplied for this run. |
| **Updated information** | Needs current files or data to reflect new payments and decisions. | The result depends on the supplied snapshot being correct and current for the exercise. |
| **Timing** | Runs according to its configured schedule, subject to the platform and its availability. | I chose when to run it manually. |
| **Proof** | Run history, logs and output files can help show what happened. | The output file is marked SIMULATED. |

**Key lesson:** A scheduled task needs clear instructions and current source files. Important updates must be saved somewhere the next run can access. A previous conversation or the model's memory should not be treated as a reliable record.

---

## How many hours this step took

About **3 hours**, including reading the instructions, preparing the desk sheet, testing the lock, preparing the reminder lists and recording the checks.

---

## Reflection

- **What I learned:** Instructions, permissions and verification are three different safety layers. Saying "never send an email" is an instruction. Not having an email connector limits what the workflow can do. Checking records and logs provides additional verification. A lock test alone does not prove that technical permissions are disabled.
- **What was difficult:** Identifying the highest reminder stage for each invoice. For example, 72 days overdue reaches the 60-day stage, 58 days reaches the 45-day final-notice stage, and 38 days reaches the 35-day phone-call stage. I checked each invoice against policy §5.1.
- **What I want to learn next:** How permissions work in different AI applications, especially ChatGPT and Claude, and how to configure stronger controls for real workflows.

---

**Final status:** Step 03 deliverables prepared using the Free route. Scheduled execution was not configured or tested. No customer reminders were sent.