# Download Google Slides Thumbnails

Download a PNG thumbnail for every slide in one Google Slides presentation.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/download-google-slides-thumbnails/) [![n8n JSON](../../assets/n8n-json.svg)](templates/download-google-slides-thumbnails.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

Connect Google Slides in **List every slide** and **Get the slide thumbnail** using the same account. In the Run panel, enter the presentation ID from the address between `/presentation/d/` and the next slash. [Google Slides thumbnail API](https://developers.google.com/workspace/slides/api/reference/rest/v1/presentations.pages/getThumbnail)

## Behavior

The workflow reads the slide IDs in presentation order and downloads one PNG for each slide. Each returned item includes its page object ID, dimensions and a downloadable file named after that ID. An empty presentation returns an empty list. If Google fails to return an image, or the file dimensions do not match, the run stops before returning the full set.

The workflow uses Google's temporary thumbnail URL immediately, without sending your Google Slides access token to the download host. The results contain stored PNG files. Google's temporary URLs grant access as the requesting account, so treat them as private. Thumbnail downloads count toward the deployment's file storage limits. If an image needs a new filename, the workflow stores a named copy for the results.

<details>
<summary>In n8n</summary>

In **Set presentation ID**, enter the presentation ID and attach a Google Slides OAuth2 credential to **List every slide** and **Get the slide thumbnail**. Run manually. Download each PNG from the **Binary** tab of **Verify the downloaded PNGs**. Each item has its own page object ID and the PNG in the `data` binary field. An empty presentation produces no file items.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use the same presentation ID for listing pages and generating thumbnails. Retain page IDs alongside the downloaded PNGs and check the image dimensions.

Adapted from [Download thumbnails for all Google Slides pages](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Manual/0016_Manual_Googleslides_Automate_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). [Original n8n workflow by Harshil Agrawal](https://n8n.io/workflows/1035-get-all-the-slides-from-a-presentation-and-get-thumbnails-of-pages/).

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
