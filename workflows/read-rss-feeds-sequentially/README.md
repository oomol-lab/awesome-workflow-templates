# Read Two RSS or Atom Feeds in Order

Run manually to read two feeds in order and inspect each feed’s entries in the workflow execution.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/read-rss-feeds-sequentially.n8n.json)
<!-- template-actions:end -->

## Setup

Replace the two example URLs in **Set the two feed URLs** with the feeds you want to read. Run the workflow manually.

## Behavior

The loop reads one configured feed at a time. Open **Read the feed entries** and select its first or second run to see the corresponding feed. Each feed keeps its entry order and the fields returned by n8n’s native parser. [RSS Read node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.rssfeedread/)

A valid empty feed shows an empty bookkeeping item so the loop can continue. It has no entry fields. An unavailable feed or malformed feed XML fails the execution at that feed. The workflow ends after the loop and has no combined report or external destination.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Read RSS feed from two different sources](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Manual/1122_Manual_Rssfeedread_Automation_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). [Original n8n workflow by Deborah](https://n8n.io/workflows/687-read-rss-feed-from-two-different-sources/).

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
