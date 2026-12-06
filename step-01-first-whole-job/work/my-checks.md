Step 01: My Checks

Warm-up 5b (Problem Payments):

· PAY-9035: Underpayment (50.49 paid, invoice is 100.99).
· PAY-9036: Overpayment (401.05 paid, invoice is 281.05).
· PAY-9039: Duplicate payment (same as PAY-9001).
· PAY-9040: Invoice already settled (marked as Paid).
· PAY-9042: Invoice not found (INV-9999 does not exist).

Verification:

· I checked these 5 payments in Excel and confirmed that Claude's analysis is correct.

Main Job Checks:

· Rows: Verified that payment-matches.csv has exactly 42 rows, and each payment_id appears once.
· Total: Summed the amount column in payments-week-44.csv myself. It matches AI's total of 31,367.91.
· 5 Matched Payments: Checked 5 matched rows against invoices.csv and customers.csv. The customers and amounts matched correctly.
· "Needs a person": Reviewed the 8 flagged payments (like PAY-9035 and PAY-9041). Checked them against the original files. The issues (like wrong amount or missing invoice) are real. AI correctly followed the policy by not guessing and marking them for a person.
· No guessing: Verified that no unmatched payment was applied to an invoice without proper reference, payer, or amount.
· Nothing changed: Checked GitHub Desktop Changes tab. Only files in the Step 01 folder are modified.