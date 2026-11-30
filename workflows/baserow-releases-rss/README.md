# Baserow Releases RSS

Serve an RSS feed for the public Baserow release listing at a webhook URL.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/baserow-releases-rss.n8n.json)
<!-- template-actions:end -->

## Setup

Import the workflow and activate it. Copy the production GET URL from **Receive RSS request** into your feed reader. You can also run **Preview manually** and inspect the XML in **Build the RSS response**. [Baserow release listing](https://baserow.io/blog/category/release)

## Behavior

Each request fetches the first page of the public release listing. The RSS feed includes each release’s title, link, description and published date. Dates use midnight UTC for the listed calendar day. The feed leaves out duplicate links and retains the listing’s order.

A failed fetch or a page missing the release links, titles or dates returns HTTP 502. If Baserow changes its page layout, update the selectors in **Extract release cards** and **Extract release fields**.

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Read Baserow’s current release-card markup. Escape the article text for XML, use RSS date format, and serve the feed as application/xml on the original webhook path.

Adapted from [Baserow releases as RSS](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Datetime/0159_Datetime_Functionitem_Create_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
