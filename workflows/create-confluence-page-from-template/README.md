# Create a Confluence Page from a Template

Fill a Confluence space template with webhook values and create a page beneath a configured parent.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/create-confluence-page-from-template/) [![n8n JSON](../../assets/n8n-json.svg)](templates/create-confluence-page-from-template.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set the template and page destination**, enter the Confluence Cloud ID, space template ID, target space key, and parent page ID. The account must be able to read the template, space, and parent and create pages in the space. Give the scoped token read:template:confluence, read:content-details:confluence, read:space:confluence, read:page:confluence, and write:page:confluence permissions. [Atlassian token setup](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/)
2. Bind CONFLUENCE_ACCOUNT_EMAIL and CONFLUENCE_SCOPED_API_TOKEN in all four HTTP requests. Configure bearer authentication on **Receive Confluence page values** with a separate secret Variable. Test that requests without that secret are rejected. Set enabled to true after these settings are in place, then publish.
3. POST a JSON object to the webhook with the bearer token. Template names and Storage text can use placeholders such as **$body.customer.name$** or **$query.region$**.

## Behavior

The webhook acknowledges an authorized request immediately. Check the run for the confirmed page ID. The workflow looks up the numeric ID for the configured space key and verifies that the parent belongs to that space before creating a published page there. The page title starts with the current UTC minute in yyyy-MM-dd-HH-mm format. Unset or non-scalar placeholders stay in the template. Storage substitutions are text and must appear outside XML attributes, comments, and CDATA.

Include a unique **Idempotency-Key** header for each logical page request and reuse that key when retrying the same request. The workflow reserves the key before posting to Confluence. If a response is unclear, inspect the target space and parent. Leave the old key reserved. Submit a new key only after confirming that the page does not exist. Without the header, each authorized request is a new create attempt.

<details>
<summary>In n8n</summary>

Configure the same Confluence IDs in **Set the template and page destination**. Set a Header Auth credential for Authorization containing the expected Bearer header in the Webhook node. Select the same HTTP Basic Auth credential with the Atlassian email and scoped API token in the four HTTP Request nodes. Set enabled to true after verifying authentication.

For keyed requests, create a dedicated Data Table with text columns request_key, status, and page_id. Select it in **Look up the request key**, **Reserve the request key**, and **Record the confirmed page ID**. Use a single production execution slot to serialize lookup and reservation. Leave a pending row in place until the result is known. Mark it created if you find the page. Use a new request key only after confirming the target page is absent.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Create Atlassian Confluence page from template](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/0559_HTTP_Webhook_Create_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
