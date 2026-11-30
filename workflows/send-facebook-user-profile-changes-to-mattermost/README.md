# Send Facebook User Profile Changes to Mattermost

Send configured Facebook User profile changes and their associated page IDs to one Mattermost channel.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/send-facebook-user-profile-changes-to-mattermost.n8n.json)
<!-- template-actions:end -->

## Setup

1. In **Verify the delivery and select user changes**, enter your Mattermost channel ID and the supported fields you will subscribe to. Choose any approved subset of `books`, `hometown`, `likes`, `location`, `music` and `television`. The template defaults to `hometown` and `location`. Bind a Mattermost API credential in **Post this user change to Mattermost**. Use a channel whose members are allowed to see these app-scoped user updates.
2. Choose a strong Meta verify token and put its lowercase SHA-256 digest in **Check the Meta verification request**. Enter your Meta App Secret privately in the **Secret** field of **Sign the original request with the Meta App Secret**. Use an External Secrets expression if available. Keep configured exports private.
3. Create a dedicated n8n Data Table with text columns `request_key`, `status`, and `receipt`. Select it in **Look up the notification attempt**, **Reserve the Mattermost notice** and **Record the Mattermost outcome**. Use regular self-hosted mode with one production execution slot and avoid overlapping manual runs. [n8n concurrency control](https://docs.n8n.io/hosting/scaling/concurrency-control/)
4. Activate the workflow. In your Meta app's Webhooks settings, select the **User** object, use the production HTTPS URL from **Receive Meta verification and event requests** as the callback, and enter the original verify token. Subscribe to the matching fields with **Include Values** enabled. Meta must authorize your app to receive these User fields. [Meta webhook verification and delivery](https://developers.facebook.com/docs/graph-api/webhooks/getting-started/) · [Meta User fields](https://developers.facebook.com/docs/graph-api/webhooks/reference/user/)

## Behavior

GET verifies the token and returns the exact challenge text. POST verifies the HMAC-SHA256 signature over the original bytes and acknowledges valid deliveries before posting. Each eligible change uses its own user ID, field and page ID, including when an event delivers multiple entries. Other fields and changes without a usable page ID are skipped.

The ledger remembers each combination of destination channel, user ID, entry timestamp, field, page ID and verb. An exact repeat skips sending. A delivery with a changed entry timestamp can produce another notice. Mattermost must return the expected post ID, channel and message for the ledger to mark it confirmed. Before recovering an unconfirmed notice, check the channel for the post. Keep execution data saving off, and restrict access to webhook and proxy logs.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Facebook User profile changes in Mattermost](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Facebook/0123_Facebook_Mattermost_Update_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
