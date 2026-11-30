# Welcome Captured Leads

Back up opted-in form leads to Google Sheets, create their FluentCRM contacts, and send a welcome email and WhatsApp template.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/welcome-captured-leads/) [![n8n JSON](../../assets/n8n-json.svg)](templates/welcome-captured-leads.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Create a `Leads` sheet with columns `submission_id`, `name`, `email`, and `phone`, in that order. Select a Google Sheets connection in **Append the lead backup**. In **Send the welcome email**, connect the IMAP Mailbox account that sends through your SMTP server.
2. In **Validate and reserve the lead**, enter the spreadsheet ID, your HTTPS WordPress URL, the numeric FluentCRM IDs for **New Lead** and **Customer**, and your business name. Bind `FLUENTCRM_API_USER` and `FLUENTCRM_APP_PASSWORD` on the two FluentCRM requests. Use a WordPress Application Password with contact management access. [Create contacts](https://developers.fluentcrm.com/rest-api/operations/contacts/create-contact) · [Update contacts](https://developers.fluentcrm.com/rest-api/operations/contacts/update-contact)
3. Register an approved WhatsApp welcome template with one positional body variable for the lead's name. Set its name and language in **Validate and reserve the lead** and bind `WHINTA_ACCESS_TOKEN` in **Send the Whinta welcome template**. [Whinta API](https://whinta.com/docs/api.html) · [WhatsApp Business Messaging Policy](https://business.whatsapp.com/policy)
4. Create the `LEAD_WEBHOOK_KEY` secret and set **Header** authentication in **Receive a lead submission** with header name `X-Lead-Webhook-Key`. Publish with `enabled` still false and verify an unauthenticated POST is denied. Then set `enabled` to true and publish again.

Send each JSON POST from your trusted form server. Include a stable `submission_id`, `name`, `email`, an E.164 `phone` such as `+12025550110`, and strict booleans `email_opt_in` and `whatsapp_opt_in` attesting to consent for this welcome. Keep the webhook key on the form server and reuse the same submission ID on redelivery.

## Behavior

The workflow reserves each valid submission in persistent State and returns HTTP 202. A repeated submission ID returns a duplicate response without repeating any write or send. It appends a row with literal cell values, creates the contact with **New Lead**, and sends the welcome email and approved WhatsApp message to that submission's recipients. Once both providers accept the sends, it attaches **Customer** to the confirmed FluentCRM contact ID.

HTTP 202 confirms intake. Check the run and provider records for completion. A pending reservation is retained after a failed or unconfirmed write, so redelivery cannot repeat it. Verify the backup row, contact and message receipts before resolving incomplete steps manually. A FluentCRM email conflict stops processing before the welcome sends.

<details>
<summary>In n8n</summary>

Use the production POST webhook at `/lead-capture`. In **Receive a lead submission**, select a Header Auth credential named `X-Lead-Webhook-Key`. Select a Google Sheets OAuth2 credential for the backup request, a matching Basic Auth credential for both FluentCRM requests, a Bearer Auth credential for Whinta, and an SMTP credential in **Send the welcome email**. Set the SMTP sender address along with the other values in **Validate and reserve the lead**.

Create one Data Table with string columns `submission_id` and `status`. Select it in the lookup, reservation and completion nodes. On one regular-mode instance, set `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` to serialize the lookup and insert. The setting applies to the instance. Retain reservation rows to block redelivery. Requests without the correct webhook key receive HTTP 403. Verify that response with the workflow disabled in the settings node before enabling lead processing. [n8n concurrency settings](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/control-concurrency)

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Lead capture with a backup, a FluentCRM contact, and welcome messages](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/0901_HTTP_GoogleSheets_Automate_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Infridet (named in the source workflow) / Zie619 (collection).

The collection’s [MIT notice](https://github.com/Zie619/n8n-workflows/blob/94007c1445d9258a7da116646b79473e7c7c3282/LICENSE) is pinned at a later revision. This is the collection notice at that revision; it does not establish a separate original template author's license. Our changes are listed above; see [repository licensing](../../README.md#licensing).

> MIT License
>
> Copyright (c) 2025 Zie619
>
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

## Changes to the source

Use POST for the lead body, authenticated intake, and a consented Whinta template. Preserve the FluentCRM contact identity across all steps. Replace the sample brand and credentials with deployment settings.

</details>
