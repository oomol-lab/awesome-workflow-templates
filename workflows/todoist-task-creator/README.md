# Todoist Task Creator

Create one task in the selected Todoist project and return the full task record.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/todoist-task-creator/) [![n8n JSON](../../assets/n8n-json.svg)](templates/todoist-task-creator.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Connect Todoist in **Create the Todoist task** using an account that can create tasks in the project.
2. In the Run panel, enter the project ID and task text. Use the project's `id` from the Todoist API. [Todoist API](https://developer.todoist.com/api/v1/)

## Behavior

One manual run creates one task at Todoist's default priority. The workflow sends the selected project ID and your task text, then returns the complete record from Todoist, including fields whose value is null. Todoist may interpret label mentions in the task text. [Todoist Create Task API](https://developer.todoist.com/api/v1/#tag/Tasks/operation/create_task_api_v1_tasks_post)

Each run creates a new task. If the request fails after it was sent or the response cannot be verified, check the project before running again.

<details>
<summary>In n8n</summary>

Enter the project ID and task text in **Set project and task text**. In **Create the Todoist task**, attach a Header Auth credential with name `Authorization` and value `Bearer <your Todoist API token>`. Run manually and inspect the full task in **Verify the created task**.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use the current Todoist API and preserve the full task response, including unset completion and scheduling fields.

Adapted from [Create a new task in Todoist](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Manual/0007_Manual_Todoist_Create_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). [Original n8n workflow by tanaypant](https://n8n.io/workflows/481-create-a-new-task-in-todoist/).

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
