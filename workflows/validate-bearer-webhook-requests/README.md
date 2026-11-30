# Validate Bearer Webhook Requests

Protect a POST webhook with a Bearer token and check that its JSON body contains the configured fields.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/validate-bearer-webhook-requests/) [![n8n JSON](../../assets/n8n-json.svg)](templates/validate-bearer-webhook-requests.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Receive the secure request**, select **Bearer** authentication and bind the secret named `SECURE_WEBHOOK_TOKEN`. Use a high-entropy token and share it only with trusted clients.
2. In **Check required JSON fields**, enter the top-level JSON keys to require. The example requires `message`. The template starts with `enabled` set to `false`. Publish with authentication configured and verify the webhook returns 401 without a token. Then set `enabled` to `true` and publish again.
3. Send POST requests to its HTTPS webhook URL with `Authorization: Bearer YOUR_TOKEN` and `Content-Type: application/json`. Try a body such as `{"message":"Hello"}`.

## Behavior

The webhook returns HTTP 200 with `{"message":"Success! Workflow completed."}` when an authenticated JSON object contains all required keys. Values can be empty or null. An authenticated object missing a required key returns HTTP 400 with a JSON error and hint. The host rejects malformed JSON before the workflow runs.

A missing or invalid token returns HTTP 401 with a Bearer challenge. The webhook excludes the token from workflow inputs. The template returns HTTP 503 while validation is disabled. The response includes only the acknowledgement or validation error.

<details>
<summary>In n8n</summary>

In **Verify the token and required fields**, enter the required keys and set `tokenSha256` to the SHA-256 hex digest of a random token with at least 32 bytes of entropy. For a locally generated token, use `openssl rand -hex 32`, then hash the token without a newline with `printf %s "$TOKEN" | openssl dgst -sha256`. Store only the digest in the node. Keep the plaintext token with the clients.

On self-hosted n8n, allow `crypto` in the Code runner via `NODE_FUNCTION_ALLOW_BUILTIN=crypto`. Activate the HTTPS webhook at `/secure-webhook`. This version preserves the JSON error and HTTP 401 for an invalid or missing token. The workflow disables saving success, error, and manual execution data because inbound headers reach the first Code node.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Secure API endpoint with bearer token authentication and field validation](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Code/0922_Code_Webhook_Create_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Audun (xqus), original workflow; Zie619 / n8n-workflows, collection.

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

[Original template by Audun](https://n8n.io/workflows/3970-secure-api-endpoint-with-bearer-token-authentication-and-field-validation/).

## Changes to the source

The missing-field branch now returns HTTP 400, as indicated by its label and JSON body. The source’s example token is replaced by deployment configuration.

</details>
