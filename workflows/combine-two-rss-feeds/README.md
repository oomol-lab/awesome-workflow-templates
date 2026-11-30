# Combine Two RSS Feeds

Read two RSS or Atom feeds in order and return their items in one array.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/combine-two-rss-feeds.n8n.json)
<!-- template-actions:end -->

## Setup

1. Edit the two HTTP or HTTPS feed URLs in **Choose two feed URLs**. The defaults are the original n8n feeds on Medium and DEV Community. Use sources you trust and that your n8n instance can reach.
2. Run the workflow manually and open **Combine the feed items**. Its `allData` array is ready to pass to another node.

## Behavior

The workflow reads the URLs in their configured order. Each feed’s items stay in their original order with the fields returned by n8n’s RSS Read node. Both RSS and Atom are supported. A valid empty feed contributes no items, and two empty feeds return an empty array. If a feed cannot be fetched or parsed, the run fails before returning a combined result.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Read and combine two RSS feeds](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Manual/0073_Manual_Rssfeedread_Automate_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

The RSS Read node reads both input URLs sequentially. This replaces the source loop, which could stop before its final aggregation when a feed returned no items.

</details>
