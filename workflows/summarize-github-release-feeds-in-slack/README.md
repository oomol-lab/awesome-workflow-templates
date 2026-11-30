# Summarize GitHub Releases in Slack

Read the first release in each configured GitHub Atom feed and post a categorized Chinese summary in Slack.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/summarize-github-release-feeds-in-slack/) [![n8n JSON](../../assets/n8n-json.svg)](templates/summarize-github-release-feeds-in-slack.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Set repositories, Slack channel and model**, list the public GitHub repositories to follow. Set a display name and an owner/repo path for each, and enter the Slack channel ID. Set a Gemini model available to your connection.
2. Bind the Gemini and Slack connections in **Read and report one release**. Invite the Slack bot to the channel and give it permission to post. Keep State enabled so the workflow remembers deliveries across runs.
3. Publish and enable the schedule. It checks every 10 minutes from 09:00 through 23:50 America/New_York time. Change the schedule timezone if you use a different local window.

## Behavior

The workflow checks each repository’s GitHub releases Atom feed. It considers only the first entry in feed order, uses its published date when present and otherwise uses its updated date, and displays that timestamp in UTC. The first run can announce an existing release. A later run skips the last reported Atom ID for that repository.

Gemini translates the release notes into Simplified Chinese and groups changes as Features, Fixes, and Others. Empty categories are omitted. The Slack message links to the original release. An empty feed produces no message. A failed feed sends a repository-specific error notice and processing continues with the other repositories.

The workflow records the release ID after Slack confirms delivery. If Slack delivery cannot be confirmed, the repository is held pending while other repositories can continue. Check the channel, record the confirmed Atom ID under github_release:owner/repo if the message exists, and clear github_release_pending:owner/repo only after resolving the result. Repository keys use lowercase paths.

<details>
<summary>In n8n</summary>

Set the repository list, Gemini model and Slack channel in **Set repositories, Slack channel and model**. Configure the Google Gemini API credential in **Summarize this release with Gemini**, a Slack bot API credential in both Slack HTTP nodes, and the same Redis credential in all Redis nodes. Use a dedicated Redis database or reuse the source’s github_release:owner/repo keys for the same repositories. If an existing key uses uppercase, move it to the lowercase path before enabling this workflow.

Use a single production execution slot for this workflow. Redis stores the same last confirmed Atom ID and a separate pending sender key per repository. If Slack delivery is uncertain, reconcile that key before allowing another send for its repository.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [GitHub release notifications with Gemini and Slack](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Limit/1695_Limit_Code_Automation_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

The Atom parser includes MIT-licensed fast-xml-parser, strnum, and anynum components. Their notices are included with the parser in the workflow export.

</details>
