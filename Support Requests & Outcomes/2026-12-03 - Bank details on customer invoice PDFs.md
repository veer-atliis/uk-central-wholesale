# Bank details on customer invoice PDFs

Veer reported the client's request on 3 December 2026 (Australia/Perth). The client wants the highlighted payment section of the customer invoice PDF to show labelled company bank details. Veer requested a read-only investigation and will make the change manually. The request does not establish any change to the bank account customers should pay into.

## Verified in Odoo

- Settings → About showed `saas~19.4+e` (Enterprise Edition) in the live UK Central Wholesale Odoo Online database.
- The standard **Invoice PDF** action uses `account.report_invoice_with_payments`, which calls `account.report_invoice`. A fresh HTML render for invoice `00017908` reproduced the **Tax Invoice** title, payment reference, combined account and clearing number, and Terms & Conditions from the supplied PDF. [Report action](https://uk-central-wholesale.odoo.com/odoo/action-74/232?debug=1) · [Fresh report preview](https://uk-central-wholesale.odoo.com/report/html/account.report_invoice_with_payments/3422) · [Odoo saas-19.4 source](https://github.com/odoo/odoo/blob/saas-19.4/addons/account/views/report_invoice.xml#L457-L464)
- The active Australian QWeb view `l10n_au.report_invoice_document` is a primary view inherited from `account.report_invoice_document`. It adds the BSB after the existing `o.partner_bank_id` output when the selected account is Australian and has a clearing number. Its Inherited Views tab had no entries. [Live Australian view](https://uk-central-wholesale.odoo.com/odoo/action-28/1130?debug=1)
- **Other Info → Recipient Bank** on the posted sample invoice points to a company account with an account holder, account number and separate Australian BSB. The account number and BSB match the values already printed in the PDF. Bank Name is blank. The sample invoice has an existing PDF attachment. [Sample invoice](https://uk-central-wholesale.odoo.com/odoo/customer-invoices/3422?debug=1)

## Agreed PDF fields

Veer confirmed the labels and order below on 3 December 2026. All three values come from the bank account selected in the invoice's **Recipient Bank** field (`o.partner_bank_id`).

| PDF label | QWeb field |
| --- | --- |
| BSB | `o.partner_bank_id.clearing_number` |
| Account Number | `o.partner_bank_id.account_number` |
| Account Name | `o.partner_bank_id.holder_name` |

The proposed layout keeps the existing payment reference on a separate line above the bank details. Render the BSB and account number as text to preserve leading zeroes.

## Proposed change and verification

1. Confirm with Nitin the remittance account and exact account name, BSB and account number to publish. If the confirmed account differs from **Recipient Bank**, resolve the account selection before changing the report. Odoo can select a bank through the configured inbound payment method's journal or fall back to the company's eligible bank accounts. [Odoo bank selection source](https://github.com/odoo/odoo/blob/saas-19.4/addons/account/models/account_move.py#L1032-L1046)
2. Add the extension in an Odoo Online test duplicate using the setup below. [Odoo Online test duplicate](https://www.odoo.com/documentation/19.0/administration/odoo_online.html#duplicate)
3. For posted customer invoices (`out_invoice`) with a verified Australian Recipient Bank and all three values populated, replace the existing bank line with the labelled fields above. Keep the original bank line as the fallback for incomplete details or other records.
4. Compare a short invoice and the original four-page example in HTML and PDF. Use a newly posted test invoice with no stored PDF to verify the official attachment selected by **Send**, and check the portal download if clients use it. Also check a customer credit note and a missing-bank or missing-BSB case. Compare the printed numbers with the selected bank record and verify that the block fits next to the totals and above the terms. Odoo's send flow reuses the stored invoice PDF when one already exists. Check report selection on the customer or sales journal if the send workflow produces a different layout. [Odoo sending source](https://github.com/odoo/odoo/blob/saas-19.4/addons/account/models/account_move_send.py#L669-L701) · [Odoo portal download source](https://github.com/odoo/odoo/blob/saas-19.4/addons/account/controllers/portal.py#L138-L166)
5. After verification, Veer can recreate the extension in production and verify the next freshly generated customer invoice. Archive the new extension view if rollback is needed. Treat any request to replace or reissue an existing invoice PDF separately.

## Manual QWeb setup

1. In developer mode, open **Settings → Technical → User Interface → Views → New**.
2. Set **View Name** to `UK Central Wholesale – invoice bank details`, **View Type** to **QWeb** and **Key** to `ukcw.invoice_bank_details`. Leave **Model of the view** blank, **Sequence** at `16`, **Visibility** at **Public**, and **Active** checked.
3. In **Inherited View**, type `report_invoice_document`, click **Search more…** and select the row whose **External ID** is `l10n_au.report_invoice_document`. Set **View inheritance mode** to **Extension View**.
4. Paste the full XML below into **Architecture** and use **Save manually**. The `$0` placeholder copies the existing bank line into the fallback branch. [Odoo saas-19.4 inheritance source](https://github.com/odoo/odoo/blob/saas-19.4/odoo/tools/template_inheritance.py#L145-L161)

```xml
<data>
    <xpath expr="//p[@name='payment_communication']/t[span[@t-field='o.partner_bank_id']]" position="replace">
        <t t-set="recipient_bank" t-value="o.partner_bank_id"/>
        <t t-if="o.move_type == 'out_invoice' and o.state == 'posted'
                 and recipient_bank and recipient_bank.country_id.code == 'AU'
                 and recipient_bank.clearing_number and recipient_bank.account_number
                 and recipient_bank.holder_name">
            <br/>BSB: <span class="fw-bold" t-field="recipient_bank.clearing_number"/>
            <br/>Account Number: <span class="fw-bold" t-field="recipient_bank.account_number"/>
            <br/>Account Name: <span class="fw-bold" t-field="recipient_bank.holder_name"/>
        </t>
        <t t-else="">$0</t>
    </xpath>
</data>
```

5. Create a customer invoice in the test database. Verify **Other Info → Recipient Bank** points to the intended bank, then confirm the invoice and click **Print**. The PDF should show the existing payment reference followed by BSB, Account Number and Account Name. A new invoice avoids reusing a stored PDF. Verify the bank details against the bank record before using the view in production.

## Printing error on 3 December 2026

Veer's traceback shows the Australian invoice template failed while evaluating the extension's bank condition. The first XML used the older `acc_number` and `acc_holder_name` fields. Odoo `saas-19.4` defines `account_number`, `holder_name` and `clearing_number` on `res.partner.bank`. The XML above corrects both the condition and the two display fields. Veer can replace the Architecture of the existing extension and retry **Print** on the same invoice. Untick **Active** on the custom extension if the standard PDF is needed before the correction is saved. [Odoo saas-19.4 bank account source](https://github.com/odoo/odoo/blob/saas-19.4/addons/account/models/res_partner_bank.py#L28-L30)

## Odoo version upgrades

The extension depends on the Australian invoice template, the named payment paragraph and the bank field names. A change to any of these can deactivate the extension during upgrade or cause an invoice rendering error if the extension remains active and its XML no longer works. Keep the override small and retain its XML. On an upgraded test database, check that the extension is active and generate a fresh Australian customer invoice PDF to verify all three fields and the payment reference before production upgrades. If an active extension breaks invoice rendering, archive it and verify that the standard invoice PDF renders while the XML is corrected. [Odoo upgrade testing](https://www.odoo.com/documentation/19.0/administration/upgrade.html#testing-the-new-version-of-the-database)

Status at 3 December 2026. The original extension failed when Veer printed an invoice. The corrected field names were verified against the matching source. Applying the correction, retesting the PDF and Nitin's confirmation remain pending.
