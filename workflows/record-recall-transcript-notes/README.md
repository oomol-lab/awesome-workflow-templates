# Record Recall Transcript Notes

Store finalized Recall transcripts in PostgreSQL and capture a factual note when a speaker says `Jimmy`.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/record-recall-transcript-notes.n8n.json)
<!-- template-actions:end -->

## Setup

1. Run the workflow on a trusted, self-hosted n8n instance. Set `RECALL_WORKSPACE_SECRET` to the Recall workspace verification secret, allow the Code node to read it with `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`, and allow the `crypto` builtin in the JavaScript task runner with `NODE_FUNCTION_ALLOW_BUILTIN=crypto`. Restrict workflow editing on this instance to trusted users. [Recall signature setup](https://docs.recall.ai/docs/authenticating-requests-from-recallai)
2. Create these PostgreSQL tables or reuse the existing tables with this schema. Assign the same PostgreSQL credential to **Store transcript event**, **Read transcript history**, **Complete event without a note**, and **Save note and complete event**.

   ```sql
   CREATE TABLE meeting_utterances (
     event_id text PRIMARY KEY,
     bot_id text NOT NULL,
     speaker text NOT NULL,
     words text NOT NULL,
     relative_seconds double precision NOT NULL,
     note_status text NOT NULL DEFAULT 'pending'
   );
   CREATE INDEX meeting_utterances_bot_time
     ON meeting_utterances (bot_id, relative_seconds, event_id);
   CREATE TABLE meeting_notes (
     event_id text PRIMARY KEY,
     bot_id text NOT NULL,
     note text NOT NULL
   );
   ```

3. Assign an OpenAI credential to **Extract meeting note**. The model is set in **Prepare factual note request**. Activate the workflow and give your Recall bot the production URL from **Recall transcript webhook**, under `recording_config.realtime_endpoints` with only `transcript.data` selected. Configure the bot separately. [Recall live transcription](https://docs.recall.ai/docs/bot-real-time-transcription)

## Behavior

The webhook verifies the original request bytes and checks the signature timestamp before writing. It replies with a receipt after PostgreSQL accepts the transcript. A replay of a completed webhook ID receives a receipt and skips further processing.

When a finalized utterance contains the case-sensitive keyword `Jimmy`, the workflow sends the verified words recorded for that bot up through the utterance, in time order, to OpenAI. It saves at most one note for that webhook ID. The workflow checks that the model supplies an exact supporting excerpt before saving the note. The model can indicate that there is nothing substantive to record.

If the model or database fails after acknowledgement, inspect the pending row in `meeting_utterances`. A fresh, correctly signed delivery of the same event can resume processing. Recall stops automatic retries after it receives a successful acknowledgement, so investigate pending events in PostgreSQL. If you choose to retain failed execution data for debugging, it can contain meeting transcripts.

Use this workflow only for meetings you are authorized to transcribe and send to the model. It sends speaker names and words to OpenAI and stores transcripts and notes in PostgreSQL. The webhook response contains only receipt status. Execution data retention is off by default. Database access and retention remain under your control.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [AI Agent for realtime insights on meetings](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/OpenAI_and_LLMs/AI%20Agent%20for%20realtime%20insights%20on%20meetings.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). The source credits [Mark Shcherbakov](https://www.linkedin.com/in/marklowcoding/) from the [5minAI community](https://www.skool.com/5minai); it does not identify a separate template license. See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

Changes from source: Verify current Recall signatures, save finalized utterances by webhook ID, and use the Responses API to draft factual notes from the matching bot’s transcript. Bot creation stays separate.

Collection license notice:

```text
Creative Commons Attribution 4.0 International License

Copyright (c) 2024-2026 Enes Cingoz

You are free to:

  Share - copy and redistribute the material in any medium or format
  Adapt - remix, transform, and build upon the material for any purpose,
  even commercially.

Under the following terms:

  Attribution - You must give appropriate credit, provide a link to the
  license, and indicate if changes were made. You may do so in any
  reasonable manner, but not in any way that suggests the licensor
  endorses you or your use.

  No additional restrictions - You may not apply legal terms or
  technological measures that legally restrict others from doing
  anything the license permits.

Notices:

  You do not have to comply with the license for elements of the
  material in the public domain or where your use is permitted by an
  applicable exception or limitation.

  No warranties are given. The license may not give you all of the
  permissions necessary for your intended use. For example, other rights
  such as publicity, privacy, or moral rights may limit how you use the
  material.

For the full license text, see:
https://creativecommons.org/licenses/by/4.0/legalcode

```

</details>
