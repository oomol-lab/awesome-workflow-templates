# Draft Social Content to Google Drive

Call this workflow to research a brief, draft for a selected social platform, and save the text and image for review.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/draft-social-content-to-drive/) [![n8n JSON](../../assets/n8n-json.svg)](templates/draft-social-content-to-drive.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set documents and destination**, set two Google Docs IDs, your Drive folder ID, and a review email address. Connect Google Docs to the two documents and select your Drive and Gmail connections. Use a folder that your reviewers can access.
2. In the prompt document, use one section each named `<system>`, `<rules>` and `<route>`, where `route` is an actual supported platform key. In the schema document, use `<root>`, `<common>`, and one section per supported route. Put a JSON Schema object inside each schema section. Define `root.name` and `common.image_suggestion` as strings. For example, `<linkedin>{"type":"object","properties":{"post":{"type":"string"}}}</linkedin>`. The workflow supports objects, arrays, strings, numbers, integers, booleans and scalar enums. It requires every declared property in the generated draft. [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs?api-mode=responses)
3. Connect SerpAPI, OpenAI and ImgBB. Bind the `POLLINATIONS_SECRET_KEY` variable in **Generate the Pollinations image**. ImgBB stores a public copy of each generated image. Set `allowPublicImgBB` only if those images may be public. [Pollinations API](https://gen.pollinations.ai/docs) · [ImgBB API](https://api.imgbb.com/)
4. Publish **Draft Social Content to Google Drive**. In the caller, add **Call Workflow**, select **Draft Social Content to Google Drive**, and map `user_prompt` and `route`. Refresh the caller’s interface after changes. Supported routes are `xtwitter`, `instagram`, `facebook`, `linkedin`, `threads`, `youtube_short`.

## Behavior

Each call reads the selected prompt and schema sections, uses general-web results for context, and generates one structured draft and one image. The original JPEG or PNG, up to 4 MiB, goes into Drive and ImgBB. The Drive metadata JSON contains `route`, `social_content`, `social_image`, and `google_drive_image`. Gmail sends the selected reviewer an HTML summary and links to the matching Drive files. The caller receives the metadata file ID in `response` after Gmail accepts the message.

If a write or send is unconfirmed, check the Drive folder, ImgBB and Gmail before calling again. Each call can create new files. This workflow prepares drafts for review. The optional image diagnostics are available in the workflow run status.

<details>
<summary>In n8n</summary>

Import the workflow and select it in an **Execute Sub-workflow** node. Use **Run once for each item** and wait for completion. Set the IDs, reviewer, and public upload setting in **Set documents and destination**. Attach Google Docs, Drive and Gmail OAuth credentials and an OpenAI API credential. Add a SerpAPI Query Auth credential named `api_key`, a Pollinations Bearer Auth credential, and an ImgBB Query Auth credential named `key` where prompted.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Automated social media content publishing factory and system prompt composition](https://github.com/Zie619/n8n-workflows/blob/84c802cb50fe178fbbe9ec4896429c54b6905d6e/workflows/0KZs18Ti2KXKoLIr_%E2%9C%A8%F0%9F%A9%B7Automated_Social_Media_Content_Publishing_Factory_%2B_System_Prompt_Composition.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Joseph LePage (original workflow) / Zie619 (collection).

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

[Original workflow by Joseph LePage](https://n8n.io/workflows/3135-automated-social-media-content-publishing-factory-system-prompt-composition/).

## Changes to the source

This template covers the callable draft component. It uses the current authenticated Pollinations API and a configured Gmail review recipient. The Drive JSON preserves ImgBB image links. The workflow leaves out the account’s deletion URL. Telegram was optional in the source.

</details>
