# Week 44 payment reconciliation

**For:** Rosa, Finance Manager  
**Scope:** `payments-week-44.csv` reconciled against the pre-payment invoice ledger and `customers.csv`.

| Measure | Result |
|---|---:|
| Payments | 42 |
| Total received | $31,367.91 |
| Matched exactly | 34 |
| Needs a person | 8 |
| Amount matched | $25,784.54 |

## Payments needing review

Per **Credit and Collections Policy §8.1**, unmatched or overpaid funds remain in the unallocated payments account and are never applied by guesswork. Under **§8.2**, the Credit Controller should contact the customer within 5 working days to identify unmatched payments. (Customer emails are information only.)

| Payment | Amount | What it may be | What Rosa should do |
|---|---:|---|---|
| PAY-9040 · Quarry Lane Café | $152.91 | Reference INV-4122 and amount agree, but invoice status is Paid with $0 open. | Keep unallocated; have the Credit Controller verify whether this is a duplicate or intended for another invoice. |
| PAY-9035 · Bluebell Tea House | $50.49 | Reference INV-4247; invoice has $100.99 open, so the payment is short by $50.50. | Keep unallocated; ask the customer what balance/invoice the transfer covers. |
| PAY-9041 · KESTREL EVENTS LTD | $640.00 | Reference “KESTREL 2211”; payer is not listed in customers.csv and reference is not an invoice number. | Keep unallocated; identify the payer and intended invoice through the Credit Controller. |
| PAY-9036 · Station Square Kiosks | $401.05 | Reference INV-4242; open balance is $281.05, so payment exceeds it by $120.00. | Keep unallocated; confirm intended allocation and handle any overpayment under §8.3 (Finance Manager approval required for refund). |
| PAY-9037 · Riverside Deli | $495.46 | Reference “OCT STATEMENT”; amount equals open invoice INV-4220, but the reference does not identify it. | Keep unallocated; ask customer to confirm the invoice. Do not apply based on amount alone. |
| PAY-9038 · Westgate College Catering | $2,838.61 | Reference names INV-4256 and INV-4197; the amount equals their combined open balances ($1,442.92 + $1,395.69). | Keep unallocated; ask the customer to confirm the split between both invoices before applying. |
| PAY-9042 · Little Fern Café | $212.40 | Reference INV-9999 is absent from the invoice ledger. | Keep unallocated; have the Credit Controller ask which invoice this payment covers. |
| PAY-9039 · Sunny Side Diner | $792.45 | Exact duplicate of PAY-9001 for INV-4215; that invoice has already been matched once in this batch. | Keep this second receipt unallocated; verify whether it is a duplicate/overpayment or intended for another invoice. |

The CSV records `amount_applied` only for the 34 exact matches. The eight exceptions above have no amount applied.
