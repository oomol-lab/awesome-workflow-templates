# Approve and Publish Social Drafts

Review a Google Drive draft by email before publishing to X, Instagram, Facebook, or LinkedIn.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/approve-and-publish-social-drafts/) [![n8n JSON](../../assets/n8n-json.svg)](templates/approve-and-publish-social-drafts.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set reviewer and destinations**, enter the Drive folder used by [Draft Social Content to Google Drive](../draft-social-content-to-drive/) and the reviewer’s email address. Bind the Google Drive connection to both Drive nodes, and bind Gmail to **Email the approval request**. Restrict editing and upload access to trusted writers and restrict caller access to the workflow.
2. Fill the destinations you use. For X, enter the handle of the account bound to **Publish the approved text to X** with permission to create posts. For Instagram, enter the professional account ID linked to the authorized Facebook Page and grant Instagram content publishing access. For Facebook, enter the Page ID and grant pages_manage_posts. Bind SOCIAL_INSTAGRAM_ACCESS_TOKEN in the Instagram publish node and SOCIAL_FACEBOOK_ACCESS_TOKEN in the Facebook photo node. Use the Page access token authorized for each destination. For LinkedIn, enter the organization ID and bind SOCIAL_LINKEDIN_ACCESS_TOKEN in the LinkedIn image initialization, image upload, and post nodes. Use a token with w_organization_social and a Page role that can post on behalf of the organization.
3. For Instagram PNG drafts, set the cloud field to a [Cloudinary cloud configured to fetch images only from i.ibb.co](https://cloudinary.com/documentation/fetch_remote_images). The reviewer sees the derived public JPEG. Existing JPEG drafts use the original link.
4. Publish the workflow. Map the draft workflow’s response field to draft_id when calling this workflow. Keep the approval URL and review code in the reviewer’s mailbox.

## Behavior

The reviewer receives the exact text, destination, and image link when the selected platform will receive an image. X receives the text. Instagram publishes the JPEG with its caption. Facebook publishes the photo with the post and call to action. LinkedIn publishes the image to the configured organization with the post, call to action, and hashtags.

Enter the email’s code in **Comment** on the approval page and approve within 45 minutes. The page may remain accessible after this deadline. Rejected and late decisions leave the draft unpublished. A successful result includes the draft ID, platform, and the provider’s post or photo ID. This approval workflow supports X, Instagram, Facebook, and LinkedIn.

If a publish request has an unclear result, check the destination before requesting another approval. A new approved call can publish a new copy. The input image must be PNG or JPEG up to 4 MiB. Instagram sometimes accepts a container before its image is ready. If the container is still processing at the status check, the workflow stops and reports the failure.

<details>
<summary>In n8n</summary>

Set the folder, reviewer, Cloudinary cloud and destinations in **Set reviewer and destinations**. Select the Google Drive and Gmail OAuth credentials. Bind the X OAuth2 credential to the X request. Bind HTTP Header Auth credentials with an Authorization header carrying the corresponding Bearer token to the Meta and LinkedIn requests, including the LinkedIn image upload.

Call the workflow with **Execute Sub-workflow** and wait for completion to receive the receipt. Configure the public HTTPS webhook base URL so the reviewer can open the Gmail review form. Open the image URL in the review email when present. In the review form, select **Approve** or **Reject** and submit the review code within 45 minutes. Set NODE_FUNCTION_ALLOW_BUILTIN=crypto in the task runner for the review code and image digest.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Automated Social Media Content Publishing Factory](https://github.com/Zie619/n8n-workflows/blob/84c802cb50fe178fbbe9ec4896429c54b6905d6e/workflows/0KZs18Ti2KXKoLIr_%E2%9C%A8%F0%9F%A9%B7Automated_Social_Media_Content_Publishing_Factory_%2B_System_Prompt_Composition.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Joseph LePage (original workflow) / Zie619 (collection).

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

The chat entry point becomes a callable approval workflow. The email shows the proposed content exactly as submitted for review.

</details>
