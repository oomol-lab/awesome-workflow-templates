# Classify Telegram Text and Voice, and Describe Photos

Label text and voice notes as tasks or other messages, describe photos, and reply to the authorized sender in Telegram.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/classify-telegram-text-voice-and-photos/) [![n8n JSON](../../assets/n8n-json.svg)](templates/classify-telegram-text-voice-and-photos.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set allowed user and chat pairs**, enter each allowed pair as `USER_ID:CHAT_ID` using numeric Telegram IDs. Leave the list empty to disable replies.
2. Connect the same bot in **Receive a Telegram message**, **Check the connected Telegram bot**, **Look up the selected file**, and **Reply to the original message**. Give the file-lookup node Provider API access. Bind that bot's token as the secret variable `TELEGRAM_MEDIA_BOT_TOKEN` in **Download and verify the file**. Telegram supports one active webhook per bot.
3. Connect OpenAI in **Classify the text or transcript** and **Describe the photo**. Bind the secret variable `OPENAI_TRANSCRIPTION_KEY` in **Transcribe the voice note**. Publish and enable the workflow.

## Behavior

Text and transcripts receive a **Task message** or **Other message** label and their original content. A Telegram photo receives a short description. The workflow uses the last available size variant. Authorized unsupported messages receive a short error. Other users and chats are ignored.

The workflow replies to the original message in its chat. Voice notes in Ogg, MP3, or M4A and JPEG or PNG photos may be up to 1 MiB. The model receives up to 4,000 characters of text or transcript. Long replies are shortened to fit Telegram’s limit. OpenAI receives the selected text or media, so configure this workflow only for people and chats authorized to share that content.

One Telegram update reserves one reply. An uncertain send stays pending. Check the chat before attempting recovery.

<details>
<summary>In n8n</summary>

Set the same allowed pairs in **Set allowed user and chat pairs**. Use one Telegram bot credential in **Receive a Telegram message**, **Download and verify the file**, and **Reply to the original message**, and use OpenAI API credentials for the transcription, classification, and description nodes.

Use a public HTTPS webhook URL. Create a dedicated Data Table with text columns `update_key`, `status`, and `message_id`. Select it in **Is this reply new?**, **Reserve this message reply**, and **Record the confirmed reply**. On a self-hosted regular-mode instance, set `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` so reservations cannot overlap. Activate the workflow.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Telegram Messaging Agent for Text, Audio and Images](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/Telegram/%F0%9F%A4%96%20Telegram%20Messaging%20Agent%20for%20Text_Audio_Images.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). This adaptation uses native webhook registration, stable ID pairs, and per-message media and reply validation. See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

</details>
