# Audit Gmail Payment Rails in Sheets

Review payment-related Gmail receipts across seven rails and record the available evidence in Google Sheets.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/audit-gmail-payment-rails-in-sheets/) [![n8n JSON](../../assets/n8n-json.svg)](templates/audit-gmail-payment-rails-in-sheets.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set the audit date and target tab**, set the first Gmail search date in `YYYY/MM/DD` format, the spreadsheet ID, and the target tab name. The default search date is `2025/08/01` and the default tab is `rails`. Use a dedicated tab for each mailbox.
2. In cells A1:L1, enter these headings in order: `record_key`, `gmail_message_id`, `rail`, `merchant`, `amount`, `currency`, `message_date`, `last4`, `evidence`, `note`, `sender_domain`, `evidence_excerpt`. Leave enough rows for new results.
3. Connect Gmail in **Search Gmail for rail evidence** and Google Sheets in **Read the existing rail keys** and **Upsert the rail evidence**. Run the workflow manually.

## Behavior

The audit searches PayPal, Apple, Google Play, Google Pay, Stripe/Paddle, SEPA, and Klarna. It inspects up to 200 messages per rail. Empty rails do not stop the audit. Results update the same rail and Gmail message ID on later runs.

Rows contain the Gmail message date, a subject-derived merchant label, the domain from the sender header, and the amount, currency and card ending when the visible evidence supports them. The evidence excerpt keeps matched words or tokens. Gmail bodies and attachments are outside the search output. **VERIFIED** means the subject or snippet states one amount and its currency, without a card-added or seller-onboarding signal. The label does not confirm a charge settled. Amounts keep their original decimal notation and explicit sign, and a bare dollar sign leaves the currency blank. **UNCERTAIN** marks missing or ambiguous evidence. Review rows against the original message before acting on them.

The workflow reads Gmail and writes literal values only to the configured Sheets tab. Keep the tab private to authorized reviewers. Run one audit at a time and keep the rows in place until it finishes. If a write receipt is unclear, check the tab before rerunning. Payments without email receipts may be absent.

<details>
<summary>In n8n</summary>

Enter the same settings in **Set the audit date and target tab**. Select the same Gmail OAuth credential in the seven search nodes and in **Read receipt metadata and snippets**. Select Google Sheets OAuth2 in **Read the existing rail keys** and **Upsert the rail evidence**, then run the manual trigger.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Inbox Rail Audit – Gmail payment rails to Google Sheets](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/Gmail_and_Email_Automation/Inbox%20Rail%20Audit%20-%20Gmail%20payment%20rails%20to%20Google%20Sheets.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). This adaptation gives each result a stable message-and-rail key and limits the copied evidence. See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

</details>
