# Render an OpenAI Image from a URL

Send a prompt in an authenticated browser URL and display the generated PNG in that tab.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/render-openai-image-from-url.n8n.json)
<!-- template-actions:end -->

## Setup

1. Import the workflow in n8n. In **Receive the image prompt**, add a Basic Auth credential with a strong password. Use HTTPS for the production webhook.
2. In **Generate the PNG**, select an OpenAI credential with access to `gpt-image-2.5-flare`. [Image generation API](https://developers.openai.com/api/reference/resources/images/methods/generate)
3. Activate the workflow. Open its production webhook URL in a browser and append `?input=` followed by a URL-encoded prompt, such as `?input=A%20red%20paper%20boat`. Sign in when the browser prompts you.

## Behavior

Each accepted GET sends one prompt to OpenAI. The browser displays the 1024 × 1024 PNG in the same tab as soon as the response arrives. The prompt can contain up to 4,000 characters and may appear in browser history or server access logs.

The workflow returns a JSON error for invalid input or an unconfirmed image. It does not retry failed generation requests. Keep the webhook connection open during OpenAI's request timeout of 75 seconds. Reloading the URL requests another image.

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use GPT Image 2.5 Flare in place of the retired DALL·E 3 default. Preserve the one-step GET and inline PNG display. Require Basic Auth and validate the returned PNG before sending it to the browser. [OpenAI model deprecations](https://developers.openai.com/api/docs/deprecations)

Adapted from [Generate and display an image with an n8n webhook](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Respondtowebhook/1387_Respondtowebhook_Stickynote_Automation_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
