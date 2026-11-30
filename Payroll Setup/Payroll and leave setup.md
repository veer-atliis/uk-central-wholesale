# UK Central Wholesale payroll and leave setup

**Last verified:** 30 November 2026, Australia/Perth. **Responsible:** Veer. **Client contact:** Nitin.

The goal is to reproduce the client’s MYOB payroll in Odoo Online and carry across leave balances from **1 October 2026**. MYOB is the baseline. Veer completed John’s annual leave manually and authorised Codex on 30 November to complete the remaining Odoo leave allocations using that setup. MYOB access remains read-only. Balance adjustments are pending reconciliation and confirmation of the October pay overlap and Susan’s personal leave. The [dated payroll parity investigation](<../Support Requests & Outcomes/2026-11-29 - MYOB and Odoo payroll parity.md>) preserves the earlier findings and the full pay-item mapping.

## Start here

1. **The annual, personal and long service leave allocations are complete for John, Benjamin and Susan.** See the verified records below.
2. Reconcile the October–November movements against MYOB using the 1 December accrual event for the 30 November close. Hold balance adjustments pending the October pay overlap and Susan’s personal leave checks.
3. Return to the payroll checks below before relying on rebuilt pay runs. Nitin may recreate pay runs from 1 October. The historical runs observed in MYOB and the separate Odoo leave accrual process both need to be accounted for.

## Current Odoo setup

- Live version observed during the investigation was **Odoo Online `saas~19.4+e`**. The local Odoo 19 and 20 source folders were used as references. Live rules and settings take precedence where those copies differ.
- Benjamin, John and Susan are hourly, weekly employees on the Australian Employee Pay structure (`AUREGULAR`). The later live check of the corrected **38 hours/week** calendar showed five **7.6-hour** days and a **38-hour** total. Confirm the actual daily roster where it matters for part-day leave.
- The three Australian paid leave types below are already set to **Hours**, **Custom Hours** and **Eligible for Accrual Rate**. They are treated as absences for scheduling. The eligibility field lets those paid absence hours contribute to worked-time accrual. The older `LEAVE120` is measured in days and is a different record with the same Paid Time Off label. Check the code and the hours label before saving an allocation.
- Veer created **AU Annual Leave - 4 weeks** and its milestone. The live check confirmed one active plan, accruing **hourly** at **`0.07692` hours per eligible hour**, at the end of the accrual period, based on worked time. The milestone starts at allocation creation, with unlimited carry-over on **1 July**, no expiry and no caps.
- John’s approved **`AU.PT`** opening allocation (record **10**) holds **11.689 hours** exactly, although Odoo displays **11.69**. His approved accrual allocation (record **11**) links to the annual plan. Both start **1 October** and have no end date. His old **3.65-day `LEAVE120`** allocation (record **7**) is **Refused**.
- At the live continuation check on **30 November**, the eight remaining combinations still had approved fixed **8 November** allocations without replacements. John’s personal and long service records are **8** and **9**. Benjamin’s annual, personal and long service records are **4**, **5** and **6**. Susan’s are **1**, **2** and **3**. The old annual balances use `LEAVE120`. The personal and long service records use `AU.PL` and `AU.LS`. Recheck each combination before creating replacements.
- Philip and Simona are active in MYOB, with no leave items assigned and no matching Odoo employee record found. Nitin has an Odoo employee profile without a contract start date and was absent from the active MYOB employee list. The verified leave migration covers Benjamin, John and Susan.

## Opening balances and reconciliation targets

MYOB’s **Available hours** at **30 September** matched its **Opening hours** for **1 October to 30 November**. Use the opening hours for the new regular allocations. The closing hours are the reported MYOB figures to reconcile after setup, subject to confirmation of the October pay overlap.

| Employee | Annual opening → closing (h) | Personal opening → closing (h) | Long service opening → closing (h) |
| --- | ---: | ---: | ---: |
| John | 11.689 → 40.919 | 507.280 → 521.900 | 286.800 → 293.130 |
| Benjamin | 9.122 → 38.891 | 1.467 → 16.356 | 109.775 → 116.222 |
| Susan | 58.764 → 85.656 | 82.330 → 87.780 | 85.075 → 90.899 |

