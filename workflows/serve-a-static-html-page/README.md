# Serve a Static HTML Page

Open a GET webhook URL to display a fixed HTML document in a browser.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/serve-a-static-html-page/) [![n8n JSON](../../assets/n8n-json.svg)](templates/serve-a-static-html-page.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Edit the **Response body** in **Serve the HTML page** to change the page title, heading, or text. Keep HTML in this configuration.
2. Publish the workflow and open its GET webhook URL in a browser. Anyone with the URL can view the page unless you configure webhook authentication.

## Behavior

The webhook responds with HTTP 200 and `text/html; charset=UTF-8`. Every request receives the same document. Query parameters cannot change the page. The browser renders the static markup in a sandbox that blocks scripts, styles, external assets, and embedding.

<details>
<summary>In n8n</summary>

In **Set and return the HTML page**, edit the **Response Body** field. Activate the workflow and open the production GET webhook URL ending in `/my-form`. n8n serves the page in its HTML sandbox. The sample document includes a policy that blocks scripts, styles, and external assets.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Display a fixed HTML page from a GET webhook](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Respondtowebhook/0121_Respondtowebhook_Webhook_Automate_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

## Changes to the source

The page keeps the original greeting and works without the Bootstrap CDN.

</details>
