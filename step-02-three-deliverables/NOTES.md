# Step 02 — One Job, Three Deliverables: Notes

## 1. Tools Used and Where Files Were Saved

I completed this step using both **Claude** and **ChatGPT**, working from the same source files (`copperleaf/invoices.csv`, `copperleaf/policies/credit-and-collections-policy.md`, and my checked `step-01-first-whole-job/work/claude/payment-matches.csv`)

| Tool | How I used it | Where it saved files first |
|---|---|---|
| Claude | Generated the settled open-invoice figures, Excel workbook, Word memo, and PowerPoint slides; also ran Round 1 review on the overdue memo. | Saved directly inside my workspace folder (`work/claude/`) or via file download when working in chat, which I kept in `step-02-three-deliverables/work/claude/`. |
| ChatGPT | Repeated the full job independently for `figures.csv`, the sheet, memo, and slides; ran its own Round 1 memo review, compared both AI reviews, and helped produce `work/memo-rounds.md`. | Generated files in its sandbox (`/mnt/data/...`) with download links in chat; I downloaded and organized them into `step-02-three-deliverables/work/chatgpt/`. |
| GitHub Desktop | Used to review local changes, commit, tag, and push only after all manual checks passed. | Local repository (`step-02-three-deliverables/`). |

---

## 2. Deliverables Produced

All required deliverables from the Step 02 plan are stored in `step-02-three-deliverables/work/`:

- **`work/claude/`**
  - `figures.csv` — 43 open invoices as of 2 November 2026 after applying the 34 matched payments from Step 01.
  - `aged-receivables.xlsx` — Two-tab workbook (`Invoices` with AutoFilter and frozen header sorted oldest-first; `Summary` using dynamic Excel formulas by age band and by customer).
  - `overdue-memo.docx` — One-page memo to Amira covering total owed, overdue exposure, accounts more than 30 days overdue, policy sections 4 and 5 actions, and decisions for Rosa and Amira.
  - `monday-slides.pptx` — Five-slide Monday meeting deck with doughnut and bar charts, top-five balances table, decisions, and `figures.csv` / 2 November 2026 footers.
- **`work/chatgpt/`**
  - `figures.csv`, `aged-receivables.xlsx`, `overdue-memo.docx`, and `monday-slides.pptx` — The same four deliverables produced through ChatGPT, verified for identical numbers and polished for clean XML structure, consistent summary formatting, and clear management wording without altering any figures or data.
- **`work/memo-rounds.md`** — Side-by-side comparison of the Round 1 grades and feedback from GPT (`8.5/10`) and Claude (`6.5/10`), consolidated improvement points, and pre-finalization checks.
- **Optional paid-plan deliverable (`work/dashboard-note.md`):** Not created, as I did not use a paid Google Drive connector for a live dashboard in this step.
- **Standalone check file (`work/my-checks.md`):** My hand-worked totals and check results are documented in Section 4 below (and can be saved separately to `work/my-checks.md` before final tagging if needed).

---

## 3. Claude vs. ChatGPT Comparison

| Area | Comparison |
|---|---|
| **Band totals and figures** | **Identical.** Both runs produced the exact same 43 open invoices, `$40,048.40` grand total, `$20,526.44` overdue (`$19,442.38` undisputed + `$1,084.06` disputed), `$19,521.96` not yet due, and identical age-band and top-five customer totals. |
| **Excel sheet (`aged-receivables.xlsx`)** | Both tools produced a clean two-sheet workbook with AutoFilter, frozen top row, and live formulas (`SUMPRODUCT`, `SUM`, `SUMIFS`, `_xlfn.MAXIFS`, plus a `0.00` cross-check row). After polishing the ChatGPT workbook's total-row styling and integer formatting on the Summary tab, both are clear and ready to sort and filter. |
| **Word memo (`overdue-memo.docx`)** | Both tools fit the memo on one A4 page, cited the right policy sections (`4.1`–`4.3`, `5.1`–`5.3`, `6.2`, `6.3`, `8.1`, `8.2`, `10.4`), and avoided guessing on the unapplied `$2,838.61` Westgate payment (`PAY-9038`). After applying the Dr. Gilsdorf review insights, the ChatGPT draft reads slightly cleaner on the `customers.csv` credit-limit caveat (`60-day hold not triggered; limit check pending`). |
| **PowerPoint slides (`monday-slides.pptx`)** | Both delivered the requested five-slide structure with clean Copperleaf colors, a doughnut chart on Slide 2, a bar chart on Slide 3, a top-five table on Slide 4, and three decision cards on Slide 5. ChatGPT's initial export had a few extra spaces and duplicate paragraph-property tags in the underlying XML, which I cleaned up so the deck opens cleanly and stays crisp. |
| **Where files were saved** | Claude wrote directly into the local project folder (`work/claude/`) when given folder access (or offered downloads in chat), whereas ChatGPT generated files inside its temporary sandbox and required downloading each file manually into `work/chatgpt/`. |

