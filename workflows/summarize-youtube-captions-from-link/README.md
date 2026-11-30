# Summarize YouTube Captions from a Link

Submit a YouTube link and summarize its available captions with OpenAI.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/summarize-youtube-captions-from-link/) [![n8n JSON](../../assets/n8n-json.svg)](templates/summarize-youtube-captions-from-link.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Connect the same TikHub account to **List caption tracks**, **Read the selected captions** and **Check the same caption job**. Connect OpenAI in **Summarize the captions**.
2. Use a private deployment or authenticated gateway to restrict the published form and its submission endpoint to trusted people. Process only captions you are authorized to retrieve automatically and send to OpenAI under the platform terms and the applicable rights. [TikHub terms](https://docs.tikhub.io/9453286m0) · [YouTube terms](https://www.youtube.com/static?template=terms)
3. Paste the full YouTube video URL into **Full URL** and submit. The form acknowledges receipt immediately. Open the workflow run to see the summary, video link and caption language.

## Behavior

Watch, Shorts, Live, embed and youtu.be links identify one video. The workflow uses the first usable caption track returned by TikHub and summarizes its text in the track's language. An asynchronous caption job is checked up to ten times, with three seconds between checks. If captions are unavailable or the job is still pending, the run stops with an error before asking OpenAI. The workflow accepts up to 120,000 characters of caption text. [TikHub captions API](https://docs.tikhub.io/431829301e0)

The generated summary appears in the workflow run. Anyone with access to execution data may also see the captions.

<details>
<summary>In n8n</summary>

Use the same **Header Auth** credential in **List caption tracks**, **Read the selected captions** and **Check the same caption job**. Use header name `Authorization` and value `Bearer YOUR_TIKHUB_API_KEY`. Select an OpenAI credential for **Summarize the captions**. Keep the form private, then activate the workflow and use its production form URL. Review the output of **Check the generated summary** in the saved execution.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Replace the unspecified Apify endpoint with the documented TikHub captions API. Keep the form's Full URL field, immediate acknowledgment and summary in the run. Validate the video link and caption result before sending text to OpenAI.

Adapted from [Summarize YouTube videos](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/1672_HTTP_Form_Automation_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
