# Classify Land Use Images with Qdrant

Classify one image by voting on its nearest labeled neighbors in Qdrant.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/classify-land-use-images-with-qdrant/) [![n8n JSON](../../assets/n8n-json.svg)](templates/classify-land-use-images-with-qdrant.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Connect the Qdrant Cloud cluster with access to your labeled collection. In **Set the asset host and collection**, enter the collection name and the hostname that serves approved input images, such as `images.example.org`. The collection needs a 1,024-dimensional named vector called `voyage`, built with `voyage-multimodal-3`, and a string `landscape_name` in each point's payload. [Qdrant Query Points](https://api.qdrant.tech/api-reference/search/query-points/)
2. Set the secret Variable **VOYAGE_API_KEY** for **Embed this image with Voyage**. Use direct HTTPS image URLs on the configured host. Voyage reads the image at that URL and needs an accessible PNG, JPEG, WebP or GIF with a Content-Length header. Only submit images you may share with Voyage. [Voyage multimodal API](https://docs.voyageai.com/reference/multimodal-embeddings-api)
3. In the Run panel, pass one object in the `query` input.

```json
{"query":{"imageURL":"https://images.example.org/land-use.jpg"}}
```

To call it from another workflow, publish and enable the classifier, then select it in a **Call Workflow** node and bind its `query` input.

## Behavior

The workflow embeds the image once and queries the same collection with that embedding. It starts with 10 neighbors and adds five if the two highest vote counts tie and Qdrant returned the requested number. At 100 neighbors, or when Qdrant returns fewer than requested, a tie goes to the label whose first neighbor was closest in Qdrant's returned order. The workflow returns an object such as `{"class":"forest"}`. An empty neighbor list, missing label or failed provider request stops the run. Results depend on the labels in your collection.

<details>
<summary>In n8n</summary>

Set the approved image hostname, collection and Qdrant Cloud HTTPS REST origin in **Set the asset host and collection**. On **Embed this image with Voyage**, set an HTTP Header Auth credential with name `Authorization` and value `Bearer <Voyage API key>`. On **Read the nearest labeled images**, use a separate HTTP Header Auth credential with name `api-key` and your Qdrant Cloud read key as the value. Call the workflow with an Execute Sub-workflow node, pass the `query` object and wait for completion. Send one image per call. The last node returns its `class`.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use the requested neighbor limit for tie retries and cap the search at 100. Treat short result sets as exhausted and break remaining ties by the closest tied label. The asset host and collection are configurable.

Adapted from [Vector Database as a Big Data Analysis Tool for AI Agents [2/2 KNN]](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/AI_Research_RAG_and_Data_Analysis/Vector%20Database%20as%20a%20Big%20Data%20Analysis%20Tool%20for%20AI%20Agents%20%5B2_2%20KNN%5D.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). Jenny created the [original workflow](https://n8n.io/workflows/2657-vector-database-as-a-big-data-analysis-tool-for-ai-agents-22-knn/). That listing does not identify a separate template license. See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

</details>
