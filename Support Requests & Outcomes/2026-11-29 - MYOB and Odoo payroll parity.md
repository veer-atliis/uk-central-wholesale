# MYOB and Odoo payroll parity

Veer requested a read-only investigation on 29 November 2026 (Australia/Perth). MYOB is the payroll baseline. The review covered the three staff in the recorded MYOB pay run for 21–27 November 2026, paid on 27 November, and their matching Odoo employee records. Veer is responsible for any follow-up. All system access was read-only.

For the current configuration, MYOB cut-over figures and remaining work, see [Payroll and leave setup](<../Payroll Setup/Payroll and leave setup.md>). This investigation retains the dated evidence from the original review.

## Outcome

The current setup has differences in scheduled hours, paid leave and accruals, and a gap in how back pay is mapped. The UK Central Wholesale company had no saved Odoo payslips or pay runs visible through the signed-in account. The numerical checks use the existing MYOB pay detail, saved Odoo rates and rules, and arithmetic outside both systems.

Odoo Online reported `saas~19.4+e` during the review. The company is Australian and uses AUD. All three records use weekly hourly pay and the Australian Employee Pay structure (`AUREGULAR`). The local Odoo source folders provide reference implementations. The saved live rule definitions and parameter dates take precedence where they differ from the local copies.

## Client confirmations for follow-up

Veer is discussing the findings with Nitin. Record each confirmation as Veer provides it, including the source and date where supplied. Odoo changes will be handled later. The roster is still pending confirmation and implementation.

| Topic | What to confirm with Nitin | Status |
| --- | --- | --- |
| Working schedule and cut-off | Paid hours by weekday for each employee, normal weekly payday and the first pay period Odoo should cover. | Pending |
| Paid leave and opening balances | Date of the eight hours of personal leave in the 21–27 November MYOB pay. Confirm the leave cut-off and the MYOB balances in hours for annual, personal and long service leave for each employee at that cut-off. | Pending |
| Back pay | Dates or original pay period for the seven hours paid on 27 November, reason for the adjustment, and whether those hours had already accrued leave. Confirm any manual PAYG adjustment if known. | Pending |
| Overtime and leave loading | Which employees use the 1.5× and 2× overtime rates and when each rate applies. Confirm who receives annual leave loading and the rate or applicable employment terms. | Pending |
| Other recurring pay items | Identify any bonuses, commissions, allowances, deductions or extra super actually used for these employees. A representative MYOB pay detail will show which items need mapping. | Pending |

## 30 November 2026 follow-up on John’s leave

Veer reported that the hours worked, paid hours and hourly rate looked right in a draft Odoo pay run for John that was subsequently deleted. The follow-up was read-only and focused on leave earned and leave balances.

MYOB’s employee Leave tab and all three pay-item settings were rechecked. The 27 November recorded pay shows the accruals below for 38 eligible hours. All three rules are based on gross hours, exclude both unpaid leave items and carry the balance forward. The long service leave rule also excludes the 1.5× and 2× overtime items.

| Leave type | MYOB rate | Accrued in recorded 38-hour pay | MYOB balance viewed 30 November | Odoo opening allocation viewed 29 November |
| --- | ---: | ---: | ---: | ---: |
| Annual | 7.6923% | 2.923 h | 40.92 h | 29.23 h |
| Personal | 3.84615% | 1.462 h | 521.90 h | 516.05 h |
| Long service | 1.667% | 0.633 h | 293.13 h | 290.60 h |

The previous Odoo inspection found three approved allocations dated 8 November for John and no accrual plan attached to any of them. The opening hours above are the stored days converted at the eight-hour day in use when inspected. Each difference is about four standard weeks of accrual. The dates and bases differ, so these are historical comparisons and the migration cut-off remains open.

After identity verification, the live Odoo check on 30 November confirmed the 38-hour calendar and the three opening allocations. None had a plan attached. John had no saved payslips or recorded time off from 1 October through 30 November. Odoo processes leave accrual through approved allocations linked to accrual plans. Recreated payslips alone will leave these balances unchanged.

## MYOB leave cut-over balances

Checked on 30 November 2026. MYOB Business **Leave balance** report, grouped by leave type. The **Available hours** for the quarter ending 30 September match the **Opening hours** in the report from 1 October through 30 November. Figures below preserve report precision and are the source for an opening balance effective 1 October if the client adopts that cut-off.

| Employee | Annual leave hours | Personal leave hours | Long service leave hours |
| --- | ---: | ---: | ---: |
| John | 11.689 | 507.280 | 286.800 |
| Benjamin | 9.122 | 1.467 | 109.775 |
| Susan | 58.764 | 82.330 | 85.075 |

| Employee | Annual earned | Personal earned | Long service earned | Leave taken | 30 November closing hours (annual / personal / long service) |
| --- | ---: | ---: | ---: | --- | --- |
| John | 29.230 | 14.620 | 6.330 | None | 40.919 / 521.900 / 293.130 |
| Benjamin | 29.769 | 14.889 | 6.447 | None | 38.891 / 16.356 / 116.222 |
| Susan | 26.892 | 13.450 | 5.824 | 8.000 hours personal leave | 85.656 / 87.780 / 90.899 |

