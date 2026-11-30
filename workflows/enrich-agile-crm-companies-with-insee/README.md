# Enrich Agile CRM Companies with INSEE

Match French companies to the official Sirene register and fill their headquarters address and SIREN in Agile CRM.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/enrich-agile-crm-companies-with-insee/) [![n8n JSON](../../assets/n8n-json.svg)](templates/enrich-agile-crm-companies-with-insee.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set the Agile CRM subdomain**, set your Agile CRM subdomain. In Agile CRM, create the company custom fields `SIREN` (Text Field) and `RO` (Number). Set `RO` to `1` for any company you want to exclude.
2. Set `AGILE_CRM_BASIC_AUTH` as a secret variable. Encode your Agile CRM account email, a colon, and your REST API key with Base64 and prefix the result with `Basic `. Use an account that can read and edit companies in that workspace. Bind the secret to `auth` in **List the Agile CRM companies** and to `agileAuth` in **Match and update the next company**. Add `INSEE_API_KEY` from your public Sirene subscription and bind it to `inseeKey` in **Match and update the next company**. [Agile CRM company API](https://github.com/agilecrm/php-api#2-company) · [INSEE API access](https://www.data.gouv.fr/dataservices/api-sirene-open-data)
3. Run the workflow manually or enable the schedule at 00:00 UTC every day. Use one active copy for the workspace.

## Behavior

The workflow scans up to 40 pages of 25 Agile CRM companies. It skips read-only records and uses an existing nine-digit SIREN when available. Without a SIREN, it requires a unique exact match to the registered legal name. It checks the same legal name, SIREN and headquarters SIRET before using the publicly available active address. Ambiguous or mismatching results leave the CRM untouched.

The workflow rechecks the original CRM ID and its read-only field immediately before writing. It updates only the office address and SIREN, then reads those fields back. A failed lookup leaves the matched record untouched. If a write is unconfirmed, check the record before rerunning. Records that already contain both intended values skip another write.

The workflow paces company lookups to stay within the public Sirene request quota. A quota error stops the run, and earlier confirmed updates remain in the CRM. The workflow uses INSEE Sirene 3.11. INSEE plans to maintain this version through mid-2028. [INSEE release notes](https://www.insee.fr/fr/information/9053325)

<details>
<summary>In n8n</summary>

Set the same Agile CRM subdomain in **Set the Agile CRM subdomain**. Use HTTP Basic Auth with your Agile CRM account email and REST API key in **List the Agile CRM companies**, **Recheck the original Agile CRM company**, **Update the company address and SIREN** and **Read back the updated company**. Use Header Auth in **Look up the registered legal unit** and **Read the registered headquarters**. Set its Name field to `X-INSEE-Api-Key-Integration` and its Value field to your INSEE key. Enable the schedule after configuring the same workspace and fields.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [INSEE Enrichment for Agile CRM](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/1460_Code_Schedule_Automation_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
