# Draft RFP Responses from Company Files

Receive one RFP PDF, draft a response for each supplier question in Google Docs, and notify the approved requester and Slack channel.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/draft-rfp-responses-from-company-files.n8n.json)
<!-- template-actions:end -->

## Setup

1. Add a Header Auth credential in **Receive the RFP PDF**. Give the secret only to authorized submitters. In **Check request and set destinations**, enter the exact allowed `reply_to` mailboxes, the Drive folder ID, the Slack channel ID and the ID of a private OpenAI vector store containing approved company material. Give the approved recipients access through the folder's existing permissions. The workflow does not create sharing links or change permissions. [OpenAI file search](https://developers.openai.com/api/docs/guides/tools-file-search)
2. Attach the same **OpenAI API** credential to **Identify supplier questions** and **Search company files for each answer**. Use a project approved to process both the uploaded questionnaire and its company reference material.
3. Attach the appropriate **Google Drive OAuth2 API**, **Google Docs OAuth2 API**, and **Gmail OAuth2 API** credentials to **Create the draft in Drive**, **Write all questions and answers**, and **Send the draft link via Gmail**. Use the same authorized Google account for Drive and Docs, with write access to the selected folder. Use a Gmail credential with permission to send messages. In **Notify the approved Slack channel**, use a **Slack OAuth2 API** credential with `chat:write` and access to the configured channel.
4. Activate the workflow. POST to the production URL of **Receive the RFP PDF** using multipart fields `id`, `title`, `reply_to`, and a PDF file field named `data`.

## Behavior

The webhook immediately acknowledges an authenticated upload. The acknowledgement confirms receipt. The run extracts questions and information requests from the PDF in order. It makes a separate OpenAI file-search request for each question. Answers with file citations identify the company source files. Questions without usable citations appear as **Needs confirmation from the response team**.

After every question has a draft answer or is marked for confirmation, the workflow writes the complete draft, including the request ID, title, requester and UTC generation time, into a new Google Doc in the selected folder. The workflow emails the document link to the approved requester. After Gmail confirms sending, it posts a completion notice to the configured Slack channel. Review the answers and citations before using the draft for a tender.

Accepts text-readable, unencrypted PDFs up to 10 MiB with at most 100,000 extracted characters and 50 supplier questions. A scanned PDF requires a text layer before upload. This workflow disables saving execution data. An interrupted run can leave a draft or an already-sent notification. Check Drive, Gmail and Slack before resubmitting.

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use the Responses API and an approved vector store in place of the retired Assistants API. Keep the source multipart request and immediate acknowledgement, and send notifications only after Google Docs confirms the complete draft. [Assistants migration guide](https://developers.openai.com/api/docs/assistants/migration)

Adapted from [Automate Your RFP Process with OpenAI Assistants](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/OpenAI_and_LLMs/Automate%20Your%20RFP%20Process%20with%20OpenAI%20Assistants.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). [Original n8n workflow by Jimleuk](https://n8n.io/workflows/2321-automate-your-rfp-process-with-openai-assistants/). See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

</details>
