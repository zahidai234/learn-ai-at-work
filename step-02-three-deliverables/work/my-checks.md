Rosa's decisions:

· Apply PAY-9035's 50.49 to INV-4247 as a part payment (50.50 stays open).
· Apply 281.05 of PAY-9036 to INV-4242, with the 120.00 extra held as unallocated (policy 8.1).
· Apply PAY-9038 to INV-4197 (1,395.69) and INV-4256 (1,442.92).
· Hold the other five as unallocated: PAY-9037, PAY-9039, PAY-9040, PAY-9041, and PAY-9042 (policy 8.2).

My Checks for Step 02 (Settling Figures):

· Total Check: I manually summed the amount_open column in figures.csv and it matched Claude's total of 36,878.25.
· Age Check: I picked 3 invoices (not yet due, 1-30 days, and oldest) and calculated the days overdue myself. Claude's days_overdue and age_band were correct.
· Payment Applied Check: I searched for INV-4215 (which was paid last week) in figures.csv. It is not there, meaning Claude correctly removed paid invoices from the open list.

My Checks for Step 02 (Deliverables):

1. Grand Total: Checked that the grand total in figures.csv, Claude's output, and the Excel sheet are all 36,878.25.
2. Three Ages: Picked 3 invoices and calculated their days overdue manually. They matched the days_overdue column in the sheet.
3. Payments Applied: Searched for INV-4215 (which was paid last week). It is not open in the sheet, meaning the payment was applied correctly.
4. Disputed Invoice: Checked the Summary sheet and confirmed the disputed invoice (1,084.06) is on its own line and not included in the age bands.
5. Formula: Clicked a band total in the Summary sheet. The formula bar shows a =SUMIFS(...) formula, not a typed number.
6. All three agree: Checked the total owed and overdue amounts in the Excel sheet, Word memo, and PowerPoint slides. All three match.
7. Policy: Opened the policy file and verified that the memo cites the correct sections (4 and 5) for the holds and reminders.