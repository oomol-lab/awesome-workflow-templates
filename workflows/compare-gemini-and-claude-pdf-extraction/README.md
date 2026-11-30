# Compare Gemini and Claude PDF Extraction

Use one Google Drive PDF and the same prompt to compare the extraction results from Gemini and Claude.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/compare-gemini-and-claude-pdf-extraction/) [![n8n JSON](../../assets/n8n-json.svg)](templates/compare-gemini-and-claude-pdf-extraction.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set the PDF and shared prompt**, enter the Drive file ID of an uploaded PDF and the instruction you want both models to follow. The default prompt asks for the VAT numbers in the document.
2. Bind a Google Drive connection in **Download the private Drive PDF** and an Anthropic connection in **Extract with Claude**. Bind your Gemini API key as the GEMINI_API_KEY Secret Variable in **Extract with Gemini**.
3. Confirm that you may share the PDF and prompt with both providers. Run the workflow and open its results.

## Behavior

The workflow downloads the file once and sends the same PDF bytes and prompt to both models. It returns separate Gemini and Claude results with each model’s name and reported token usage when available. A model failure is shown alongside the other model’s result. A failed download or invalid PDF stops the workflow before either model is called.

Use an unencrypted PDF up to 600 KiB to fit the Open Flow HTTP request limit. The default models are Gemini 3.6 Flash and Claude Sonnet 5.5. Choose other PDF-capable models in **Set the PDF and shared prompt** if your accounts require them. [Gemini document support](https://ai.google.dev/gemini-api/docs/document-processing) · [Claude PDF support](https://platform.claude.com/docs/en/build-with-claude/pdf-support)

<details>
<summary>In n8n</summary>

Set the file ID and prompt in **Set the PDF and shared prompt**. Select your Google Drive OAuth credential in **Download the private Drive PDF**, your Google Gemini API credential in **Extract with Gemini**, and your Anthropic credential in **Extract with Claude**. Use an unencrypted PDF within the providers’ inline document and your n8n instance limits. Execute the workflow manually and inspect **Pair the two model results** for both results.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Extract data from PDF with Claude or Gemini](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Extractfromfile/0694_Extractfromfile_Manual_Automation_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

The retired source model IDs were replaced with configurable defaults. The document stays private in Drive and is sent inline to the model APIs.

</details>
