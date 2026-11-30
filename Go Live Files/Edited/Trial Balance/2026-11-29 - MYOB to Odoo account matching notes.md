# MYOB to Odoo account matching notes

## September 2026 trial balance

29 November 2026, Australia/Perth. Veer supplied a replacement MYOB trial balance for the 30 September close and intended 1 October financial cutover into Odoo Online. Veer is responsible for the mapping. The previous report period remains unverified. The September extract has 57 account lines and balances at **$2,308,525.52 debit and $2,308,525.52 credit**. The `report` tab matches the source lines in the same order. [Raw MYOB report](<../../Client Supplied/RAW - UK C - Trial Balance - September 2026.xlsx>) · [Edited workbook](<EDITTED - UK C - Trial Balance - September 2026.xlsx>)

On `Account Matching`, rows 2–7 preserve Veer's entries. Rows 8–58 extend **Confidence Level (D)**, **Odoo Account Code (E)**, **Odoo Account Name (F)**, **Account (G)** and **Type (H)**. G combines the code and name once both are entered. There are **35 Certain**, **10 Unsure** and **12 Create New** rows. `Certain` denotes a clear mapping based on the available evidence. The Odoo names, codes and types carried forward come from the previous mapping, which used Veer's Odoo chart export. A fresh Odoo chart export was unavailable for this review. `Create New` codes are proposals pending availability and account setup. All 57 accounts match active detail entries in the [MYOB chart of accounts](<../../Client Supplied/UK Central Wholesale - MYOB Chart of Accounts 2026.xlsx>).

### September mapping decisions

| Row and MYOB code | Review |
| --- | --- |
| 8–9, `1-2110` and `1-2120` | `13450` and `13460` remain candidates. Confirm the asset classes against the fixed asset register. |
| 19, `2-1530` | A/P Accrual – Inventory is **$42,157.75 debit**. Confirm whether the items belong in `21210 Goods Received not Billed` from receipts, bills and period-end reversals. |
| 20–22, `2-1550`, `2-3000`, `2-6000` | Retained the proposals for dedicated PDW loan, director loan and long service leave provision accounts. Codes and types remain open. PDW now shows **$171,968.54 credit**. MYOB classifies PDW as Other Liability and the other two accounts as Long Term Liability. Confirm the loan terms and provision schedule before selecting the Odoo types. |
| 23, `3-3000` | Confirm whether `31100 Capital Investment` represents ordinary share capital. |
| 24, `3-4000` | Dividend Provision now shows **$511,070.52 debit** (previous workbook $529,228.78 credit). Left the destination open pending the MYOB ledger, year-end journals and dividend resolution. The earlier `34000` proposal requires review. |
| 29, 33–34, `5-5001`, `5-5005`, `5-8500` | Review the freight adjustment **$23,722.85 credit**, duty **$19,266.06 credit** and shrinkage **$1,600.64 credit** against source transactions. `56140` is a proposed code. `62550` would report shrinkage in Expenses while MYOB reports it in Cost of Sales. |
| 57, `8-4000` | Employee Contribution FBT is new in the September report, with **$5,228.11 credit**. MYOB classifies it as Other Income. That is the proposed type. Check the Odoo chart and the source journal before selecting a code and name. |
| 58, `9-3000` | The **$30,804.75 debit** is labelled Income Tax Expense. Check whether `92000 Income Tax Paid` records tax expense or payments and instalments. |

The September extract omits Deposit Clearing (`1-1210`), Payroll Clearing (`1-1230`), Computer Expenses (`6-2500`) and Staff Training Expenses (`6-4500`). The [clearing-account note](<2026-11-29 - Clearing accounts and customer down payments.md>) retains the previous-period investigation.

### Checks before preparing the opening journal

- Reconcile the September Trade Debtors **$368,250.86 debit** and Trade Creditors **$2,298.53 credit** controls against the open items already imported. Confirm what is already represented in Odoo before preparing the opening journal.
- Reconcile the **$234,170.90 debit** for `1-1320 Inventory` and the **$53,417.05 credit** for `1-1325 Inventory Adjustment` to the opening-stock accounting. Veer's existing mappings to `11330` and `52000` are preserved. MYOB classifies `1-1325` as Other Current Asset, while Odoo `52000` is Cost of Revenue. Review that difference and whether Odoo already contains related opening entries. [Inventory valuation investigation](<../../../Support Requests & Outcomes/2026-11-02 - Inventory valuation journal investigation.md>)
- Check the GST, PAYG and superannuation balances against the September records. `2-1490` is **$519.01 debit** in a payroll liability account. The map to `21400 Superannuation` identifies the account, while the balance still needs reconciliation.

