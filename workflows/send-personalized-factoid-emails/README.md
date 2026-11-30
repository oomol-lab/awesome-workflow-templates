# Send Personalized Factoid Emails

Manage subscribers and send illustrated facts about their chosen topics.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/send-personalized-factoid-emails.n8n.json)
<!-- template-actions:end -->

## Setup

1. Create an Airtable table with **Email** (email), **Topic** (text), **Status** (single select with `active` and `inactive`), **Interval** (single select with `daily`, `weekly`, and `surprise`), **Start Day** (single select with `Mon` through `Sun`), and **Last Sent** (date and time). Keep one record per email address so the subscribe form can update that record.
2. Import the workflow. Set the Airtable base, table, and credential in **Create Subscriber**, **Update Subscriber**, **Search daily**, **Search weekly**, **Search surprise**, and **Log Last Sent**. Connect Gmail in **confirmation email1** and **Send Message**, Groq in **Groq Chat Model**, and OpenAI in **Generate Image**. The OpenAI project needs access to `gpt-image-2.5-flare`. **Resize Image** needs GraphicsMagick available to the n8n worker.
3. Activate the workflow and copy the production URLs from **Subscribe Form** and **Unsubscribe Form**. In **Set Email Vars**, replace the placeholder `https://YOUR_N8N_HOST/form/factoid-unsubscribe` with the full production unsubscribe URL. Keep the `?ID=` expression, which fills the form with the subscriber’s Airtable record ID.
4. Provide the subscribe form to recipients who have opted in. Restrict access to the forms to your intended audience. Treat personalized unsubscribe links as private. **Execution Data** adds the subscriber email to execution metadata on [supported n8n plans](https://docs.n8n.io/build/understand-workflows/understand-executions/customize-executions-data/). Disable that node if you want to omit this metadata or your plan lacks the feature.

## Behavior

The subscribe form saves or updates the subscriber’s topic and frequency by email address, and Gmail sends a confirmation to that address. The unsubscribe form marks the selected Airtable record inactive.

At 09:00 UTC each day, **Schedule Trigger** selects active daily subscribers, weekly subscribers whose last send was at least seven days ago or is blank, and a random one-in-ten sample of active surprise subscribers. **Execute Workflow** runs the delivery branch of this same workflow once per selected subscriber and waits for each result.

The delivery branch uses Groq with a Wikipedia tool and per-email memory to generate a fact about the subscriber’s topic. It generates an illustration with OpenAI, resizes it to a maximum area of 480 × 360 pixels while keeping its aspect ratio, and attaches it to the email. **Log Last Sent** updates the same Airtable record after Gmail accepts the send. If a send fails or its result is uncertain, check Gmail and the subscriber record before retrying. Execution history can contain subscriber information.

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

- Normalize the surprise option, use the real send time, and remove the copied recipient and Airtable identifiers.
- Use GPT Image 2.5 Flare for the illustration and decode the returned PNG for the existing resize and attachment steps. [OpenAI model deprecations](https://developers.openai.com/api/docs/deprecations)

Adapted from [Learn something every day](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/0658_Code_Schedule_Create_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). The source export does not identify a separate template author or license.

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
