# Route ERPNext Website Inquiries

Read eligible website leads, match the inquiry to the company directory, and notify responsible staff in Outlook.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/route-erpnext-website-inquiries/) [![n8n JSON](../../assets/n8n-json.svg)](templates/route-erpnext-website-inquiries.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set ERPNext and company references**, enter the ERPNext HTTPS origin, a system signature and your allowed recipient domains. Connect **Read the same ERPNext Lead** to the same ERPNext site with read access to Lead.
2. Enter the IDs of the company profile and policy Google Docs, and the spreadsheet IDs and ranges for the contact directory and abbreviations. Connect Google Docs and Google Sheets in the four read nodes. The contact range needs `Route`, `Responsibility`, `Name` and `Email` headers. Use the same key and responsibility on multiple rows when several people own a route. The abbreviation range needs `Abbreviation` and `Meaning` headers. Each range supports up to 500 data rows.
3. Connect OpenAI in **Classify and summarize the inquiry** and the authorized sending Outlook mailbox in **Notify the responsible contacts in Outlook**. Limit reference access and processing to documents and lead notes you are authorized to share with these services.
4. In **Receive the ERPNext Lead event**, select **Header** authentication, name the header `X-Lead-Webhook-Key`, and bind a secret variable. Publish with **Enable Notifications** off. Verify a request without the header receives HTTP 401. Enable notifications in **Set ERPNext and company references** and publish again.
5. In ERPNext, register the published HTTPS URL as a POST Webhook for DocType **Lead**, Doc Event **after_insert** (the Lead insertion event). Send the matching `X-Lead-Webhook-Key` as a custom HTTP header. Set the request structure to JSON and use the payload below. [Frappe webhooks](https://docs.frappe.io/framework/user/en/guides/integration/webhooks)

```json
{"name":"{{ doc.name }}","source":"{{ doc.source }}","status":"{{ doc.status }}"}
```

## Behavior

The webhook acknowledges the request before processing. The workflow reads the same Lead by name and proceeds only when the event and the current Lead report **Website** and **Open**, and the current Lead contains nonblank notes. It reads the four reference sources and asks OpenAI to classify the inquiry and summarize it. The model receives route keys and responsibilities from the contact directory. The workflow resolves those keys to directory recipients in the configured domains, formats the notification with the configured signature, and links to the original Lead.

Unrelated or unresolved inquiries and model refusals produce no email. Outlook acceptance appears in the workflow run. The acceptance means Microsoft queued the message for sending. [Microsoft Graph sendMail](https://learn.microsoft.com/en-us/graph/api/user-sendmail?view=graph-rest-1.0) A reserved Lead is sent once by the workflow. If an Outlook response is missing, check Sent Items and the workflow reservation before taking any recovery action. Keep workflow State capacity available. Access to execution history should be limited to people allowed to see Lead details.

<details>
<summary>In n8n</summary>

Set the same values in **Set ERPNext and company references**. Attach a **Header Auth** credential to **Receive the ERPNext Lead event** with header name `X-Lead-Webhook-Key` and the secret as the value. Configure the ERPNext API, Google Docs OAuth2, Google Sheets OAuth2, OpenAI and Microsoft Outlook OAuth2 credentials in their respective nodes. Use the Outlook account that should send the notification. Leave **Use Shared Mailbox** off.

Create a Data Table with string columns `request_key`, `status` and `receipt` and select it in **Look up the Lead delivery**, **Reserve delivery for this Lead** and **Record Outlook acceptance**. Use one regular-mode production execution slot so the lookup and reservation run serially, for example `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` on the self-hosted instance. The Data Table holds the delivery status. Turn on `enableNotifications` in **Set ERPNext and company references** after completing the credential and table setup. Activate the workflow and register its production webhook URL in ERPNext. [n8n concurrency settings](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/control-concurrency)

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use current ERPNext Lead Notes and explicit reads of the four configured reference sources. Replace free-form parsing with structured classification and resolve recipient addresses from the trusted contact directory. Authenticate the webhook and verify both the event and the retrieved Lead before processing.

Adapted from [AI-Driven Lead Management and Inquiry Automation with ERPNext & n8n](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/OpenAI_and_LLMs/AI-Driven%20Lead%20Management%20and%20Inquiry%20Automation%20with%20ERPNext%20%26%20n8n.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). Amjid Ali developed the original workflow. Configuration, routing, validation and email rendering were adapted for this template. See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

</details>
