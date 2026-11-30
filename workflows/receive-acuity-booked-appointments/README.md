# Receive New Acuity Appointments

Verify Acuity Scheduling callbacks for new bookings and return the matching appointment details in n8n.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/receive-acuity-booked-appointments.n8n.json)
<!-- template-actions:end -->

## Setup

1. In **Read the booked appointment**, select an HTTP Basic Auth credential. Use your Acuity user ID and API key. Set ACUITY_SIGNING_API_KEY on a self-hosted n8n instance with trusted workflow editors. Set N8N_BLOCK_ENV_ACCESS_IN_NODE=false so the signature node can read the variable. For a dynamic subscription, use the API key of the account that registers it. For a static subscription, use the main admin’s API key. [Acuity webhook signatures](https://developers.acuityscheduling.com/docs/webhooks#verifying-webhook-requests)
2. Activate the workflow and copy the production HTTPS URL from **Receive the Acuity form callback**. Use it for the Acuity integration’s scheduled callback, or register it through **Create Webhook** with event **appointment.scheduled** and that URL as the target. To stop notifications, remove that URL in the Acuity integration, or delete the corresponding dynamic subscription using the ID returned at registration. [Acuity webhook API](https://developers.acuityscheduling.com/reference/post-webhooks)
3. Book a test appointment. Inspect the output of **Return the matching appointment** for the appointment record, including its ID and calendar ID.

## Behavior

The workflow checks the signature over the original form body and accepts only the scheduled event. It acknowledges a valid callback before resolving the reported appointment by ID. Acuity can redeliver a valid callback. A failed lookup stops the execution. This template ends at the appointment record and leaves subsequent steps to you.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Acuity Scheduling Trigger](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Acuityscheduling/1002_Acuityscheduling_Automate_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

The source’s appointment lookup is preserved behind an explicit signature check. Configure the subscription in Acuity for this version.

</details>