| Employee | Annual earned (h) | Personal earned (h) | Long service earned (h) | Leave taken in MYOB, 1 Oct–30 Nov |
| --- | ---: | ---: | ---: | --- |
| John | 29.230 | 14.620 | 6.330 | None shown |
| Benjamin | 29.769 | 14.889 | 6.447 | None shown |
| Susan | 26.892 | 13.450 | 5.824 | 8.000 h personal leave, in the pay period 21–27 November |

To reproduce the source, open the [MYOB Leave balance report](https://reports.myob.com/#/au/6ad80f54-7883-4196-8ef7-c28bf9b30bdb/leaveBalanceSummary). Set **1 October to 30 November 2026** and **Display by → Leave**. Read the employee rows under Annual Leave Accrual, Personal-Sick leave accrual and Long Service Leave. The quarter ending 30 September provides the matching closing figures. The [MYOB Leave balance detail report](https://reports.myob.com/#/au/6ad80f54-7883-4196-8ef7-c28bf9b30bdb/leaveBalanceDetail) shows the individual payments. Bring the report tab to the foreground if Chrome only renders the heading and totals.

## Leave plans and allocations

| Odoo time type | MYOB rate on eligible gross hours | Odoo rate per eligible hour | Status |
| --- | ---: | ---: | --- |
| Australian Paid Time Off (`AU.PT`) | 7.6923% | `0.07692` | **AU Annual Leave \| 4 weeks - Paid Time Off**, plan **1**, milestone **1**. Veer created it for John. Benjamin and Susan use the same plan. |
| Australian Personal Leave (`AU.PL`) | 3.84615% | `0.03846` | **AU Personal Leave \| 2 weeks - Sick/Carer's Leave**, plan **2**, milestone **2**, used for all three employees. |
| Australian Long Service Leave (`AU.LS`) | 1.667% | `0.01667` | **AU Long Service Leave**, plan **3**, milestone **3**, saved and verified on 30 November. Reuse for all three. |

All three plans use hours, **Hourly**, **Based on Worked Time**, gain at the end of the period, **At allocation creation**, and unlimited carry-over on **1 July** with no accrual caps or expiry. Odoo stores the milestone rates to five decimal places.

### Verified replacements on 30 November 2026

The regular allocation preserves the MYOB opening hours. The separate accrual allocation holds the Odoo-calculated hours. All pairs are approved with a start date of **1 October 2026** and no end date. Odoo calculated accruals through its **30 November** accrual event and showed the next event on **1 December**. The hours below are saved allocation amounts observed during setup. Month-end adjustments are pending. For the eight pairs completed by Codex, the replacements were approved before the corresponding 8 November allocation was refused. No Odoo leave requests depended on those old allocations at the time of the change.

| Employee | Leave type | Opening allocation | Accrual allocation | Superseded allocation |
| --- | --- | ---: | ---: | --- |
| John | Annual `AU.PT` | **10** · 11.689 h | **11** · 24.552864 h | **7** · Refused |
| John | Personal `AU.PL` | **12** · 507.280 h | **13** · 12.276432 h | **8** · Refused |
| John | Long service `AU.LS` | **14** · 286.800 h | **15** · 5.321064 h | **9** · Refused |
| Benjamin | Annual `AU.PT` | **16** · 9.122 h | **17** · 24.552864 h | **4** · Refused |
| Benjamin | Personal `AU.PL` | **18** · 1.467 h | **19** · 12.276432 h | **5** · Refused |
| Benjamin | Long service `AU.LS` | **20** · 109.775 h | **21** · 5.321064 h | **6** · Refused |
| Susan | Annual `AU.PT` | **22** · 58.764 h | **23** · 24.552864 h | **1** · Refused |
| Susan | Personal `AU.PL` | **24** · 82.330 h | **25** · 12.276432 h | **2** · Refused |
| Susan | Long service `AU.LS` | **26** · 85.075 h | **27** · 5.321064 h | **3** · Refused |

The Australian localisation supplies leave types and payroll treatment. Odoo’s Time Off plans control leave earned. Recreated payslips rebuild payroll history. [Australian payroll](https://www.odoo.com/documentation/19.0/applications/hr/payroll/payroll_localizations/australia.html#time-off) · [Odoo accrual plans](https://www.odoo.com/documentation/19.0/applications/hr/time_off/accrual_plans.html) · [Odoo allocations](https://www.odoo.com/documentation/19.0/applications/hr/time_off/allocations.html)

## Reconciliation after setup

On 30 November the saved Odoo accruals represented **319.2 eligible hours** for each employee. MYOB’s per-pay credits reconcile to **380 eligible hours** for John, **387** for Benjamin and **349.6** for Susan. The next Odoo accrual event was due **1 December**. The projection below adds **7.6 eligible hours** at each configured rate and subtracts Susan’s **8.000 h** of personal leave for comparison. No approved October–November leave requests were visible in Odoo for the three employees. The projected values and differences are expressed in hours. The differences are preliminary because the MYOB pay-period and Odoo roster coverage differ.

| Employee | Leave type | Odoo saved | Odoo projected at close | MYOB reported close | MYOB less Odoo projected |
| --- | --- | ---: | ---: | ---: | ---: |
| John | Annual | 36.241864 | 36.826456 | 40.919 | 4.092544 |
| John | Personal | 519.556432 | 519.848728 | 521.900 | 2.051272 |
| John | Long service | 292.121064 | 292.247756 | 293.130 | 0.882244 |
| Benjamin | Annual | 33.674864 | 34.259456 | 38.891 | 4.631544 |
| Benjamin | Personal | 13.743432 | 14.035728 | 16.356 | 2.320272 |
| Benjamin | Long service | 115.096064 | 115.222756 | 116.222 | 0.999244 |
| Susan | Annual | 83.316864 | 83.901456 | 85.656 | 1.754544 |
| Susan | Personal | 94.606432 | 86.898728 | 87.780 | 0.881272 |
| Susan | Long service | 90.396064 | 90.522756 | 90.899 | 0.376244 |

- **October overlap.** The 8 October payment covered **26 September–2 October**, including three September roster days (22.8 h on the 7.6-hour roster). The **14 and 15 October** payments both covered **5–9 October**. MYOB marks both runs STP Accepted and shows credits in all three leave types for all three employees on both dates. Confirm with Nitin whether both credits belong in the migration target. MYOB’s last payment in the comparison was **27 November**, while the Odoo projection includes **30 November**. [MYOB leave balance detail](https://reports.myob.com/#/au/6ad80f54-7883-4196-8ef7-c28bf9b30bdb/leaveBalanceDetail)
- **Benjamin’s back pay.** The 27 November pay includes **7 h** of back pay, bringing the leave-accruing hours for that pay to **45 h**. Confirm the dates those hours were earned and whether they had already accrued leave before using the MYOB closing figures as the target.
- **Susan’s October hours and November leave.** The 23 October MYOB payslip contains **7.6 h** of Base Hourly for **17–23 October**. It credits **0.585 h annual**, **0.292 h personal** and **0.127 h long service**. This explains **30.4 fewer eligible hours** for that pay than a standard week. The reason for the shorter week is unconfirmed. The 27 November payslip and leave detail report (reference **413**) confirm **8 h** of Personal Leave Pay for **21–27 November**. They show the pay period only. The MYOB Timesheets report returned no entry when filtered to 21 and 27 November. The MYOB Team register requires permission to submit time records and was outside the read-only scope. The actual leave date and rostered hours still need confirmation before entering the leave once in Odoo. [MYOB 27 November pay run](https://app.myob.com/#/au/6ad80f54-7883-4196-8ef7-c28bf9b30bdb/payrun/55d5ec7e-b965-4cc5-b3d1-53793218bf83)
- **Pending balance adjustments.** Re-read the saved 1 December accrual results, confirm the intended October credits and Susan’s leave date and roster, then compare Odoo and MYOB on the same dates and eligibility. Use a one-time adjustment only for any verified residual, dated as agreed. A 1 December adjustment carries an agreed 30 November reconciliation into the December opening balance.
- **Unpaid leave.** Live `LEAVE90` requires no allocation and has accrual eligibility off. Its pay multiplier was **1×** and the Australian Employee Pay structure’s unpaid work types were empty. This is a payroll configuration risk. Verify a zero-dollar unpaid leave result before any affected pay run is used. No payslip was generated to test it. [Odoo worked-days pay logic](<../../Odoo_v20_source_code/hr_payroll/models/hr_payslip_worked_days.py#L49>)
- **Long service leave.** MYOB excludes the two overtime categories from long service leave accrual. The live `AU.LS` record currently accepts Custom Hours. Confirm the applicable rules and whether Nitin intends to support agreed part-day requests. Hours are the balance unit. Leave availability and approval follow the applicable employment terms. [WA Government long service leave guidance](https://www.wa.gov.au/organisation/private-sector-labour-relations/taking-long-service-leave)

## Future client Knowledge article

Veer requested on 30 November that the leave setup and reconciliation findings be retained for a later client article. Use the verified opening balances at 1 October, the three hourly leave types and the distinction between migrated balances and ongoing accrual. Explain where to view leave balances in Odoo and how the MYOB pay periods affected the comparison. Use the outcomes of the October overlap, Benjamin’s back pay, Susan’s personal leave and the 1 December accrual checks once confirmed. The working comparison and pending items are recorded above.

## Payroll items to revisit

### Payroll Dashboard → Set Schedule

On 30 November, the live popup showed **First Payrun Month** and **Closing Date**. Both company settings were blank. Odoo describes the first field as the month payroll starts in Odoo and the second as a monthly payroll warning and reminder date. The closing date choices are days of the pay month or following month. The dashboard warning has payslip blocking disabled. Veer decided to leave both fields blank for now. Use **October 2026** as First Payrun Month if the agreed Odoo payroll scope includes rebuilding October. For a forward-only cutover, use the month of the first live Odoo pay run. Closing Date is relevant if monthly payroll reminders are needed. [Odoo Australian payroll](https://www.odoo.com/documentation/19.0/applications/hr/payroll/payroll_localizations/australia.html)

### Regular Pay Day

MYOB shows seven consecutive weekly pay runs paid on Friday, on **16, 23 and 30 October** and **6, 13, 20 and 27 November**. The 8, 14 and 15 October payment dates are exceptions to the recent pattern. The confirmation is based on recorded payment dates. MYOB General payroll information has a separate week-start setting for timesheets. [MYOB pay runs](https://app.myob.com/#/au/6ad80f54-7883-4196-8ef7-c28bf9b30bdb/payRun)

At Veer’s request on 30 November, Codex set **Regular Pay Day → Friday** for **John** and **Benjamin** in Odoo. The saved employee records and weekly payroll records were read back. John, Benjamin and Susan all show **Weekly** with **Friday** as their regular payday. Odoo’s company **First Payrun Month** and **Closing Date** were rechecked as blank after the save.

### Pay run comparison

The recorded MYOB pay for **21–27 November**, paid **27 November**, is the comparison example. Veer reported a draft Odoo pay for John showed the expected paid hours and rate and was subsequently deleted. The investigation found no saved Odoo payslips for a line-for-line comparison. Recheck before treating that as current.

| Employee | MYOB gross | PAYG | Employer super | Net |
| --- | ---: | ---: | ---: | ---: |
| Benjamin | $1,639.67 | $343.00 | $196.76 | $1,296.67 |
| John | $1,017.44 | $143.00 | $122.09 | $874.44 |
| Susan | $1,923.08 | $434.00 | $230.77 | $1,489.08 |

- At the recorded MYOB hours, Odoo’s saved hourly rates reproduced the MYOB wage lines. John and Susan also matched the ordinary-pay calculation using the live 1 July 2026 PAYG tables and 12% super rate. Susan’s pay was 30 hours of attendance plus eight hours of personal leave. Match the actual paid leave classification in Odoo.
- Benjamin’s pay includes **seven hours of Back Pay for $255.06**. MYOB’s $343 withholding matches including the amount with ordinary wages. Odoo’s only `BACKPAY.INPUT` inspected was **Leave Loading Lump Sum**, which invokes separate withholding. At matched hours, the reference Odoo code projected $365 PAYG if that route is used. Confirm which dates the hours were earned, whether they already accrued leave, any MYOB tax override and the correct treatment before choosing the Odoo input.
- MYOB has overtime at **1.5× and 2×**. Odoo’s inspected overtime types were **1×**. Confirm when the rates apply, leave loading eligibility, which additional allowances, deductions, bonuses, commissions or super contributions the client actually uses, and which historical periods Odoo should cover. Use the detailed original parity note for the rules and sources.

## Progress record

| Date | Verified result or decision | Follow-up |
| --- | --- | --- |
| 29 November 2026 | Read-only payroll investigation established MYOB as the baseline and identified the 40-hour calendar, incomplete leave setup and pay-item differences. | Historical evidence is in the dated parity investigation. |
| 30 November 2026 | Live Odoo calendar showed 38 hours. MYOB opening balances and October–November movements were verified. Veer created the annual plan, enabled accrual eligibility on the three paid types, and approved John’s annual allocations. The old John annual record was Refused. | Finish the eight remaining pairs before adjusting discrepancies. |
| 30 November 2026 | MYOB October overlap and John’s accrual gap were traced. Veer decided to finish the employee setup first and reconcile afterwards. | Confirm October credits, verify Susan’s leave date, then reconcile against the same cut-off. |
| 30 November 2026 | The continuation check confirmed that John’s `AU.PL` record **8** was approved from 8 November and held **516.05 h**. No replacement or personal leave request for John was visible. | Veer authorised Codex to complete the Odoo leave setup using John’s manual annual leave setup as the model. |
| 30 November 2026 | Codex saved and verified both shared accrual plans and John’s personal and long service replacement pairs. The superseded records **8** and **9** are Refused. | Finish Benjamin and Susan. |
| 30 November 2026 | Codex saved and verified Benjamin’s three replacement pairs. The superseded records **4–6** are Refused. | Susan’s allocations followed. |
| 30 November 2026 | Codex saved and verified Susan’s three replacement pairs. The superseded records **1–3** are Refused. All nine employee and leave type combinations are now set up. | Reconcile the October–November movements. |
| 30 November 2026 | Final Odoo check confirmed **18 approved allocations** and **nine superseded allocations in Refused status**. MYOB pay history and leave detail confirmed the October overlap for all three employees and Susan’s **8 h** of personal leave. The preliminary comparison includes all nine balances. | Confirm the October credits and Susan’s leave date and roster, and recheck Odoo’s 1 December accrual before settling balances. |
| 30 November 2026 | Live balance recheck confirmed the saved hours and rates. Plans **1** and **2** now display the updated names in the plan table. The same plan IDs remain linked to the allocations. | Balance adjustments remain pending. |
| 30 November 2026 | MYOB payment history confirmed the recent Friday pattern. Codex set and verified Friday as John’s and Benjamin’s **Regular Pay Day** in Odoo. Both company dashboard schedule fields were verified blank. | Confirm the first payroll month when the cutover scope is agreed. |

Use the MYOB and Odoo Chrome tabs for read-only verification. If Odoo asks to verify identity, Veer completes the prompt directly in Odoo. Veer authorised subagents in the follow-up chat for independent read-only checks, with reasoning effort suited to each task. Keep credentials and sensitive source captures out of this folder.
