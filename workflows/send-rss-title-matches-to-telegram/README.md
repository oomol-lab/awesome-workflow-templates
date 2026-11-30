# Send Matching RSS Posts to Telegram

Check a feed hourly and send new matching titles and links to the chosen Telegram chat.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/send-rss-title-matches-to-telegram.n8n.json)
<!-- template-actions:end -->

## Setup

1. In **Set feed, chat and title filter**, enter your RSS or Atom URL and numeric Telegram chat ID. Set the case-sensitive title substring and message prefix. A blank substring matches every title. The initial cutoff defaults to midnight UTC on June 1, 2021. Set a more recent cutoff if you only want future entries.
2. In **Send the title and link**, connect a Telegram bot that can send messages in the selected chat. [Telegram Bot API](https://core.telegram.org/bots/api#sendmessage)
3. Create a project Data Table with the string columns `stream`, `cursor` and `pending`. Add one row with `stream` set to `primary` and both other fields set to `{}`. Select this same table in **Read the saved checkpoint**, **Reserve the chosen notice** and **Save the confirmed checkpoint**. Use a fresh table for a different feed or chat. [n8n Data Table](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.datatable/)
4. Activate the workflow. The schedule runs once an hour in Asia/Taipei.

## Behavior

The workflow checks the feed's publication dates and the title filter. It sends matching entries after the initial cutoff from oldest to newest. Each message contains the title and link of the same entry. A confirmed send advances the saved checkpoint. Distinct links at the same checkpoint time can still be sent once each. Entries older than that checkpoint are skipped.

If a send fails or its receipt cannot be verified, the pending row prevents another attempt or a later send. Deactivate the workflow and inspect that item in the selected chat. If you confirm delivery, put the `nextCursor` JSON object from the pending cell into `cursor`. If you confirm it never delivered, leave `cursor` as-is. Set `pending` back to `{}` only after that check. Reactivate the schedule to resume instead of retrying the failed execution. An empty feed or a feed without eligible entries sends nothing.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [RSS to Telegram](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Noop/0748_Noop_Telegram_Automation_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
