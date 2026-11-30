# Sync Syncro Ticket Status to Clockify Projects

Archive matching Clockify projects when a Syncro ticket is resolved and restore them when it reopens.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/sync-syncro-ticket-status-to-clockify/) [![n8n JSON](../../assets/n8n-json.svg)](templates/sync-syncro-ticket-status-to-clockify.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Apply the ticket status**, enter the ID of the Clockify workspace. Set the secret Variable **CLOCKIFY_API_KEY** with a key that can read and update its projects. [Clockify Project API](https://docs.clockify.me/)
2. Publish and enable the workflow. In Syncro's Notification Center, open a Notification Set for ticket status changes and enter the workflow's private production URL as its webhook destination. Keep that URL private. The workflow expects the source notification's JSON body with `attributes.status`, `attributes.number`, `attributes.customer_business_then_name` and `attributes.id`. [Syncro Notification Sets](https://docs.syncrosecure.com/create-notification-sets)

## Behavior

A status of `Resolved` archives currently active matches. Any other status restores archived matches. Clockify uses a contains search for `Ticket {number} - {customer} [{id}]`. Each matching project is updated by its own ID. Both branches also set `isPublic: true`, as in the original workflow, which makes the updated project public within the workspace.

The webhook waits for the result and returns the updated projects as a JSON array. No matches returns `[]`. A failed or incomplete search stops before writing. If Clockify fails to confirm an update, the response reports confirmed projects and unconfirmed IDs with HTTP 502. Some changes may already have been saved. Check those projects before replaying. The workflow reads up to 100 pages and uses the webhook's synchronous response window, so large matches may take longer than the caller waits.

<details>
<summary>In n8n</summary>

Set the workspace in **Set workspace and check ticket**. Replace the placeholder path in **Receive the Syncro ticket** with a private random path before activating the workflow, and use the production URL in the Syncro Notification Set. Add the same **Header Auth** credential to **Find matching Clockify projects** and **Update each matching project**, with the name `X-Api-Key` and your Clockify API key as the value.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

List and validate every matching page before updating. Use each returned project's own ID in both branches and verify the update receipts.

Adapted from [Syncro Status Update Clockify](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/1064_HTTP_Clockify_Update_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
