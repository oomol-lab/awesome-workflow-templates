# Sync Jotform Webinar Registrations to KlickTipp

Subscribe webinar registrants in KlickTipp and apply tags for their webinar, start time and reminder interval.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/sync-jotform-webinar-registrations-to-klicktipp/) [![n8n JSON](../../assets/n8n-json.svg)](templates/sync-jotform-webinar-registrations-to-klicktipp.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Receive the webinar booking**, select the Jotform connection and set the webinar form ID. Enter that ID in **Check the submission identity** as well. The connection uses Jotform's standard API region. Use the same Jotform account in **Read the original Jotform submission**. Use a registration form that presents the appropriate consent for the contact and reminder processing you intend.
2. In **Verify the booking and map fields**, enter the KlickTipp opt-in process ID and the six custom field IDs in `config.fields`. Use a URL field for the profile, Decimal Number for experience, Date & Time for the webinar start, and text fields for notes, webinar and reminder. Set the exact Jotform question labels in `config.labels`. The prefilled labels match the source's German-language form.
3. Set the secret Variables **KLICKTIPP_USERNAME** and **KLICKTIPP_PASSWORD** to a KlickTipp account with Management API access. Choose the approved opt-in process in KlickTipp before enabling the workflow. [KlickTipp Management API](https://developers.klicktipp.com/management-api)

## Behavior

Each accepted booking is read from Jotform using its submission ID and checked against the selected form. The workflow sends the participant email, optional international SMS number and configured fields to the selected KlickTipp opt-in process. It reuses exact matches for the webinar, start time and reminder tags, creates missing tags, and applies those tag IDs to the same subscriber email.

Use `YYYY-MM-DD HH:mm` for the start choice. The start uses the original workflow's fixed UTC+01:00 offset year-round. Birthdays are sent as midnight UTC, and experience in years is multiplied by 100 for the KlickTipp Decimal Number field. A nonempty malformed profile URL is replaced with a placeholder. Blank optional fields are omitted.

Run results contain the submission ID, subscriber ID and applied tag IDs. If a write fails after other operations succeeded, the subscriber or new tags can already exist in KlickTipp. Check those records before replaying. The workflow makes one write attempt per step. KlickTipp manages the selected opt-in process and any associated confirmation messages.

<details>
<summary>In n8n</summary>

Install the official `n8n-nodes-klicktipp` community package (verified with 1.0.48). Attach a JotForm API credential and select the form in **Receive the webinar booking**. In **Verify the booking and map fields**, configure the form's API region. For **Read the original Jotform submission**, add a Header Auth credential with header name `APIKEY` and a key that can read that form's submissions. Set the question, field and opt-in mappings in **Map the Jotform answers**.

Attach the same predefined **KlickTipp API** credential to **Subscribe the registrant**, **List existing KlickTipp tags**, **Create missing KlickTipp tags** and **Tag the same subscriber**. The JotForm node registers the callback when you activate the workflow. Keep its URL private. The workflow checks the submission ID and form against the authenticated Jotform API before using any answers. A repeated delivery on this endpoint can run the same booking again. The workflow disables saving execution data because the submission can contain personal information.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Read the authoritative submission, make the destination mappings configurable and confirm that KlickTipp accepted the final tag assignment.

Adapted from [Jotform to KlickTipp integration - webinar registration](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Aggregate/0691_Aggregate_Jotform_Create_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). [Original n8n workflow by KlickTipp](https://n8n.io/workflows/2755-jotform-to-klicktipp-integration-webinar-registration/).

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