## Previous workbook and historical mapping analysis

The figures, row numbers and recommendations below relate to the superseded `Trial Balance Template - Odoo Go-Live.xlsx`. Refer to the September section for the current balances and mapping decisions.

29 November 2026, Australia/Perth. Veer requested the remaining mappings on **Account Matching**, rows 10–61. The workbook marks rows **Certain**, **Unsure** or **Create New**. Row 35 has a proposed code and is marked **Unsure** because the source transactions may change the treatment. Codes for proposed accounts are provisional until confirmed available in Odoo. The underlying MYOB figures total **$2,428,977.97** on each side of the trial balance.

## Rows needing a decision

| Rows | Review before confirming the mapping |
| --- | --- |
| 10–11 | **13450 Other Property, Plant, and Equipment** and **13460 Other Property, Plant, and Equipment Accum Dep** are the general-purpose pair. Check the fixed asset register. Use the more specific existing accounts if the register identifies a separate class, and keep cost and accumulated depreciation together by class. |
| 21 | **21210 Goods Received not Billed** fits goods already received with bills still outstanding. The **$52,232.42 debit** is unusual for that liability. Tie it to MYOB receipts, bills and period-end reversals, and check for overlap with opening inventory or imported bills before confirming the account. |
| 22 | **Loan from PDW** shows a **$333,351.06 debit**. Marked **Create New** at Veer’s direction. Keep the name and balance traceable to MYOB. The Odoo code and type are open for account setup. The debit warrants checking which party is owed the balance before choosing the type. |
| 23 | **Loan from Director** shows a **$130,500 credit**. Marked **Create New** at Veer’s direction. Use a dedicated director loan liability. Leave the code and type open until account setup and use the existing MYOB classification as the starting point. |
| 24 | **Provision for Long Service Leave** shows an **$11,811.91 credit**. Marked **Create New**. Bring across the MYOB closing balance and check the MYOB account type for a like-for-like opening position. Follow any current and non-current split supported by the accountant’s provision schedule before relying on the balance-sheet presentation. The workbook leaves the code and type open. |
| 25 | **31100 Capital Investment** is the closest existing equity account. Reuse or rename it only if it already represents ordinary share capital or is free for that purpose. Otherwise, propose **31300 Ordinary Shares Issued** (Equity) and preserve the separate share capital balance. |
| 26 | **Dividend Provision** shows a **$529,228.78 credit** under a MYOB equity code. **34000 Dividend Provision** (Equity) is proposed for a like-for-like opening position. Check the resolution and original journal before relying on that presentation. If the dividend was declared and payable at cut-off, use **21720 Dividends Payable** (Current Liabilities) where payable within 12 months. If it was declared after cut-off, check the source journal before recognising a payable. |
| 31, 35 | **Freight adjustment** shows a **$23,722.85 credit**. **56000 Freight** is the candidate if it offsets Freight In. **DUTY** shows an **$18,632.81 credit**. **56140 Import Duty** (Cost of Revenue, proposed) fits reversals or credits against that cost. Inspect the corresponding debits and supplier or customs records for both rows to distinguish credits, accrual reversals and transfers into inventory. **21360 Import Duty Payable** applies only to a confirmed duty payable. |
| 36 | **62550 Shrinkage/Spoilage** is the closest description, with type **Expenses**. MYOB places the source in cost of sales. Confirm where it should appear in the P&L. Use a dedicated **Cost of Revenue** account if it should continue to affect gross margin. Trace the **$2,043.84 credit** to the underlying stock adjustments or reversals. |
| 52 | **62450 Other Employer Expenses** provisionally groups Staff Training Expenses with staff costs. Check the **$3,609.76 credit** for a refund, subsidy or reclassification before confirming. |
| 61 | **92000 Income Tax Paid** is typed **Expenses** and is the closest existing account for the **$29,749 debit** to Income Tax Expense. Check its existing use. Reuse or rename it to **Income Tax Expense** if it records the company’s tax expense. If payments or instalments are recorded there separately, use a dedicated **Income Tax Expense** account after reconciling the tax ledgers. |

