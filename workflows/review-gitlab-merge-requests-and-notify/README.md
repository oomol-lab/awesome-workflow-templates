# Review GitLab Merge Requests and Notify

Review the changes for one GitLab merge request revision, post the findings, and notify approved recipients.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/review-gitlab-merge-requests-and-notify/) [![n8n JSON](../../assets/n8n-json.svg)](templates/review-gitlab-merge-requests-and-notify.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Receive GitLab MR events**, select a GitLab.com connection and the project ID. The account must be able to manage that project’s webhooks. Use the same project’s GitLab connection for **Read merge request diff versions**, **Read the pinned diff**, and **Comment on the merge request**.
2. In **Identify the merge request**, enter the same numeric project ID. In **Select approved recipients**, enter the team email list and, optionally, exact commit-author addresses the team has approved. A commit email is used only when it appears on that allowlist.
3. Configure the OpenAI connection in **Review the diff defensively** and the Gmail connection in **Email the approved recipients**. Enable persistent State and publish. Use an OpenAI account approved to process the repository diffs.

## Behavior

Opened, reopened and updated merge requests are matched by project, request and commit to a specific GitLab diff version. The workflow checks the versions returned by GitLab. If the matching version is unavailable, processing stops. Empty or unavailable diffs produce no review.

The review uses up to 80,000 characters of file diff data. The comment lists reviewed files and gives the risk, findings, recommendations and suggested QA checks. It labels partial coverage when GitLab hides file diffs, the available count is uncertain, or the template reaches its limit. The model does not execute source code or tests. Review its suggestions before acting. [GitLab diff versions](https://docs.gitlab.com/api/merge_requests/#retrieve-a-merge-request-diff-version)

After GitLab confirms a comment on the matching request, Gmail sends the merge request link, commit, risk level and review scope to the approved team and any allowlisted commit author. Source diffs are not included in email.

Comment and email have separate checkpoints for each commit. A completed operation is skipped. If an outcome is unknown, check GitLab or Gmail. In the applicable **Reserve** node, set the exact pending key as `recoveryKey` and set `recoveryAction` to `confirmed` if the write exists. If you have confirmed there was no write, set `recoveryAction` to `retry-absent` and assign a new alphanumeric `recoveryAttempt` label. Resend that event and clear the recovery fields. Each retry label authorizes one attempt for that key.

<details>
<summary>In n8n</summary>

Attach a Header Auth credential named `X-Gitlab-Token` to **Receive GitLab MR events**. In GitLab.com, register the production webhook, set the same secret token, select **Merge request events**, and keep TLS verification enabled. This setup uses GitLab’s secret token field. [GitLab webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/)

In **Identify the merge request**, enter the selected numeric project ID. In **Select approved recipients**, enter the team and optional exact author allowlist. Attach the same GitLab Header Auth credential with `PRIVATE-TOKEN` to the two GitLab read nodes and the comment node. Attach OpenAI and Gmail credentials to their respective nodes.

Create one Data Table with text columns `item_key` and `status`. Select it in all six comment and email checkpoint nodes. Run production executions one at a time. To reconcile a pending row, set it to `done` only after confirming the write, or remove it only after confirming no write. The same key format applies. n8n acknowledges the webhook before processing. Execution data retention is off by default.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Read a version tied to the exact commit, use verified project events, and send email after the confirmed comment. Review details stay in GitLab.

Adapted from [CodeSnape GitLab merge request review](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Gitlab/1895_Gitlab_Code_Automation_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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
