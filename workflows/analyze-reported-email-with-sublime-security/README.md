# Analyze Reported Email with Sublime Security

Analyze attached email reports with your organization’s active Sublime Security rules and send a summary to a private Slack channel.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/analyze-reported-email-with-sublime-security.n8n.json)
<!-- template-actions:end -->

## Setup

1. Select your dedicated report inbox IMAP credential in **Listen to the report mailbox**. Use TLS with certificate validation and select the mailbox where authorized reports arrive as attached emails. The trigger uses Resolved format to preserve the attachments as binary data. [n8n IMAP trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.emailimap/)
2. In **Analyze with Sublime Security**, select an HTTP Header Auth credential with header `Authorization` and value `Bearer YOUR_SUBLIME_API_TOKEN`. Use the endpoint for your approved Sublime Security organization. The template uses the documented cloud endpoint. [Sublime Analyze a raw message](https://docs.sublime.security/reference/analyzemessage)
3. In **Post the summary to Slack**, choose the Slack credential and private response channel. Invite the app to the channel and grant permission to post there. Run **Run the synthetic sample** with your test credentials and channel to analyze the built-in harmless sample, then activate the mailbox trigger.

## Behavior

The workflow sends the original bytes of each report’s first attachment to Sublime only if its media type is `message/rfc822`. Sublime runs your organization’s active detection rules. Slack receives the match count, matched rule names and any rule execution failure count. When the first attachment is absent or has another media type, Slack receives a missing-email-attachment notice. The built-in manual sample follows the same analysis path and its Slack summary is labeled.

Report contents stay out of Slack. Use a mailbox and Sublime organization approved to process the attached emails. Execution history is disabled by default because the incoming data contains complete messages. The IMAP trigger marks reports read on receipt, so a failed analysis does not automatically reprocess the email. Check the report mailbox when manually recovering a failed run. A failed or invalid response from Sublime produces no successful match summary.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Receive and analyze emails with rules in Sublime Security](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/1161_Code_Slack_Send_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

The original pinned test email was replaced with a synthetic message. The first-attachment and active-rule behavior is preserved.

</details>
