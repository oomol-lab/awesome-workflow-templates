# Email Voice Reminders for Calendar Appointments

Send each upcoming Google Calendar appointment’s first attendee a personalized Gmail reminder with an MP3.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/email-voice-reminders-for-calendar-appointments/) [![n8n JSON](../../assets/n8n-json.svg)](templates/email-voice-reminders-for-calendar-appointments.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set calendar and sender**, set the calendar ID and the sender and business names the audio should use. Leave the calendar ID as `primary` to use the connected account’s primary calendar. Put the appointment name in the event title and the property address in its location. The first listed attendee must be the intended recipient.
2. Connect Google Calendar in **Read the next two appointments**, OpenAI in **Draft the structured reminder**, ElevenLabs in **Synthesize the reminder with ElevenLabs**, and the sending Gmail account in **Email the first attendee**.
3. Run the workflow manually with test appointments before publishing its daily schedule. The default schedule is midnight UTC.

## Behavior

Each run reads up to two Google Calendar events in the next 48 hours, ordered by start time, including recurring instances. It keeps confirmed, timed appointments with a future start and complete details. It skips events whose first attendee is missing, has declined or is a resource. The workflow reads the first attendee’s email address without sending it to the model.

The model drafts a short subject and script. The workflow inserts the selected appointment’s date, time and address into the script, then uses ElevenLabs George to generate an MP3 with a filename based on the subject. Gmail sends the file to the original first attendee and identifies the voice as AI-generated. The attachment may be up to 2 MiB.

Each run processes its own calendar window. Overlapping runs can remind the same attendee again. If sending fails or its result is unclear, check Gmail’s Sent folder before rerunning. Use a calendar and appointments you have permission to share with the connected services.

<details>
<summary>In n8n</summary>

Set the same calendar and sender settings. Bind the Google Calendar OAuth credential in **Read the next two appointments**, the OpenAI API credential in **Draft the structured reminder**, a Header Auth credential named `xi-api-key` in **Synthesize the reminder with ElevenLabs**, and the Gmail OAuth credential in **Email the first attendee**. The Gmail node uses your configured sender display name. Run manually or activate the daily midnight UTC schedule.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Send voice reminders for Google Calendar appointments](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/0787_Code_GoogleCalendar_Create_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
