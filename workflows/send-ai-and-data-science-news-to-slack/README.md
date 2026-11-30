# Send AI and Data Science News to Slack

Classify new articles from your RSS feeds, record each decision in Google Sheets and post summaries of AI and data science matches to Slack.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/send-ai-and-data-science-news-to-slack/) [![n8n JSON](../../assets/n8n-json.svg)](templates/send-ai-and-data-science-news-to-slack.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Create the two tabs below. Place the headers in row 1. Copy over existing article history before switching an active feed list to this workflow.
2. In **Set the spreadsheet, topic and approved publishers**, enter the spreadsheet ID, the Slack channel ID and a comma-separated list of exact feed and publisher hostnames. The default topic includes AI, data science, machine learning, algorithms and big data. Edit the topic to narrow the results.
3. Connect Google Sheets in **Read followed feeds and existing article URLs**. Connect Google Sheets, OpenAI and Slack in **Classify, summarize and record this article**. Bind **Jina Key** to a secret variable named `JINA_API_KEY`. Add the Slack app to the chosen channel and publish the workflow.

| Tab | Headers |
| --- | --- |
| `rss_feed` | `rss_feed_url`, `website` and optional `enabled` |
| `article_database` | `article_url`, `summarized`, `summary`, `website`, `fetched_at`, `publish_date` in that order |

## Behavior

Every 15 minutes, the workflow reads the configured feeds and compares article URLs with the existing history. New articles from an empty history are eligible on the first run. The first enabled feed that contains a duplicate URL supplies the website label. Leave `enabled` blank to include a feed, or set it to `No` to pause it.

The classifier checks each new article’s title and excerpt. An unrelated article is recorded as `NO (not relevant)`. For a match, Jina Reader retrieves the exact linked article and OpenAI produces an English overview, key points and why the article matters. The workflow stores the summary as `YES` and posts the matching summary to Slack after Google Sheets confirms the row. Check the article URL and destination before manually recovering any unconfirmed result.

Use direct HTTPS RSS 2.0 or Atom feed URLs and final publisher links you have permission to process in Jina Reader and OpenAI. Social platforms and known short-link domains are excluded. A run handles up to 20 feeds and 100 unseen articles. Feeds over 600,000 characters are skipped, and summarization uses up to 24,000 characters per article.

<details>
<summary>In n8n</summary>

Set the same spreadsheet, channel, host list and topic in **Set the spreadsheet, topic and approved publishers**. Select one Google Sheets OAuth2 credential in the read and append HTTP Request nodes. In the two OpenAI requests, Jina Reader and Slack, configure separate Header Auth credentials with header name `Authorization` and a bearer token for the corresponding service. Slack requires `chat:write`.

Activate the imported workflow to check feeds. Run a single self-hosted regular-mode deployment per history tab with `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` to serialize scheduled executions. Keep the execution history private. Network or model errors may interrupt a scheduled run. Review URL-specific write results before clearing a pending reservation. [n8n concurrency control](https://docs.n8n.io/hosting/scaling/concurrency-control/)

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [AI-powered information monitoring with OpenAI, Google Sheets, Jina AI and Slack](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/1281_Code_Schedule_Monitor_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Dataki (original workflow); Zie619 (collection).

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

The [original n8n gallery listing](https://n8n.io/workflows/2799-ai-powered-information-monitoring-with-openai-google-sheets-jina-ai-and-slack/) credits Dataki.

</details>
