# Transcribe Drive Audio into Notion Summaries

Turn new recordings in a private Google Drive folder into titled summary pages in Notion.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/transcribe-drive-audio-to-notion-summaries/) [![n8n JSON](../../assets/n8n-json.svg)](templates/transcribe-drive-audio-to-notion-summaries.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Select the same Google Drive connection in **Watch the Drive audio folder**, **Read the original Drive file metadata**, and **Download the private audio**. Enter the same My Drive folder ID in **Watch the Drive audio folder** and **Set the Drive folder and Notion parent**. Enable Provider API access for the metadata and download nodes.
2. Bind an OpenAI API key with GPT Transcribe access in **Transcribe the verified recording**, and select an OpenAI connection with GPT-6 Luna access in **Summarize the transcript**.
3. Share the destination Notion page with the Notion integration and enter its page ID in **Set the Drive folder and Notion parent**. Connect Notion in **Create the Notion child page**, then publish and enable the workflow.

## Behavior

The workflow checks the folder each minute for new audio. It downloads the selected file by ID using the Drive connection and sends its audio bytes to OpenAI. Accepted formats include WAV, MP3, MPEG audio, audio MP4 or M4A, FLAC, Ogg, and audio WebM. The file limit is 4 MiB.

Each recording produces a new child page with a generated title and a **Summary** section. The summary draws on the transcript. It covers relevant points, actions, follow-ups, references, and other details where supported. Explicit relative dates use the UTC processing date. Use a folder, OpenAI account, and Notion page appropriate for the people authorized to access the recordings and notes.

A Drive file ID and Notion parent identify one page creation attempt. If Notion's response is unclear, the attempt stays reserved. Check the destination page and workflow run before making another attempt. A failed recording can stop the current batch.

<details>
<summary>In n8n</summary>

1. In **Set the Drive folder and Notion parent**, enter the source folder ID and the destination Notion page ID. Bind the same Google Drive OAuth2 credential in **List all new recordings**, **Read the original Drive file metadata**, and **Download the private audio**. Bind the OpenAI API credential in **Transcribe the verified recording** and **Summarize the transcript**, and bind the Notion API credential in **Create the Notion child page**.
2. Create a dedicated Data Table with text columns `request_key`, `status`, and `receipt`. Select it in **Check for an earlier Notion write**, **Reserve the Notion page**, and **Record the confirmed Notion page**. For a self-hosted instance in regular mode, set `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` so polls cannot overlap.
3. Activate the workflow. The first run records the activation time. Later polls read newly created files with a two-minute overlap and allow up to ten listing pages per poll.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Transcribe Audio Files, Summarize with GPT-4, and Store in Notion](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/PDF_and_Document_Processing/Transcribe%20Audio%20Files%2C%20Summarize%20with%20GPT-4%2C%20and%20Store%20in%20Notion.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). This adaptation configures a current transcription and summary model and preserves the original child-page title and summary fields. See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

[Original n8n template by Pat](https://n8n.io/workflows/2178-transcribe-audio-files-summarize-with-gpt-4-and-store-in-notion/).

</details>
