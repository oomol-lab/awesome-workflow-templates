# Save Slack Ideas to Google Sheets

Save ideas from a Slack slash command to Google Sheets and reply with a details link.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/slack-ideas-to-google-sheets.n8n.json)
<!-- template-actions:end -->

## Setup

1. Create a Slack app with the `/idea` slash command and install it in your workspace. In **Set me up**, set the Slack workspace ID, app ID, spreadsheet ID and exact tab name. Add the headers `Name` and `Creator` to row 1 within columns A through Z of that tab. Keep each Name unique in the ideas table. [Slack slash command setup](https://docs.slack.dev/interactivity/implementing-slash-commands/)
2. Set `SLACK_SIGNING_SECRET` in your self-hosted n8n environment. Allow the Crypto node to access the variable on that trusted instance using `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`. With an external secret store, set the **Secret** field in **Compute the Slack signature** to your store expression. [Slack request verification](https://docs.slack.dev/authentication/verifying-requests-from-slack/)
3. Attach the same Google Sheets OAuth2 credential with spreadsheet edit access to **Read the configured ideas tab** and **Save the idea to Google Sheets**. Activate the workflow and use the production URL from **Webhook** as the command's Request URL. Try `/idea Add a keyboard shortcut`.

## Behavior

The workflow verifies Slack's signature over the original form, checks the five-minute timestamp window, app, workspace and command, and acknowledges the request before reading the sheet. Slack expects the acknowledgement within three seconds.

The exact idea text becomes `Name`. The Slack username becomes `Creator`, with the user ID used when the username is unavailable. An existing literal Name updates its row. A new Name adds a row. Both fields are written as literal text, including values that start with an equals sign. Duplicate Names stop the write. [Google Sheets value input options](https://developers.google.com/workspace/sheets/api/reference/rest/v4/ValueInputOption)

Only the person who ran the command receives the details link for the confirmed tab, through the response URL in the signed request. When Google Sheets or Slack fails to confirm, check the tab or conversation before sending the command again. The workflow skips Slack-marked retries and disables execution-data saving. Avoid simultaneous submissions of the same new Name, and avoid moving rows while the workflow is writing. Google Sheets handles matching and inserting as separate requests. [Slack response URLs](https://docs.slack.dev/interactivity/handling-user-interaction/#message-responses)

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Slack ideas to Google Sheets](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/0441_HTTP_GoogleSheets_Create_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
