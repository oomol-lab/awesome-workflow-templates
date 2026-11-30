# Create and Start a Microsoft To Do Task

Create a high-priority task in one Microsoft To Do list, mark it in progress, and return the updated task.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/create-and-start-a-microsoft-to-do-task/) [![n8n JSON](../../assets/n8n-json.svg)](templates/create-and-start-a-microsoft-to-do-task.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Create a high-priority task**, **Mark the task in progress**, and **Read the same task**, select the same Microsoft To Do connection with delegated `Tasks.ReadWrite` permission.
2. Enter your task list ID and title in the Run panel. To find the list ID, use the `id` of your list from Microsoft Graph. [List task lists](https://learn.microsoft.com/en-us/graph/api/todo-list-lists?view=graph-rest-1.0)

## Behavior

The workflow creates one high-priority task, gets the task ID from the creation response, and marks that task in progress. It checks the update and reads the same task from the same list. The result includes the full Microsoft Graph task, including fields that are null. Each manual run creates a new task. If a creation or update result is uncertain, check the list before rerunning. [Microsoft Graph task response](https://learn.microsoft.com/en-us/graph/api/todotask-get?view=graph-rest-1.0)

<details>
<summary>In n8n</summary>

Enter the list ID and title in **Set the list and title**. Attach the same **Microsoft To Do OAuth2 API** credential to **Create a high-priority task**, **Mark the task in progress**, and **Read the same task**. Start with the Manual Trigger. **Verify the returned task** returns the full task.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use the new task's ID for both update and read, check the status of each Graph request, and retain the complete Graph task response.

Adapted from [Create, update, and get a Microsoft To Do task](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Manual/0051_Manual_Microsofttodo_Automate_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). [Original n8n workflow by Harshil Agrawal](https://n8n.io/workflows/1114-create-update-and-get-a-task-in-microsoft-to-do/).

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
