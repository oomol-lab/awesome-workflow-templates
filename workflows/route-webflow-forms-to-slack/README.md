# Route Webflow Forms to Slack

Send each Webflow submission to the Slack channel named for its form. Create missing channels and announce them in the workspace-wide channel.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/route-webflow-forms-to-slack/) [![n8n JSON](../../assets/n8n-json.svg)](templates/route-webflow-forms-to-slack.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Enter the Webflow Site ID in **Verify the Webflow signature and site**. Publish the workflow, then register its HTTPS URL with Webflow Data API v2 as a `form_submission` webhook. Registration requires `sites:write`. Save the signing secret Webflow returns for a site API token. If you register through a Webflow OAuth app, use that app's client secret. Set the `WEBFLOW_WEBHOOK_SECRET` secret variable in **Verify the Webflow signature and site**. [Register the Webflow webhook](https://developers.webflow.com/data/reference/webhooks/create) · [Verify Webflow signatures](https://developers.webflow.com/data/docs/working-with-webhooks)
2. Install a Slack app as a bot in the intended workspace with `channels:read`, `channels:manage`, `chat:write` and `chat:write.public`. Set its bot token in the `SLACK_BOT_TOKEN` secret variable in **Route the submission in Slack**. Use a workspace installation so discovery, channel creation and messages all use that same workspace. [Slack channel discovery](https://docs.slack.dev/reference/methods/conversations.list/) · [Create Slack channels](https://docs.slack.dev/reference/methods/conversations.create/) · [Post Slack messages](https://docs.slack.dev/reference/methods/chat.postmessage)
3. Name each Webflow form for the public Slack channel that should receive its fields. Use distinct names for forms that need separate channels. Route only data you can share with that workspace. Externally shared Slack channels are excluded.

## Behavior

The workflow verifies the signature, timestamp and site before reserving the Webflow submission ID in persistent State. It returns HTTP 200 after acceptance. Slack delivery runs after the response and its receipt appears in the workflow run. Repeated submission IDs receive an acknowledgment without another Slack write.

The workflow checks open public channels for the form name in lowercase with spaces replaced by hyphens. It reads up to 100 pages and stops if Slack still reports another page. If it creates a channel, it announces the new channel in the workspace-wide channel marked as general before posting the form fields. Submitted values are rendered as plain text with link previews disabled. A channel lookup or Slack write failure stops that execution. Keep space available in workflow State for submission reservations. If a result is uncertain, check the channel and any messages in Slack before recovering the reserved submission. Do not delete the reservation or retry the failed write until you have confirmed what was accepted.

<details>
<summary>In n8n</summary>

Use a self-hosted HTTPS endpoint. Enter the same Webflow Site ID in **Verify the Webflow signature and site**, allow `NODE_FUNCTION_ALLOW_BUILTIN=crypto` in the Code task runner and set `WEBFLOW_WEBHOOK_SECRET` in the trusted runner environment accessible to that node. Activate the workflow before registering its production webhook URL in Webflow.

Attach the same **Header Auth** credential with header name `Authorization` and value `Bearer <Slack bot token>` to every Slack HTTP Request node. In n8n, create a dedicated Data Table with string columns `request_key`, `status`, and `receipt` and select it in **Look up the submission ID**, **Reserve this submission ID** and **Record the successful Slack delivery**. On a regular-mode instance, set `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` so the Data Table lookup and insert run serially. This is an instance-wide setting. The Data Table holds the reservation and the successful delivery receipt. Limit access to failed executions, which can contain form fields. [n8n concurrency settings](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/control-concurrency)

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use signed Webflow Data API v2 events. Verify Slack's channel and message receipts, reserve submissions before acknowledging them, and keep form text out of the general-channel announcement. The workspace-wide channel is found through Slack's general-channel flag.

Adapted from [Manage Webflow form submissions in Slack](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/1958_Code_Slack_Send_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Kreonovo (source guide); Zie619 / n8n-workflows (collection).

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
