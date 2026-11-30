# Classify Gmail PDFs and Save to Drive

Classify incoming PDF attachments and save matching originals to Google Drive.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/classify-gmail-pdfs-and-save-to-drive/) [![n8n JSON](../../assets/n8n-json.svg)](templates/classify-gmail-pdfs-and-save-to-drive.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

Connect Gmail, Encodian, Gemini and Google Drive. Set the destination folder ID in **Choose the next attachment** and the document type in **Prepare PDF classification**. Configure Gmail file transit and set the HTTP capability host in **Verify complete attachment** to your transit hostname. Enable persistent State.

## Behavior

The workflow checks Gmail every minute, examines each PDF attachment separately and uploads the original file when its extracted text matches the configured document type. Non-PDF attachments are skipped. PDF text must be extractable. Scanned PDFs need OCR. Gemini classification can be wrong. Encodian receives PDF bytes, and Gemini receives the extracted text and filename. Restrict access to transit URLs, email data and execution history.

Open Flow processes at most 50 messages per poll and requires attachment bytes to fit its 1 MiB fetch and execution limits. An empty or failed text extraction or text longer than 15,800 characters stops the run. Earlier matching files may already have been uploaded.

If an upload is uncertain, inspect Drive before retrying. Enter `gmail-pdf:<message ID>:<attachment index>` and `confirmed` or `absent` in **Reserve matching PDF upload**, run **Retry a Gmail message** with the original message ID, and clear the recovery fields. Avoid overlapping runs because checkpoints are not atomic locks.

<details>
<summary>In n8n</summary>

Connect Gmail on **On email received** and **Retrieve resumed email**, Gemini on **Gemini chat model**, and Google Drive on **Upload matching PDF**. Set the destination folder on the upload node and the document type in **Configure PDF matching**. Select the same Data Table with string columns `item_key` and `status` on **Load upload state**, **Reserve PDF upload** and **Confirm PDF upload**.

The Gmail trigger downloads the attachments, the built-in PDF extractor reads their text, and Gemini classifies each attachment. Non-PDFs and text over 15,800 characters are skipped. An empty or failed extraction stops the run. A positive match uploads the original attachment bytes to the configured Drive folder.

For an uncertain upload, check Drive for that attachment. Set its pending row to `done` if the upload succeeded, or delete the pending row after confirming the file is absent. If you need to reprocess the message, enable **Resume email** with a Header Auth credential and POST `{"messageId":"<original Gmail message ID>"}` to its production URL. Keep reprocessing and polling from overlapping for the same message.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

The source credits [David Sha](https://davidsha.me).

Adapted from [Send specific PDF attachments from Gmail to Google Drive using OpenAI](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/1656_Code_Readpdf_Send_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: David Sha / Zie619.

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
