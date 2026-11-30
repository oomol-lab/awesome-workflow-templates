# Append Webflow Form Submissions to Google Sheets

Record each signed Webflow form submission in Google Sheets, with its submitted fields and date.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/append-webflow-form-submissions-to-google-sheets/) [![n8n JSON](../../assets/n8n-json.svg)](templates/append-webflow-form-submissions-to-google-sheets.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Verify Webflow and set the destination**, set the Webflow site ID, Google spreadsheet ID and tab name. Connect a Google Sheets account with edit access. Create a dedicated tab or use an existing tab whose field names are unique and contiguous in row 1. Start with a blank tab if you want the workflow to create all headers. Leave enough grid columns for the forms.
2. Register the published HTTPS webhook URL as a Webflow Data API v2 `form_submission` webhook for that site. Registration requires `sites:write`. Set the secret Variable **WEBFLOW_WEBHOOK_SECRET** to the signing key returned for a site-token registration, or use the OAuth app's client secret for an OAuth registration. [Register the webhook](https://developers.webflow.com/data/reference/webhooks/create) · [Verify Webflow signatures](https://developers.webflow.com/data/docs/working-with-webhooks)

## Behavior

The workflow checks the timestamp and HMAC using the Webflow Data API SDK's JSON signing method. It verifies the site and reserves the submission ID before acknowledging it. Google Sheets confirms the appended row in the workflow run. A repeated submission ID receives an acknowledgment without a second row. A new submission arriving during a write receives a temporary error so Webflow can retry it.

Each field gets its own column. New names are added after the existing headers. Missing or null values leave blank cells. Boolean checkbox values remain booleans, text stays literal, and lists and objects become JSON text. Two reserved columns hold the original submission time in UTC and the Webflow submission ID. If the event has no usable submission time, the workflow records the receipt time. Data is written with Google Sheets' `RAW` option so a form value that starts with `=` stays text. [Google Sheets append](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values/append)

Use a tab dedicated to this workflow and keep other automations from changing its headers during a write. A failed or uncertain append leaves the submission reserved. Check the run and search the tab for the Webflow submission ID before recovering it. An interrupted run may leave the writer reservation in State; stop incoming deliveries and confirm that no write is still running before clearing that reservation.

<details>
<summary>In n8n</summary>

Use a self-hosted HTTPS webhook. Set the same site and Sheet values in **Verify Webflow and set the destination**. Expose the signing secret as `WEBFLOW_WEBHOOK_SECRET` to the trusted Code runner. Allow the built-in `crypto` module there with `NODE_FUNCTION_ALLOW_BUILTIN=crypto` and permit the Code node's `$env` access on that trusted instance. The template verifies the signature using the original webhook bytes. Activate the workflow and register its production URL in Webflow. Use a separate webhook registration for each deployment.

Attach the same **Google Sheets OAuth2 API** credential to **Read row 1 headers**, **Write the new headers** and **Append the form row**. Create a Data Table with string columns `request_key`, `status` and `receipt`, and select it in **Find the submission reservation**, **Reserve this submission ID** and **Record the append receipt**. On a regular-mode instance set `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` so the reservation and header updates execute serially. This setting affects the instance. [n8n concurrency settings](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/control-concurrency)

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Verify deliveries and avoid repeating an append for the same submission ID. Add the ID to the row for recovery and fix the original missing-date fallback.

Adapted from [Send Webflow form data to Google Sheets](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Googlesheets/0635_GoogleSheets_Webflow_Create_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Giovanni Ruggieri (original workflow) and Zie619 (collection). See the [original n8n gallery template](https://n8n.io/workflows/2555-send-webflow-form-data-to-google-sheets/).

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

</details>
