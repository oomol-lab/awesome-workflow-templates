# Email a Podcast Digest with Wikipedia

Summarize a supplied podcast transcript, research its topics in Wikipedia and send one HTML digest with discussion questions.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/email-podcast-digest-with-wikipedia/) [![n8n JSON](../../assets/n8n-json.svg)](templates/email-podcast-digest-with-wikipedia.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Connect OpenAI in **Refine the running episode summary**, **Extract topics and questions** and **Find and explain this topic**. Connect the Gmail account that will send the digest.
2. Run the workflow manually. Enter the plain-text transcript, one Gmail recipient address and a contact email for the Wikimedia User-Agent. Use a transcript you are authorized to process and a contact address you can disclose to Wikimedia. [Wikimedia User-Agent Policy](https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy/en)

## Behavior

The workflow divides the transcript into ordered chunks of up to 6,000 characters and keeps up to 1,000 characters of overlap at split boundaries. Each new chunk refines the preceding summary. From the final summary, the workflow extracts discussion topics and questions in order.

Each topic label is sent to English Wikipedia. When a matching article supports an explanation, the digest includes the explanation and an article link. A topic without a usable source stays in the digest with an explicit note. A failed provider read stops delivery. The transcript and summary are sent to OpenAI for processing. Wikipedia receives only the topic labels and identifying User-Agent.

Each manual run sends one HTML email with the episode summary, topics and questions to the configured address. If Gmail’s response is unconfirmed, check Sent Mail before rerunning. The transcript limit is 120,000 characters and 40 chunks. The digest handles up to eight topics and eight questions.

<details>
<summary>In n8n</summary>

In **Enter the transcript and destination**, replace the transcript, recipient and Wikimedia contact placeholders. Use an HTTP Header Auth credential for the two OpenAI HTTP Request steps plus **Extract topics and questions**, with header name `Authorization` and value `Bearer YOUR_OPENAI_API_KEY`. Connect Gmail in **Send the digest to the configured address**. Execute the workflow manually. If Gmail raises an error, check Sent Mail before another execution.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [AI: summarize podcast episode and enhance using Wikipedia](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/1286_Code_Manual_Automation_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: n8n Team (original workflow); Zie619 (collection).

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

The [original n8n gallery workflow](https://n8n.io/workflows/1956-ai-summarize-podcast-episode-and-enhance-using-wikipedia/) credits the n8n Team.

</details>
