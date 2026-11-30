# Telegram Daily Meeting List

Send a morning Telegram summary of today’s Google Calendar meetings and guests.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/telegram-daily-meeting-list/) [![n8n JSON](../../assets/n8n-json.svg)](templates/telegram-daily-meeting-list.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Connect Google Calendar in **Read today’s meetings**. In **Set calendar day and chat**, enter your calendar ID and the authorized Telegram chat ID or channel username. The list can include attendee email addresses, so select a chat approved to receive them.
2. Connect your Telegram bot in **Send the Telegram list**. Give the bot permission to post in the selected chat.
3. Enable the workflow. It runs daily at 06:00 in `Asia/Tehran`. If you change the timezone, set the same one in **Every morning at 6** and **Set calendar day and chat**.

## Behavior

The workflow reads the first page of up to 50 events that overlap the scheduled local day. It expands recurring meetings and uses the order returned by Google Calendar. Check the calendar read step for a next-page token if you expect more events. [Google Calendar Events API](https://developers.google.com/workspace/calendar/api/v3/reference/events/list)

The bot sends one message when that page contains meetings. Times use Persian digits and each event's timezone when supplied. All-day events are identified as such and guests are listed below their meeting. A page without events produces no message. A calendar error or an oversized message stops the workflow. If a send has an uncertain result, check the chat before repeating the run.

<details>
<summary>In n8n</summary>

Enter the calendar ID and Telegram destination in **Set calendar day and chat**. Attach a **Google Calendar OAuth2 API** credential in **Read today’s meetings** and a **Telegram API** credential in **Send the Telegram list**. The daily schedule and query window both use the workflow's timezone, which defaults to `Asia/Tehran`.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Read the complete first Calendar response, accept empty results, and format all-day or untitled meetings. Escape titles and guest email addresses for Telegram HTML.

Adapted from [Send Daily Meetings in Google Calendar to Telegram](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Schedule/1932_Schedule_Telegram_Send_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). [Original n8n workflow by Emad](https://n8n.io/workflows/2158-send-daily-meetings-in-google-calendar-to-telegram/).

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
