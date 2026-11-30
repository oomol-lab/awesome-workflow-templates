# Receive Accounts Added by ActiveCampaign Admins

Receive the webhook payload when an administrator adds an account in ActiveCampaign.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/receive-activecampaign-admin-accounts.n8n.json)
<!-- template-actions:end -->

## Setup

1. Import the template. Select an **ActiveCampaign API** credential on **ActiveCampaign Trigger** using the API URL and API key from your ActiveCampaign Developer settings.
2. Activate the workflow so the trigger can register the **account_add** event with **Admin** as its source. Add a test account as an administrator and inspect the execution.
3. Deactivate the workflow when you want n8n to remove the subscription.

## Behavior

The trigger passes the event fields to the execution. Use the **account[id]** and **account[name]** fields and check **initiated_from** for the reported source. The subscription filters events in ActiveCampaign. The trigger passes the callback through without independently verifying its sender. ActiveCampaign can redeliver an event. The template ends at the trigger. [ActiveCampaign event fields](https://developers.activecampaign.com/page/webhooks)

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [ActiveCampaign Trigger](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Activecampaign/0057_Activecampaign_Create_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
