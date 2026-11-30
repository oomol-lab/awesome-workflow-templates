# Download Generated PDFMonkey Documents

Verify PDFMonkey callbacks and pass the generated PDF to the next step in n8n.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/download-pdfmonkey-documents.n8n.json)
<!-- template-actions:end -->

## Setup

1. Import the workflow on a self-hosted n8n instance with trusted workflow editors. Set `NODE_FUNCTION_ALLOW_BUILTIN=crypto,url` on the Code task runner and enable Code access to instance environment variables with `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`. Keep n8n and its runner configured to limit environment access to trusted editors.
2. Activate the workflow, copy the production HTTPS URL from **Receive the PDFMonkey callback**, and add it in PDFMonkey’s Webhooks dashboard. Subscribe to `documents.generation.success` and optionally `documents.generation.failure`. Put the endpoint’s `whsec_` signing secret in the `PDFMONKEY_WEBHOOK_SECRET` environment variable where n8n can read it. [PDFMonkey webhook setup](https://pdfmonkey.io/docs/generating-documents/webhooks/)
3. Connect the next node to **Return the PDF and document ID** and consume the `pdf` binary field and `documentId` together. Generate a test PDF to exercise the connected step.

## Behavior

The workflow verifies the original callback bytes and accepts a signed timestamp within five minutes of the instance clock. It acknowledges valid deliveries before attempting the download. Failed generations and other output formats end after acknowledgement. The workflow uses the successful PDF’s exact HTTPS download URL, which PDFMonkey says expires after one hour. The callback response contains no PDF, download link, or secret. [Svix signature verification](https://docs.svix.com/receiving/verifying-payloads/how-manual) · [PDFMonkey download URLs](https://pdfmonkey.io/docs/generating-documents/download-url/)

A signed redelivery within the permitted time can download the PDF again. Use `documentId` to de-duplicate any writes you add downstream. A download failure stops the execution. Inspect that document in PDFMonkey for a fresh link when needed. Execution history is disabled by default because webhook execution data can contain signed URLs.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [React to PDFMonkey Callback](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/1976_HTTP_Stickynote_Automation_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
