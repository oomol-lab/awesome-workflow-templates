# Create Linear Bugs from Slack Commands

Create a Linear bug from a Slack slash command and reply with its issue link.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/slack-bug-command-to-linear.n8n.json)
<!-- template-actions:end -->

## Setup

1. Create a Slack app with the `/bug` slash command and install it in your workspace. In **Set me up**, set the Slack workspace ID, app ID, Linear team UUID and label UUIDs. Leave the label list empty if the issue should have no labels. [Slack slash command setup](https://docs.slack.dev/interactivity/implementing-slash-commands/) · [Linear issue creation](https://linear.app/developers/graphql)
2. Set `SLACK_SIGNING_SECRET` in your self-hosted n8n environment. Allow the Crypto node to access the variable on that trusted instance using `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`. If you use an external secret store, set the **Secret** field in **Compute the Slack signature** to the store expression. [Slack request verification](https://docs.slack.dev/authentication/verifying-requests-from-slack/)
3. Connect a Linear OAuth2 credential with permission to create issues in the selected team. Activate the workflow and set the command's Request URL to the production URL from **Bug Webhook**. Try `/bug Settings crash on save`.

## Behavior

The workflow verifies the signature over Slack's original form body and checks the five-minute timestamp window, workspace, app and command before acknowledging. Slack expects the acknowledgement within three seconds. The workflow then creates an issue using the submitted title, configured team and labels, and the source's bug-report headings. It adds the Slack username to the description, or the Slack user ID if the username is unavailable.

Only the person who ran the command receives the confirmed issue link, through the response URL included in that signed Slack request. The workflow skips requests marked as Slack retries. It derives the same Linear issue UUID for repeated delivery of one invocation. Linear or Slack requests with uncertain outcomes are not retried automatically. If the link does not arrive, check Linear before issuing a new command. The workflow disables execution-data saving because Slack response URLs are private. [Slack response URLs](https://docs.slack.dev/interactivity/handling-user-interaction/#message-responses)

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Create a Linear bug from Slack](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/0450_HTTP_Stickynote_Create_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
