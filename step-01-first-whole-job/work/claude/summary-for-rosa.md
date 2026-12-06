# Week 44 payments: matching summary for Rosa

Prepared by Claude as a draft for review. Nothing has been applied to the ledger, no customer has been contacted, and no source file was changed.

## Result

| | Payments | Total |
| --- | --- | --- |
| All payments received (26 to 30 Oct 2026) | 42 | 31,367.91 |
| Matched (payer, invoice number and amount all agree) | 34 | 25,784.54 |
| **Need a person** | **8** | **5,583.37** |

A payment counts as matched only when the payer is the invoice's customer, the reference is the invoice number, and the amount equals what is still open. Each matched payment hits a different invoice. Details for every payment are in `payment-matches.csv`.

## Payments that need a person

Under policy 8.1, none of these has been applied. Under 8.2, the Credit Controller contacts the customer within 5 working days where the purpose is unclear. Any refund needs Finance Manager approval (8.3, section 11).

| Payment | Payer | Amount | What I think it is | What Rosa should do |
| --- | --- | --- | --- | --- |
| PAY-9035 | Bluebell Tea House | 50.49 | Part payment of INV-4247 (open 100.99, short by 50.50). | Keep it in unallocated payments (8.1). Ask the Credit Controller to check with the customer whether the balance is coming (8.2). |
| PAY-9036 | Station Square Kiosks | 401.05 | Overpayment of INV-4242 (open 281.05, over by 120.00). | Record the 120.00 excess as unallocated (8.1). Ask the customer what it is for (8.2). Refund only to the bank account already on file, with your approval (8.3). |
| PAY-9037 | Riverside Deli | 495.46 | Reference "OCT STATEMENT". The amount equals open INV-4220 exactly, so it likely pays that invoice. | Confirm with the customer before applying, as this would otherwise be a guess (8.1, 8.2). |
| PAY-9038 | Westgate College Catering | 2,838.61 | One payment for two invoices. It equals INV-4256 (1,442.92) plus INV-4197 (1,395.69) exactly. | Likely pays both, but needs a person to split and apply it. Confirm with the customer first (8.1, 8.2). |
| PAY-9039 | Sunny Side Diner | 792.45 | Duplicate of PAY-9001, which matched INV-4215 in full. | Treat as an overpayment: hold it unallocated (8.1), confirm with the customer (8.2), and refund only to the bank details on file with your approval (8.3). |
| PAY-9040 | Quarry Lane Café | 152.91 | INV-4122 (152.91) is already fully paid in the ledger, so this is probably a duplicate payment. | Check whether a Week 43 or earlier payment was missed. Otherwise handle as an overpayment (8.1 to 8.3). |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Payer is not in the customer list and the reference "KESTREL 2211" is not one of our invoice numbers. Possibly a new customer, or a payment sent to us by mistake. | Record as unallocated (8.1). The Credit Controller contacts them on a verified route to find out what it is for (8.2). Do not accept any bank-detail change request that comes with it (9.1, 9.4). |
| PAY-9042 | Little Fern Café | 212.40 | Reference INV-9999 does not exist. No open Little Fern invoice equals 212.40 (open: INV-4228, INV-4271). | Record as unallocated (8.1). Ask the customer which invoice they meant (8.2). |

## Notes

- Where an amount equals an invoice exactly (PAY-9037, PAY-9038), that is only my best guess. The policy says to confirm rather than apply.
- The emails folder was not available to me, so none of these have been checked against customer emails.
- Sections 8.1 to 8.3 are taken from the policy file you shared (version 4.0).
