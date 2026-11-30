# Download Rendered HTML as a PDF

Open a GET webhook URL to render configured HTML with CustomJS and receive the PDF in the same response.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/download-rendered-html-as-pdf/) [![n8n JSON](../../assets/n8n-json.svg)](templates/download-rendered-html-as-pdf.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set the HTML document**, replace the example with HTML you trust and are authorized to send to CustomJS. Keep the HTML in the workflow configuration.
2. Set the `CUSTOMJS_API_KEY` secret in **Render the PDF in CustomJS**. [CustomJS HTML to PDF API](https://www.customjs.space/integration/pdf-api/html-to-pdf/)
3. Publish the workflow and open its GET webhook URL. Each request uses one CustomJS conversion. Configure webhook authentication or restrict access to the URL if the document or quota is private.

## Behavior

The workflow sends the configured HTML to CustomJS and returns its PDF bytes as `document.pdf` with `Content-Type: application/pdf` in the same HTTP response. Request parameters cannot override the HTML. The workflow accepts PDFs up to 10 MiB, waits up to 60 seconds for the result, and returns an error if rendering fails.

<details>
<summary>In n8n</summary>

In **Render the PDF in CustomJS**, set the JSON body’s `input.html` to your document and select a Header Auth credential with header name `x-api-key`. Activate the workflow and send a GET to its production `download-rendered-pdf` webhook URL. The CustomJS request time limit is 45 seconds. Configure Webhook authentication to restrict access. The workflow calls CustomJS directly and uses built-in nodes.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Render configured HTML to PDF with CustomJS](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Respondtowebhook/0811_Respondtowebhook_Webhook_Automate_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