---

## 4. Self-Calculations and Check Results

Before keeping any deliverable, I verified all numbers from `figures.csv`, checked formulas in `aged-receivables.xlsx`, confirmed agreement across the sheet, memo, and slides, and checked every policy claim against `copperleaf/policies/credit-and-collections-policy.md`. **All checks passed with no calculation or data mistakes.**

### A. Grand total and age-band totals (worked out by hand from `figures.csv`)

Adding all 43 open invoice amounts in `figures.csv` gives **$40,048.40**:

| Age band | Invoice count | Hand-checked total | Matches `Summary` formula (`C5:C10`)? |
|---|---:|---:|---|
| Not yet due (`<= 0` days) | 25 | $19,521.96 | Pass (`=SUMPRODUCT(...)` = $19,521.96) |
| 1–30 days overdue | 12 | $12,722.96 | Pass (`=SUMPRODUCT(...)` = $12,722.96) |
| 31–60 days overdue | 4 | $5,304.66 | Pass (`=SUMPRODUCT(...)` = $5,304.66) |
| 61–90 days overdue | 1 | $1,414.76 | Pass (`=SUMPRODUCT(...)` = $1,414.76) |
| Over 90 days overdue | 0 | $0.00 | Pass (`=SUMPRODUCT(...)` = $0.00) |
| Disputed (kept outside bands) | 1 | $1,084.06 | Pass (`=SUMPRODUCT(...)` = $1,084.06) |
| **Grand total** | **43** | **$40,048.40** | **Pass (`=SUM(C5:C10)` = $40,048.40)** |

- **Overdue check:** `$12,722.96 + $5,304.66 + $1,414.76 + $1,084.06 = $20,526.44` (18 invoices, `51.3%` of total owed). Excluding the disputed invoice gives `$19,442.38` undisputed overdue (`$6,719.42` more than 30 days overdue undisputed; `$7,803.48` more than 30 days overdue including disputed).
- **Top five accounts check:** `C001 ($10,211.79) + C019 ($7,538.14) + C015 ($6,484.91) + C024 ($2,417.84) + C007 ($2,157.01) = $28,809.69` (`71.9%` of `$40,048.40`; `C001` alone is `25.5%`).

### B. Three invoice ages worked out by hand (report date: Monday 2 November 2026)

1. **Not yet due — `INV-4247` (C016, Bluebell Tea House, $100.99):**
   Due date `2026-11-04`. From `2026-11-04` to `2026-11-02` is `-2` days (`2` days before due). Matches `-2` and `Not yet due`.
2. **1–30 days — `INV-4224` (C019, Westgate College Catering, $3,037.99):**
   Due date `2026-10-18`. October has 31 days: `(31 - 18) + 2 = 13 + 2 = 15` days overdue. Matches `15` and `1-30`.
3. **One of the oldest — `INV-4141` (C001, $1,414.76):**
   Due date `2026-08-22`. August has 31 days (`31 - 22 = 9`), September has `30`, October has `31`, plus `2` days in November: `9 + 30 + 31 + 2 = 72` days overdue. Matches `72` and `61-90`.

### C. Step 02 checklist verification

