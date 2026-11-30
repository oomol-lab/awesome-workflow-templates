# Convert Webhook CSV to JSON

Convert an uploaded CSV or plain-text CSV to JSON in the same webhook response.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/convert-webhook-csv-to-json.n8n.json)
<!-- template-actions:end -->

## Setup

1. In **Set the Slack error channel**, replace `YOUR_SLACK_CHANNEL_ID` with the channel ID. In **Notify Slack of the conversion error**, select an n8n Header Auth credential with the header `Authorization` and the value `Bearer YOUR_SLACK_BOT_TOKEN`. Give the Slack app `chat:write` and access to that channel. [Slack message API](https://docs.slack.dev/reference/methods/chat.postMessage/)
2. Configure Basic Auth or Header Auth in **Receive CSV** if the endpoint is for restricted callers. Activate the workflow and copy the HTTPS production URL for `tool/csv-to-json`. Set the ingress request limit to at most 1 MiB plus multipart framing. [n8n Webhook configuration](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/)

## Request and response

POST one uncompressed, UTF-8 CSV of up to 1 MiB. Include a header with unique, nonblank names and at least one row with the same number of fields as the header. Quoted fields can contain line breaks, delimiters and doubled quotes. Numbers and other cell values are returned as strings.

| Request | CSV delimiter | HTTP 200 JSON |
| --- | --- | --- |
| One CSV file in `multipart/form-data`, or the file bytes as `text/csv` | Comma | `{"status":"OK","data":[...] }` |
| Raw body as `text/plain` | Comma or semicolon, selected from the header | `[...]` |

An empty cell is omitted in file mode and returned as an empty string in plain-text mode. A handled conversion error, including unsupported content, returns HTTP 500 and `{"status":"error","data":"There was a problem converting your CSV. Please refresh the page and try again."}`. The workflow sends one Slack diagnostic after responding. It contains a reason category, UTC time and execution ID. Ingress errors outside the workflow, such as rejected authentication or multipart framing, follow n8n's own response and do not send alerts.

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use one quote-aware CSV parser for both paths. Preserve their respective success bodies and the original error envelope. Explicitly support the source's documented `text/csv` upload example and omit the detached request example.

Adapted from [CSV to JSON webhook](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/0686_Code_Webhook_Update_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
