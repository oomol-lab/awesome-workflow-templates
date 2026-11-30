# Add Google Sheets Emails to Mailchimp

Read a Google Sheets range every two seconds and add its opted-in email addresses to one Mailchimp audience.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/add-sheet-emails-to-mailchimp.n8n.json)
<!-- template-actions:end -->

## Setup

1. In **Read the email rows**, connect Google Sheets using OAuth2 and enter the spreadsheet ID. Replace the example sheet and range `sheetone!A:C` as needed. The first row of the selected range must include the exact header `email`. Keep only rows with valid email addresses and consent for this audience in the range.
2. In **Add subscribers to the audience**, connect Mailchimp and select the audience that should receive those subscribers. The action reads only the email address from each row and subscribes it immediately. Use an audience that accepts email-only new members. [Mailchimp Add member](https://mailchimp.com/developer/marketing/api/lists/members/create-member)
3. Activate the imported workflow when ready. Each activation starts the native two-second interval.

## Behavior

Every tick reads the full configured range. A header-only or empty range makes no Mailchimp requests. For each row, the workflow attempts to add its email with status `subscribed`. It does not update existing contacts. Mailchimp may reject an address that is already a member. A provider error stops that execution, and additions confirmed before the error still take effect.

Each scheduled run reads the range again. There is no within-run retry or progress checkpoint. Earlier runs can still be running when another tick fires. Keep the input range limited to addresses ready to add. If an add has an unknown outcome, deactivate the workflow and check the audience before resuming.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Google Sheet to Mailchimp](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Manual/0349_Manual_GoogleSheets_Automation_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