The MYOB active employee list also includes Philip and Simona. Both employee Leave tabs showed no assigned leave items, neither appears on the leave report, and no Odoo employee record was found under either full name. Nitin has an Odoo employee profile without a contract start date and was absent from the active MYOB employee list. The proposed setup covers only the three payroll employees with verified leave records.

### Manual Odoo setup proposed for Veer

1. Replace the three fixed 8 November allocations for John with the verified opening hours effective 1 October. Keep the superseded records traceable and confirm they no longer contribute to the balance. Apply the same approach to Benjamin and Susan after checking John. Use the hour-based Australian Paid Time Off (`AU.PT`), Personal Leave (`AU.PL`) and Long Service Leave (`AU.LS`) types. The existing annual allocations use the day-based generic `LEAVE120` type.
2. In **Time Off → Configuration → Accrual Plans**, set up a plan for each of those three types. Accrue in hours **Hourly**, based on worked time, with the first milestone starting immediately and unused hours carried over. Odoo stores five decimal places. The closest stored rates are **0.07692**, **0.03846** and **0.01667** leave hours per eligible hour, respectively.
3. The three Australian paid leave types are currently classified as absences with **Eligible for Accrual Rate** off. Enable eligibility for the paid types used in MYOB and keep unpaid leave excluded. MYOB also excludes both overtime wage items from long service leave. Check overtime and back-pay accrual as exceptions, since the Odoo plan uses the calendar and eligible absence records. [Odoo accrual calculation](https://www.odoo.com/documentation/master/developer/reference/standard_modules/hr/time_off_allocation.html)
4. In **Time Off → Management → Allocations**, enter the opening hours as regular allocations and assign the accrual plans as separate accrual allocations starting 1 October. Reconcile Odoo’s generated hours and recorded leave taken against the 30 November closing figures above. Use only the verified difference for any adjustment. Susan’s eight hours of personal leave is the only deduction shown in the October–November MYOB leave report. No leave requests for the three were visible in Odoo for that period.

The dates and figures above provide the migration basis. Veer will make any agreed live changes manually. [MYOB payroll reports](https://www.myob.com/au/support/myob-business/reporting/payroll-reports) · [Odoo allocations](https://www.odoo.com/documentation/19.0/applications/hr/time_off/allocations.html) · [Odoo accrual plans](https://www.odoo.com/documentation/19.0/applications/hr/time_off/accrual_plans.html)

## Findings and recommended Odoo changes

| Priority | Finding | Recommended Odoo change |
| --- | --- | --- |
| 1 | The shared calendar is named **38 hours/week** and contains five eight-hour days. MYOB paid 38 ordinary or paid-leave hours for each employee. Odoo's saved hourly rates reproduce the MYOB wage lines to the cent at the actual MYOB hours. Using the current calendar adds two hours per employee and an estimated **$227.64** in gross pay across the three, before any other differences. | Set each employee's actual 38-hour roster, with the correct distribution across days. Reconcile the hours represented by the opening leave allocations when changing the calendar. |
| 2 | One MYOB pay contains eight hours of personal leave and 30 hours of attendance. No matching leave record was visible in Odoo for that week. Odoo's Australian Personal Leave (`AU.PL`) pays at 1× and counts towards super. The annual leave opening allocations use generic Paid Time Off (`LEAVE120`), which is excluded by the live ordinary-time-earnings rule and has no STP code. The Australian paid leave type (`AU.PT`) is included and uses STP code `O`. | Record time off against the matching Australian paid leave work types so it replaces ordinary hours. Reconcile the existing annual leave hours and link annual leave to the Australian paid leave type. Confirm Australian long service and personal leave mappings remain in use. |
| 3 | MYOB Back Pay is hourly at 1× and included in qualifying earnings. Its STP category shows **To be assigned**. Odoo's only `BACKPAY.INPUT` type is named **Leave Loading Lump Sum**, carries a leave classification, and triggers separate back-payment withholding. The observed MYOB PAYG agrees with aggregating the extra seven hours with ordinary earnings. With the MYOB hours held fixed, the available Odoo back-payment implementation projects **$22 more PAYG and $22 less net** if this item takes that route. That projection depends on the hosted helper behaving like the available source. The original earning dates and any MYOB manual override remain unverified. | Determine which period the seven hours relate to and which ATO withholding method applies. Map ordinary wage corrections to an appropriately classified taxable wage adjustment that counts for super. For genuine prior-period back pay, use a dedicated input with the correct tax, super and STP treatment. |
| 4 | Odoo has nine opening allocations dated 8 November and no accrual plans. The MYOB annual, personal and long service items accrue **7.6923%**, **3.84615%** and **1.667%** of eligible hours respectively. All three exclude the two unpaid-leave items. The MYOB long service item also excludes the 1.5× and 2× overtime categories. The recorded back-pay hours increased all three accruals. | Set up and assign accrual plans from the confirmed cut-off. Preserve the opening hours, match eligible paid hours and carry-forward, and confirm how overtime and previously accrued back-pay hours should be treated under the applicable employment terms. |
| 5 | MYOB lists 1.5× and 2× overtime items. All live Odoo overtime work types inspected are 1×. No overtime appears in the comparison week. Odoo leave loading is off for the three staff. MYOB lists a leave-loading pay item, with employee entitlement and usage still to confirm. | Map the applicable overtime rates to distinct work types. Set leave loading where supported by the employee's entitlement and match its pay and super treatment. |
| 6 | Both systems have 1 July 2026 tax tables and a 12% employer super rate for this period. The live Odoo calculation adds ordinary-time earnings and overtime-related commissions to qualifying earnings and applies an annual cap. The MYOB guarantee item displays **No limit** and excludes specific categories including Bonus and Annual Leave Loading. The sample contained none of those excluded items and earnings were below the cap. Two Odoo Regular Pay Day fields are blank. | Check each used bonus, commission, loading and allowance against its MYOB and ATO treatment and map the qualifying earnings base accordingly. Check pay history used for the annual cap when cutting over mid-year. Set missing regular paydays from the agreed cycle. Use the actual payment date when checking periods that cross a rate or financial-year boundary. |

## Payroll item mapping

| MYOB | Odoo |
| --- | --- |
| Base Hourly and Base Salary | Employee wage type and rate, Attendance (`WORK100`), and Basic Salary (`BASIC`) |
| Personal Leave Pay, Annual Leave Pay and Long Service Leave taken | Australian paid leave work types, with leave hours feeding Worked Days and `BASIC` |
| Annual, personal and long service leave accruals | Time Off accrual plans and employee allocations. Opening allocations exist. Plans still need setup. |
| Overtime and penalty categories | Work entry types and pay multipliers |
| Back Pay | The current input tagged `BACKPAY.INPUT` is Leave Loading Lump Sum. A verified wage-correction or genuine back-pay mapping is needed. |
| Bonus and Commission | Additional Payments (`EXTRA.INPUT`) with the appropriate distinct pay and super classification |
| Taxable wages, allowances and PAYG | Gross earnings lines and Other Inputs feed Taxable Salary (`GROSS`). Total Withholding (`WITHHOLD.TOTAL`) combines withholding rules and offsets. `GROSS` is the taxable base. |
| Superannuation Guarantee, extra contributions and salary sacrifice | `OTE` → `QE` → `SUPER` for the guarantee, with separate additional contribution and salary sacrifice fields and rules |
| Advance Repayment, Employee Purchase, One-Time Deduction and Union Fee | Post-tax or other deduction input or recurring salary adjustment, depending on confirmed calculation and frequency. No deduction appeared in the sample and no saved Odoo salary adjustment was visible for the three staff. |
| Reimbursements and net pay | `REIMBURSEMENT` or the expense reimbursement rule and Net Salary (`NET`) |

The live rule order puts taxable allowances before the taxable base and withholding, and deductions before net pay. Local source multiplies quantity, rate and amount before aggregating salary-rule totals, and rounds PAYG to whole dollars. Check the rounding order when a future comparison differs by cents or a withholding amount lands on a half-dollar. The sampled hourly rates at the actual MYOB hours reconcile to cents.

## Evidence references

- MYOB Business, recorded pay run dated 27 November 2026, employee pay detail, pay items for tax, Back Pay, super and the three leave accruals. [MYOB payroll reports](https://www.myob.com/au/support/myob-business/reporting/payroll-reports) · [MYOB pay-item documentation](https://www.myob.com/au/support/myob-business/payroll/setting-up-pay-items-categories)
- Live Odoo company, employee payroll versions, calendar, leave allocations and salary rules. Local references include `l10n_au_hr_payroll/models/hr_version.py` (`_compute_wage`), `l10n_au_hr_payroll/models/hr_payslip.py` (`_l10n_au_compute_withholding_amount` and `_l10n_au_compute_backpay_withhold`) and `data/salary_rules/hr_salary_rule_regular_data.xml`. [Odoo Australian payroll](https://www.odoo.com/documentation/19.0/applications/hr/payroll/payroll_localizations/australia.html) · [Odoo accrual plans](https://www.odoo.com/documentation/19.0/applications/hr/time_off/accrual_plans.html)
- ATO guidance for the [2026 withholding schedules](https://www.ato.gov.au/law/view/pdf/ldt/li2026-018.pdf), [back payments](https://www.ato.gov.au/tax-rates-and-codes/schedule-5-tax-table-for-back-payments-commissions-bonuses-and-similar-payments/working-out-the-withholding-amount) and [Payday Super qualifying earnings](https://www.ato.gov.au/businesses-and-organisations/super-for-employers/paying-super-on-payday/what-payments-are-qualifying-earnings).
