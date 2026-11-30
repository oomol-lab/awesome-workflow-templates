# Route Lemlist Replies to HubSpot

Classify first Lemlist campaign replies and route them to a campaign opt-out, a HubSpot deal or task, or a Slack alert.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/route-lemlist-replies-to-hubspot/) [![n8n JSON](../../assets/n8n-json.svg)](templates/route-lemlist-replies-to-hubspot.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Verify the reply and set destinations**, enter your Lemlist workspace ID, Slack channel ID and HubSpot account ID, region (`app` or `app-eu1`), pipeline ID and deal stage ID. Use values for the same accounts as your credentials.
2. Bind your OpenAI connection in **Classify the original reply** and Slack connection in **Notify the configured Slack channel**. Give Slack permission to post to the chosen channel. Set `LEMLIST_WEBHOOK_SECRET` to a random 64-character lowercase hex string, `LEMLIST_API_AUTH` to the full Basic authorization value for a Lemlist key in that workspace (encode a colon followed by the API key with Base64 and prefix it with `Basic `), and `HUBSPOT_API_AUTH` to the full Bearer value for an accepted HubSpot app token. The app needs contact read and write, deal write and CRM task access.
3. Publish and enable the workflow. Register the production HTTPS URL with Lemlist using `POST /api/hooks?isFirst=true` and the JSON fields `targetUrl`, `type: "emailsReplied"`, and `secret`. The workspace key needs permission to edit integrations. Restrict access to execution records because incoming webhook payloads include a shared secret and reply text. [Lemlist webhook registration](https://developer.lemlist.com/api-reference/endpoints/webhooks/add-webhook)

## Behavior

- A clear opt-out unsubscribes the original email from its campaign after the lead, campaign and email are verified. The classifier requires a recognizable direct English opt-out before making this change. A possible opt-out outside those phrases goes to Slack for review.
- An interested reply marks the original campaign lead as interested. Independently, the workflow finds or upserts the HubSpot contact by the original email and creates a deal in the configured stage. Slack receives the link only after HubSpot returns a deal ID.
- An out-of-office reply finds or upserts that contact and creates an associated follow-up task, due at the reply time or at workflow time if the event lacks a usable date.
- Other replies send the campaign link to Slack. Third-party replies are skipped. Slack alerts contain links without the original reply text.

HTTP 202 confirms intake. Each accepted activity reserves one attempt before writing and keeps individual outcomes in the run. Inspect the affected service if a write is unconfirmed. Delivery retries of the same activity skip existing reservations, including pending reservations. Use the workflow on authorized campaigns and accounts.

<details>
<summary>In n8n</summary>

Set the account and destination fields in **Verify the reply and set destinations**, and enter the lowercase SHA-256 digest of the webhook secret there. Register the production HTTPS URL with the original secret and `isFirst=true` after activating the workflow. Bind the OpenAI credential in **Classify the original reply** and the Lemlist API credential in **Read the original campaign lead** and **Update the matched Lemlist lead**. Use Header Auth with `Authorization: Bearer …` in **Read the original email in HubSpot**, **Upsert the matching HubSpot contact** and **Create the associated HubSpot deal or task** using the same HubSpot app token, and use a separate Slack Header Auth credential in **Notify the configured Slack channel**.

Use one production execution slot and a dedicated Data Table with text columns `request_key`, `status` and `receipt`. Select it in **Read the activity ledger**, **Reserve this activity** and **Record the activity outcomes**. Keep pending rows until the affected systems have been checked. Recover individual actions after checking their receipts. Resuming directly from a write node bypasses the reservation.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [lemlist <> GPT-3: Supercharge your sales workflows](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/OpenAI_and_LLMs/lemlist%20__%20GPT-3_%20Supercharge%20your%20sales%20workflows.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). The original workflow is credited to Lucas Perret. The collection notice does not establish a separate license for the original workflow. See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

[Original workflow by Lucas Perret](https://n8n.io/workflows/1838-lemlist-lessgreater-gpt-3-supercharge-your-sales-workflows/).

## Changes to the source

Use one structured category and retain the independent campaign and CRM effects. Use the actual campaign from the reply and configurable HubSpot ownership and stage. Verify matching records and keep one attempt per activity.

</details>
