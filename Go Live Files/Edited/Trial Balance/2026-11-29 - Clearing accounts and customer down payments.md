# Clearing accounts and customer down payments

**September trial balance update, 29 November 2026.** The replacement report omits `1-1210 Deposit Clearing Account` and `1-1230 Payroll Clearing Account`. The discussion and amounts below relate to the previous workbook and are retained for reference. See the [current September mapping](<2026-11-29 - MYOB to Odoo account matching notes.md#september-2026-trial-balance>).

29 November 2026, Australia/Perth. UK Central Wholesale is mapping its MYOB trial balance to Odoo Online. Veer is responsible for the mapping. The recommendations below are based on the supplied workbooks and require the transaction and settings checks listed here before posting opening balances.

## Deposit Clearing Account (MYOB 1-1210)

This usually holds customer receipts until they are banked or settled. For example, two customers pay $600 and $400 against their invoices. Debit Deposit Clearing and credit Trade Debtors for each receipt. When the $1,000 deposit reaches the bank, debit Bank and credit Deposit Clearing. A temporary debit represents money awaiting deposit or settlement. A lingering balance can indicate a missing deposit, a bank receipt posted elsewhere or a duplicate receipt. [MYOB’s bank deposit workflow](https://www.myob.com/au/support/myob-business/banking/preparing-a-bank-deposit)

Row 4 of **Account Matching** is marked **Unsure**, with **21600 Customer Deposits** entered by Veer. The trial balance shows **$1,330.34 debit**. Check the MYOB account detail against deposit slips, settlement reports or bank statements before confirming this row.

- If the entries are batched receipts awaiting banking, use **11180 Undeposited Funds** (Current Assets, reconciliation enabled). This is the closest existing match for that workflow.
- If the entries are registered customer payments awaiting a match to the bank and Odoo uses its incoming payment method for those receipts, use **11113 Outstanding Receipts** (Current Assets, reconciliation enabled), if assigned to that method.
- If the entries are reversals or adjustments of actual customer advances, review how they relate to **MYOB 2-1520 Customer Deposits** before grouping them in **21600 Customer Deposits** (Current Liabilities). The bank journal’s **11112 Bank Suspense Account** serves imported bank lines awaiting allocation. [Odoo’s journal settings](https://www.odoo.com/documentation/saas-19.4/fr/applications/finance/accounting/get_started/journals.html)

## Payroll Clearing Account (MYOB 1-1230)

This can hold net wages between the pay run and the matched bank payout. For example, a $5,000 wage run with $1,000 PAYG withheld debits wages expense $5,000 and credits PAYG Withholding Payable $1,000 and Payroll Clearing $4,000. The $4,000 bank withdrawal debits clearing and credits Bank. A temporary credit is normal before the payout clears. An unexplained credit after the expected payday can indicate a failed payment, a missing bank match or a payment coded straight to wages expense. [MYOB’s linked payroll accounts](https://www.myob.com/au/support/myob-business/accounting/financial-control/accounts-list/managing-linked-accounts)

Row 5 is marked **Unsure**. Trace the **$9,353.49 credit** to pay runs, payment files and bank withdrawals around the cut-off.

- Use **11190 Electronic Clearing** (Current Assets, reconciliation enabled) for an electronic batch recorded and awaiting settlement or bank matching, if that fits the Odoo workflow. Use **11114 Outstanding Payments** (Current Assets, reconciliation enabled) if the relevant Odoo outgoing payment method already uses it.
- Use **21300 Wages & Salaries** (Current Liabilities, reconciliation enabled) for net wages still owed at cut-off. Split the opening items if the balance includes both wages owed and bank payments in transit.
- Reuse an existing account where it fits. If a separate payroll payment account is needed, **11195 Payroll Clearing** is a suggested code, subject to availability. Set it to **Current Assets** with **Allow Reconciliation** enabled and assign it to the payroll outgoing payment method if that method will post the batch. [Odoo’s journal settings](https://www.odoo.com/documentation/saas-19.4/fr/applications/finance/accounting/get_started/journals.html) · [Odoo’s reconciliation setting](https://www.odoo.com/documentation/saas-19.3/applications/finance/accounting/get_started/chart_of_accounts.html)

## Default Downpayment Account in Odoo Settings

Set the default to **21600 Customer Deposits** (Current Liabilities) for sales order advances. It is the dedicated customer deposit account in the supplied chart. The down payment invoice credits the amount excluding GST to this liability when the goods have yet to be supplied. The deduction on the final invoice offsets the deposit. Match the customer’s payment separately against the down payment invoice. [Odoo’s down payment workflow](https://www.odoo.com/documentation/19.0/applications/sales/sales/invoicing/down_payment.html) · [AASB 15, paragraph 106](https://standards.aasb.gov.au/aasb-15-dec-2022)

Confirm the live selection by searching for **Downpayment Account** in Settings. Check that a draft down payment invoice and its final deduction use the intended account. The chart export shows that 21600 exists.

## Source records

- Superseded `Trial Balance Template - Odoo Go-Live.xlsx`, **Sheet1** and **Account Matching**, rows 4 and 5. The amounts are the workbook’s displayed debit and credit figures. Tie each open item to evidence at the migration cut-off before posting so a later bank match can clear it without duplicating a receipt or payout.
- `Account (account.account).xlsx`, supplied by Veer on 29 November 2026, **Sheet1**. The export provides account codes, names, types and reconciliation flags. Confirm live journal assignments and settings in Odoo.
