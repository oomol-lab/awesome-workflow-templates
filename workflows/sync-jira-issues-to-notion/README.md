# Sync Jira Issues to Notion

Create, update, or archive the matching Notion page when a Jira Cloud issue changes.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/sync-jira-issues-to-notion.n8n.json)
<!-- template-actions:end -->

## Setup

1. In **Verify Jira event and configure scope**, set your Jira Cloud origin (for example, https://your-site.atlassian.net), the exact Jira project key and the Notion data source ID. Set the Jira-to-Notion status names in that node. The defaults map **To Do**, **In Progress**, and **Done** to **To do**, **In progress**, and **Done**.
2. In Notion, use these properties in the selected data source. Share it with the integration and give the integration permission to read, insert and update content. Attach the Notion API credential to **Find pages with the Jira issue ID** and **Apply the Notion change**. [Notion data source query](https://developers.notion.com/reference/query-a-data-source)

   | Property | Type |
   | --- | --- |
   | Title | Title |
   | Issue ID | Number |
   | Issue Key | Text |
   | Link | URL |
   | Status | Select |

3. Set a dedicated, high-entropy Jira webhook secret as `JIRA_NOTION_WEBHOOK_SECRET`. Allow the n8n Code node to read it using `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` and allow the JavaScript runner to use `crypto` with `NODE_FUNCTION_ALLOW_BUILTIN=crypto`. Use a trusted self-hosted instance and restrict workflow editing. Use one production execution slot for this sync, such as N8N_CONCURRENCY_PRODUCTION_LIMIT=1 in regular mode, to avoid concurrent creates for the same issue.
4. Activate the workflow. In Jira Cloud administration, add a webhook with the production URL from **Receive signed Jira event** and the same secret. Enable issue created, issue updated and issue deleted. Include the request body and restrict the webhook with JQL such as `project = YOUR_PROJECT_KEY`. [Jira Cloud webhooks](https://developer.atlassian.com/cloud/jira/software/webhooks/)

## Behavior

The webhook checks the signature against the original request bytes and acknowledges delivery before querying Notion. The acknowledgement confirms receipt. The run finds pages by the numeric Jira Issue ID in the configured data source. A creation event adds an absent page with the Jira key and link. An update changes the matching page title and status. A deletion moves the matching page to Notion Trash. The workflow skips events with an unmapped status unless they are deletions.

Keep the Issue ID unique in this data source. Repeated creation events skip an existing page. If multiple pages match or the lookup is incomplete, the run stops before writing. Updates and deletions skip missing pages. The workflow follows up to 10 query pages and applies events in delivery order.

Check the Notion page when a write times out or the result is unclear. The workflow makes one write attempt per run. For troubleshooting, retain failed executions only if your n8n instance is approved to store the Jira issue data in those records.

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use signed Jira Cloud deliveries, look up all three paths by the same Jira issue ID, and use Notion’s data source API. The source graph synchronizes issue events only.

Adapted from [Sync Jira issues with subsequent comments to Notion database](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Jira/1769_Jira_Stickynote_Sync_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
