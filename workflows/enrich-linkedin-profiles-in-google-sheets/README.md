# Enrich LinkedIn Profiles in Google Sheets

Fill in missing public LinkedIn profile and current company details on their original Google Sheets rows.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/enrich-linkedin-profiles-in-google-sheets/) [![n8n JSON](../../assets/n8n-json.svg)](templates/enrich-linkedin-profiles-in-google-sheets.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Use a dedicated Google Sheets tab with `linkedin_url`, `about` and `company` headings in row 1. Add any of these headings to receive additional public fields: `city`, `company_description`, `company_domain`, `company_employee_range`, `company_industry`, `company_linkedin_url`, `company_logo_url`, `company_website`, `company_year_founded`, `connection_count`, `country`, `current_company_join_month`, `current_company_join_year`, `current_job_duration`, `first_name`, `follower_count`, `full_name`, `headline`, `hq_city`, `hq_country`, `hq_region`, `job_title`, `languages`, `last_name`, `location`, `school`, `state`. Add the public LinkedIn profile links you are authorized to process under `linkedin_url`.
2. Enter the spreadsheet ID and tab name in **Set the spreadsheet, tab and batch**. Set the starting row and batch size (up to 20). Bind the same Google Sheets connection in **Read profile rows**, **Recheck the same profile tab** and **Update the original profile cells**.
3. Subscribe to Fresh LinkedIn Profile Data on RapidAPI and set `RAPIDAPI_KEY` as a secret. Start the workflow manually. [Fresh LinkedIn Profile Data](https://rapidapi.com/freshdata-freshdata-default/api/fresh-linkedin-profile-data)

## Behavior

The workflow checks rows with a valid LinkedIn profile link and an empty `about` cell. It sends the link to Fresh LinkedIn Profile Data and uses the returned profile URL or public ID to confirm the match. It copies the configured public profile and current company fields, up to 3,000 characters per text field. A missing, failed or mismatching response leaves the row untouched. A row with no About text remains eligible on the next run.

Before writing, the workflow checks the headers and compares the source URL and destination cells with the earlier read. It writes literal values to the matching cells and leaves other columns alone. Run one batch at a time and avoid sorting or editing the tab during a run. If Sheets gives an unconfirmed result, inspect the tab before running again.

The workflow uses the original authenticated service. TikHub documents an experience list and current company coverage, while its public example lacks a field that identifies the current employer. Offline tests use the source workflow's response format. Service access and live responses depend on your subscription. [TikHub profile documentation](https://docs.tikhub.io/452347395e0)

<details>
<summary>In n8n</summary>

Configure the spreadsheet, tab and batch in **Set the spreadsheet, tab and batch**. Bind the Google Sheets OAuth2 API credential in **Read profile rows**, **Recheck the same profile tab** and **Update the original profile cells**. Bind Header Auth in **Read the matching public profile**. Set the credential’s Name field to `X-RapidAPI-Key` and its Value field to your Fresh LinkedIn Profile Data API key. Use the manual trigger and read the result in **Confirm updated profile cells** or **No profile cells updated**.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [LinkedIn Profile Enrichment Workflow](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/0708_Code_Filter_Update_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