For the opening trial balance, carrying across the MYOB closing amount preserves the debit and credit totals. The account type still determines where the balance appears on the Odoo balance sheet. Use the MYOB account type for a like-for-like migration and document any reclassification from the supporting records. [MYOB’s account classifications](https://www.myob.com/au/support/myob-business/accounting/general-journals/adding-and-finding-journal-entries) · [AASB 101, current liabilities](https://standards.aasb.gov.au/aasb-101-dec-2022-0) · [AASB 110, dividends](https://standards.aasb.gov.au/aasb-110-mar-2020)

## Other mapping choices

- **Rows 14–18 and 61:** GST Collected and GST Paid map to their respective GST control accounts. Company Tax Instal. Payable maps to **21365 PAYG Income Tax Liability** on the assumption the credit is an outstanding company instalment. **21420 PAYG Withholding Payable** is the separate employee withholding control. Tie those balances to BAS and ATO records at cut-off. **21400 Superannuation** is the payroll liability match for row 18, where the **$184.62 debit** needs checking against the payroll reports and clearing house payments. [ATO guidance on PAYG instalments and withholding](https://www.ato.gov.au/print/section/4b6d5184-5815-43dc-9cb6-7b3f3500889f)
- **Rows 19–20:** Map Trade Creditors to **21200 Trade Creditors** and match the opening control to the supplier-level open items already imported. Map actual customer advances to **21600 Customer Deposits** and retain the customer or order details behind the **$717.64 credit**. Row 4 is a separate review item covered in the clearing-account note. [Clearing accounts and customer down payments](<2026-11-29 - Clearing accounts and customer down payments.md>)
- **Rows 28–37 and 49:** Use aggregate **41100 SALES** and **51100 COGS** for the historical sales and cost-of-sales totals unless source detail supports a split. Use **56000 Freight** for Freight In and **61700 Freight Paid** for Freight Out. Use **55000 Materials & Supplies** for direct packaging. The proposed import-cost accounts preserve the existing breakdown in the MYOB trial balance. Separately check which costs are already included in opening stock and how Odoo should allocate future directly attributable import costs. [AASB 102, costs of purchase](https://standards.aasb.gov.au/aasb-102-dec-2021)
- **Rows 39, 42, 43, 54 and 58–60:** The existing chart groups accounting and legal in **62200 Legal & Professional Services**, fixed and mobile phone costs in **62800 Telephone**, and the three vehicle costs in **61200 Car & Truck Expenses**. These mappings combine the historical balances by category. Keep separate codes if the business needs those splits on the Odoo P&L.

## Proposed accounts

| Rows | Proposed codes and names | Odoo type |
| --- | --- | --- |
| 26 | **34000 Dividend Provision**, for a like-for-like opening position pending the row 26 check | Equity |
| 32–35 | **56110 Import Quarantine Fees**, **56120 Container Handling Fees**, **56130 Customs Fees**, **56140 Import Duty** (subject to the row 35 check) | Cost of Revenue |
| 38, 40–41 | **61510 Loss on Asset Disposal**, **61940 Bank Fees**, **62710 ASIC and AICIS Fees** | Expenses |
| 45, 47–48, 50 | **62310 Computer Expenses**, **62320 Subscriptions and Memberships**, **62130 Waste Removal**, **62140 Rent** | Expenses |

Leave **Allow Reconciliation** off for these profit and loss accounts, consistent with the existing Odoo chart. Check that Computer Expenses consists of operating costs before using the expense mapping. For new balance sheet accounts, confirm the type and reconciliation needs from their actual use.

## Source records

- `Trial Balance Template - Odoo Go-Live.xlsx`, **Account Matching**, rows 10–61, and the corresponding **Sheet1** debit and credit amounts, reviewed before removal from the active folder.
- `Account (account.account).xlsx`, supplied by Veer on 29 November 2026. Existing account codes, names and types follow **Sheet1** of the export.
