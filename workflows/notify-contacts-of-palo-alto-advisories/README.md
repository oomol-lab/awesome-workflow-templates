# Notify Contacts of Palo Alto Advisories

Check the official advisory feed and notify the contacts for GlobalProtect and Traps. Create a Jira maintenance issue for GlobalProtect first.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/notify-contacts-of-palo-alto-advisories/) [![n8n JSON](../../assets/n8n-json.svg)](templates/notify-contacts-of-palo-alto-advisories.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Enter the spreadsheet ID and tab name in **Choose the contact directory**. Add `product`, `name` and `email` headers in columns A through C. Use one address per row with product `GlobalProtect` or `Traps`.
2. Bind your Google Sheets, Jira and Gmail connections. Enter the Jira project ID and non-subtask issue type ID in **Choose the contact directory**.
3. Run **Check advisories now** with the configured destinations. The optional schedule runs daily at 1 a.m. UTC.

## Behavior

The workflow reads Palo Alto Networks’ official RSS feed. It selects advisories published strictly after the start of the previous calendar day, using UTC. Each advisory must link to the official advisory site. Matching is based on the original product names in the title.

For GlobalProtect the workflow creates a maintenance issue and checks Jira’s receipt before emailing that product’s contacts. Traps contacts receive their own advisory without a Jira issue. The email includes the title and official link. Each person receives a separate email. A repeated product and link, or a duplicate email address for the same product, is handled once per run.

A failed or unconfirmed action stops the run. Check Jira and Gmail before starting a fresh run, which can repeat earlier actions because the calendar windows can overlap. The summary includes the Jira keys and Gmail message IDs confirmed in that run.

<details>
<summary>In n8n</summary>

Select the Google Sheets OAuth credential in **Read the contact directory**, the Jira Cloud credential, project and issue type in **Create the GlobalProtect maintenance issue**, and the Gmail credential in **Email the matching contact**. Enter the spreadsheet ID and tab name in **Choose the contact directory**. The schedule and calendar cutoff use the workflow timezone, which defaults to UTC. Saved execution history is disabled because the input includes the contact directory.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Monitor security advisories](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Filter/1772_Filter_Rssfeedread_Monitor_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

The contact directory replaces the source’s training sample. The Traps branch now includes the current Traps advisory. The Open Flow export uses fast-xml-parser with its MIT notices embedded in the Code node.

</details>
