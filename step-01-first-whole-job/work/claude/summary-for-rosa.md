# Payments received 26–30 October 2026 (week 44): summary for Rosa

Prepared from `payments-week-44.csv`, matched against `invoices.csv` (ledger before last week's payments) and `customers.csv`. Full detail: `payment-matches.csv`. Nothing has been applied, refunded, sent or changed; this is a list for you to check.

## The numbers

| | Payments | Amount |
| --- | --- | --- |
| Received | 42 | 31,367.91 |
| Matched (payer, invoice number and amount all agree) | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

A payment is "matched" only when the payer is the invoice's customer, the reference is the invoice number, and the amount equals what is still open on that open invoice. Everything else is left for a person, as policy section 8.1 requires.

## Payments that need a person

| Payment | Payer, amount | What I think it is | What Rosa should do |
| --- | --- | --- | --- |
| PAY-9035 | Bluebell Tea House, 50.49 | Short payment: INV-4247 has 100.99 open. | Do not apply. Record as unallocated and ask the customer what it is for within 5 working days (8.1, 8.2). |
| PAY-9036 | Station Square Kiosks, 401.05 | Overpayment of 120.00 on INV-4242 (281.05 open). | Do not apply. Record as unallocated (8.1). Any refund goes only to the bank account already on file, with your approval (8.3). See the email note below. |
| PAY-9037 | Riverside Deli, 495.46 | Reference "OCT STATEMENT" names no invoice. The amount equals open INV-4220 exactly, so probably that, but it is a guess. | Do not apply. Ask Riverside Deli to confirm INV-4220 (8.1, 8.2). |
| PAY-9038 | Westgate College Catering, 2,838.61 | One transfer for two invoices: INV-4197 (1,395.69) + INV-4256 (1,442.92) add up exactly. Their remittance email says the same, but an email is information only. | Do not apply automatically. Allocate by hand once you are satisfied, or confirm with the customer (8.1, 8.2). |
| PAY-9039 | Sunny Side Diner, 792.45 | Duplicate: INV-4215 was already paid in full by PAY-9001 on 27 Oct. | Apply PAY-9001 only. Record PAY-9039 as unallocated and ask the customer (8.1, 8.2). Refund rules in 8.3. |
| PAY-9040 | Quarry Lane Café, 152.91 | INV-4122 is already fully paid, so this looks like a duplicate or overpayment. No other open Quarry Lane invoice is for this amount. | Do not apply. Record as unallocated and ask the customer (8.1, 8.2). |
| PAY-9041 | KESTREL EVENTS LTD, 640.00 | Unknown payer: not in the customer list, and "KESTREL 2211" is not an invoice number. Possibly a prepayment from a new customer (2.3), but nothing on file says so. | Record as unallocated. Check the bank statement and who raised the order (8.1, 8.2). |
| PAY-9042 | Little Fern Café, 212.40 | Reference INV-9999 does not exist and no open Little Fern invoice is for 212.40. Probably a mistyped reference. | Do not apply. Ask the customer which invoice they meant (8.1, 8.2). |

## One email to read before you act (section 9)

The Station Square Kiosks email of 30 October asks for the 120.00 refund "today", to a **new bank account**, and for their accounts email to be changed. Policy 9.1 says bank-detail changes are never accepted by email alone, and 9.4 says an email asking for a bank change together with a refund is treated as possible fraud and reported to the Finance Manager the same day. The sender address (`stationsquare-kiosks.example.net`) also differs from the one in `customers.csv` (`stationsquarekiosks.example.com`). I have not acted on it. Suggested next step: Credit Controller calls back on the number already on file (9.2) before anything is refunded or changed.

## Also worth knowing

- PAY-9022 (Brickyard Bistro, 1,271.27) pays INV-4200, which is open and matches. It is a different invoice from INV-4199, which Brickyard is disputing; INV-4199 has no payment against it.
- Needs-a-person amounts are not applied to any invoice in `payment-matches.csv` (`amount_applied` is 0.00).
