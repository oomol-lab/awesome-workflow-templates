# Sync Smartlead Campaign Analytics to Google Sheets

Refresh Smartlead campaign activity, match HubSpot companies and update campaign metrics in Google Sheets.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/sync-smartlead-campaign-analytics-to-sheets.n8n.json)
<!-- template-actions:end -->

## Setup

1. In **List Smartlead campaigns** and **Export campaign leads**, select the same HTTP Header Auth credential with header name `X-API-Key` and the Smartlead API key as its value. [Smartlead authentication](https://api.smartlead.ai/authentication)
2. Select a PostgreSQL credential in each PostgreSQL node. Use the three tables in the source's [PostgreSQL schema guide](https://github.com/wukimidaire/postgres_table_templates) under `outbound_activities`. Apply only the relevant three table definitions if provisioning a database. Verify that `ce_campaign` is unique on `campaign_id`, `ce_campaign_activity` on `(campaign_id, id)` and `hubspot` on `(campaign_id, hubspot_company_id)`. In an existing installation, migrate the last two ID-only keys to the matching composite keys, update dependent constraints as necessary and review historical attributions before running. The workflow never runs DDL.
3. Select one HTTP Header Auth credential in the three HubSpot nodes. Use the header `Authorization` with value `Bearer <HubSpot private app token>`. The app needs `crm.objects.contacts.read` and `crm.objects.companies.read`. Set the correct primary company on the relevant HubSpot contacts. [HubSpot associations](https://developers.hubspot.com/docs/api-reference/legacy/crm/associations/associate-records/guide)
4. In **Update campaign report**, connect Google Sheets and select its spreadsheet and tab. Supply one header per column, exactly as shown below. Keep one row per `campaign_id`. Use a private database and reporting sheet appropriate to the account data. Keep the campaign ID column free of formulas and duplicates.
5. Run once manually and check the report before activating the daily midnight schedule. It uses the workflow time zone. Avoid running overlapping executions for the same database and sheet.

```text
campaign_id,status,name,total_companies,lead_count,marketingqualifiedlead_count,salesqualifiedlead_count,opportunity_count,customer_count,lifecyclestage_140669943_count,lifecyclestage_140669942_count
```

## Behavior

The workflow reads the full Smartlead campaign list and each campaign's CSV export. It upserts the campaign metadata and lead activity into PostgreSQL. It keeps a lead in its original campaign even when the same lead ID appears in another campaign. Empty exports still allow campaign metadata to be refreshed.

The workflow checks up to 5,000 eligible activities whose previous HubSpot check is absent or older than 24 hours. It looks up each contact by its exact CRM email and reads the uniquely labeled primary company. Missing contacts and missing, ambiguous or paginated primary associations record a check without attributing a company. The workflow reads lifecycle stage and open-deal count from the confirmed company and stores the result under that campaign and company. HubSpot is read-only.

The sheet is updated by campaign ID after both database stages complete. Total companies counts attributed companies. Stage counts include attributed companies with an open deal and use the original lifecycle identifiers, including the two source custom stages. The report retains stored campaign/company history. If historical associations need removal, reconcile the stored rows in PostgreSQL before running again.

Invalid inputs and provider errors stop the execution. A confirmed database write can remain in place if a later stage fails. Re-running upserts the same keys, and the next complete report refreshes sheet values. If a Sheets response is lost, check the destination for that campaign before manually rerunning.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Smartlead campaign analytics](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/0655_Code_Postgres_Update_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
