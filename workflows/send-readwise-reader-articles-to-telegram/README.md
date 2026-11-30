# Send Readwise Reader Articles to Telegram

Check Readwise Reader every ten minutes and send updated articles without child documents to one Telegram chat.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/send-readwise-reader-articles-to-telegram/) [![n8n JSON](../../assets/n8n-json.svg)](templates/send-readwise-reader-articles-to-telegram.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set the Telegram chat and first sync**, set the exact numeric Telegram chat ID as text. Use a chat where you are allowed to share the selected Reader articles and summaries. Connect Reader in **Read the next Reader document page** and your Telegram bot in **Send the next confirmed Reader article**. Give the bot permission to send to that chat.
2. Enable persistent State. The first run looks back ten minutes by default. Set **Initial After** to an ISO 8601 timestamp if you want a different first checkpoint. Keep the same Reader account and destination for subsequent runs.
3. Use the manual start or publish the ten-minute UTC schedule. Run one instance at a time. Draft and published runs keep separate checkpoints.

## Behavior

The workflow reads up to 16 pages from the [Readwise Reader document list](https://readwise.io/reader_api#document-list). It checks the complete list for child documents before selecting articles updated after the last checkpoint. An article with an older highlight still has a child and stays out of the chat. Each message uses the title, author, source link and summary from its own article. The workflow uses the Reader link if the original URL is missing. Summaries are trimmed to fit Telegram.

An incomplete library scan or a window with more than 250 updated articles stops before sending. A complete scan with no eligible articles still moves the checkpoint. If Telegram does not confirm a send, the checkpoint stays in place. Check the chat for that article. In **Set the Telegram chat and first sync**, enter the notification key from the run in **Resolve Key**. Set **Resolve As** to `confirmed` if you found the message or `absent` only after confirming it was never sent. Run again in the same State scope and clear those fields afterward.

<details>
<summary>In n8n</summary>

Set the same chat ID and optional first date in **Set the Telegram chat and first sync**. In **Read the next Reader document page**, bind Header Auth with **Name** set to `Authorization` and **Value** set to `Token YOUR_READWISE_TOKEN`. In **Send the selected article to Telegram**, bind the Telegram credential.

Create a dedicated Data Table with text columns `request_key` and `status` and a number column `stamp`. Select that table in **Read the sync checkpoint**, **Check the article notification ledger**, **Reserve the article notification**, **Record the confirmed message** and **Advance the Reader checkpoint**. Use regular self-hosted mode with one production execution slot and avoid overlapping manual runs. [n8n concurrency control](https://docs.n8n.io/hosting/scaling/concurrency-control/)

If Telegram gives an unconfirmed receipt, inspect the chat and the row with status `pending`. Change it to `confirmed` only if you found the message. Delete it only after confirming the message was absent. The workflow can then resume. You can remove confirmed message rows once the cursor row's stamp is at or beyond their stamps. Keep the cursor row.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Send Readwise Reader articles to Telegram](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Telegram/0158_Telegram_Functionitem_Create_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