| Check | What I verified | Result |
|---|---|---|
| **1. Grand total by hand** | Summed all 43 rows in `figures.csv` (`$40,048.40`); matches `Summary!C11`, `Summary!C12`, and `Summary!C36` (`0.00` check difference). | Pass |
| **2. Three ages by hand** | Checked `INV-4247` (`-2`, Not yet due), `INV-4224` (`15`, 1–30), and `INV-4141` (`72`, 61–90) from due dates to `2026-11-02`. | Pass |
| **3. Matched payments applied** | Checked `INV-4215` (Sunny Side Diner, `$792.45`, `PAY-9001`) and `INV-4258` (Bluebell Tea House, `$401.77`, `PAY-9002`); neither appears in `figures.csv`. | Pass |
| **4. Disputed invoice separated** | Verified `INV-4199` (C004 Brickyard Bistro, `$1,084.06`, `33` days overdue) is on its own `Disputed` line and excluded from the `31-60` band. | Pass |
| **5. Sheet uses formulas** | Inspected `Summary` cells `B5:C11`, `C12:C13`, and `C17:D37`; all totals use `SUMPRODUCT`, `SUM`, `ROUND`, `SUMIFS`, and `_xlfn.MAXIFS`, not typed numbers. | Pass |
| **6. All three deliverables agree** | Verified `$40,048.40` total owed, `$20,526.44` overdue, `$19,521.96` not yet due, `$6,719.42` past 30 days (undisputed), and `$1,084.06` disputed match across Excel, Word, and PowerPoint. | Pass |
| **7. Every policy claim is right** | Checked sections `4.1`–`4.3` (hold at >60 days or >10% over limit; Finance Manager approves; Owner told same day if limit >10,000), `5.1`–`5.3` (7/21/35/45/60-day schedule; no automatic sends), `6.2`–`6.3` (reminders stop on disputed invoice; Rosa approves credit notes up to `2,500`), `8.1`–`8.2` (no guesswork on `PAY-9038`; contact within 5 working days), and `10.4` (human review). | Pass |

*(Note on `C001`, `C007`, `C009`, `C015`, `C025`: because `customers.csv` was not attached in the ChatGPT run, those accounts correctly show `(name not in files)` / `name not on file` rather than guessing names, and the memo rightly flags the `customers.csv` credit-limit check as pending before acting.)*

---

## 5. Memo Review Rounds (Dr. Gilsdorf Method)

To improve `overdue-memo.docx` without changing any verified figures, I ran an independent review and grade in both **Claude** and **ChatGPT**, compared the two reviews inside ChatGPT, and saved the combined record in `work/memo-rounds.md`:

| Reviewer | Grade | Key takeaway |
|---|---:|---|
| **GPT — Round 1** | **8.5 / 10** | Accurate figures and policy citations; suggested sharper executive focus, resolving the `customers.csv` credit-limit check, highlighting Westgate's unapplied `PAY-9038` (`$2,838.61`), and cleaner management-facing wording. |
| **Claude — Round 1** | **6.5 / 10** | Numerically accurate, but key decisions and `C001` exposure were buried; recommended leading with action owners, deadlines, and removing internal drafting phrases. |

Comparing both reviews in ChatGPT confirmed that **all figures reconciled with `figures.csv`** and **no policy rules were violated**—the main gap was executive presentation and clarity rather than math. I recorded the five prioritized improvements and pre-finalization checks in `work/memo-rounds.md`, and applied wording and formatting refinements to `work/chatgpt/overdue-memo.docx` while preserving every figure.

---

## 6. Time Taken

- **Estimated by bootcamp:** 6 to 8 hours (including reading)
- **Actual time:** About **5 hours** total across reading, settling `figures.csv`, building the deliverables in Claude and ChatGPT, running the manual calculations and cross-checks, and completing the memo review comparison in `work/memo-rounds.md`.

---

## 7. Reflection

- **Learned:** Starting from one settled, hand-checked `figures.csv` is what keeps a spreadsheet, a Word memo, and a slide deck consistent; formatting and AI grades only matter after the underlying numbers and policy citations match the source files.
- **Hard:** Spotting subtle differences between what an AI file shows on screen and what is actually inside it—such as missing `customers.csv` context, wording about whether the 10% credit-limit hold rule had been checked, and minor XML/formatting quirks in downloaded `.pptx` and `.docx` files. Reviewing the raw files and comparing independent reviews from both Claude and ChatGPT helped catch and clean up every gap without touching the data.
- **Next on my own:** Before Step 03, copy my checked self-calculations into a standalone `work/my-checks.md` if required for final submission, and read [What happens when you send a message](https://agentfactory.panaversity.org/claude-and-chatgpt-2/behind-the-screen/what-happens-when-you-send-a-message/) and [Staying safe: a locked office and a second signature](https://agentfactory.panaversity.org/claude-and-chatgpt-2/behind-the-screen/staying-safe-a-locked-office-and-a-second-signature/) in the book so I understand how permissions and file access differ across local folders and web chats.
