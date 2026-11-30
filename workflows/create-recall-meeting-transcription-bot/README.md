# Create a Recall Meeting Transcription Bot

Start a Recall bot with live AssemblyAI transcription and save the meeting and bot ID in Supabase.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/create-recall-meeting-transcription-bot.n8n.json)
<!-- template-actions:end -->

## Setup

1. Activate [Record Recall Transcript Notes](../record-recall-transcript-notes/) in n8n and configure its workspace verification secret. Use the same Recall workspace and region for the bot. Enable AssemblyAI in that workspace. [AssemblyAI in Recall](https://docs.recall.ai/docs/assemblyai) · [Recall regions](https://docs.recall.ai/docs/regions)
2. In **Configure meeting and services**, set the Recall region, the Supabase project URL, and the full production URL of the transcript receiver. Enter the HTTPS meeting link and run manually only once you have permission to add the bot and transcribe the call.
3. Attach an n8n Header Auth credential to **Create Recall bot**. Set the header name to `Authorization` and the value to the Recall API key. Attach a separate Header Auth credential to **Create Supabase record**, with the header name `apikey` and a server-side Supabase secret key. [Recall Create Bot](https://docs.recall.ai/reference/bot_create) · [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys)
4. Use the existing `public.data` table or create it with this schema. The Supabase Data API must permit inserting and reading the returned row. Keep the table private.

   ```sql
   CREATE TABLE public.data (
     id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
     date_created timestamptz NOT NULL DEFAULT now(),
     input jsonb NOT NULL,
     output jsonb NOT NULL
   );
   ALTER TABLE public.data ENABLE ROW LEVEL SECURITY;
   GRANT SELECT, INSERT ON public.data TO service_role;
   ```

## Behavior

The bot requests ad-hoc entry and streams finalized utterances to your configured receiver. Recall confirms bot creation with an ID. The workflow then saves that ID, the original meeting URL and an empty dialog in Supabase, and returns the bot and row IDs. Bot creation does not confirm that the bot joined or recorded. The receiver stores live utterances in its own tables, keyed by the same Recall bot ID.

If Recall times out, check the workspace for an existing bot before starting another run. If Supabase fails after bot creation, use the bot ID from Recall to check the meeting record and repair the row. The workflow makes one attempt at each write.

Meeting links can contain access codes. Supabase stores the original link. Keep meeting records accessible only to authorized people. Execution data retention is off by default.

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use current Recall real-time transcription with AssemblyAI, preserve the source automatic-leave timings, and store the exact meeting link supplied by the operator. The receiver associates notes and utterances by Recall bot ID. Bot setup no longer creates an OpenAI Assistants thread. [Recall automatic-leave settings](https://docs.recall.ai/docs/automatic-leaving-behavior)

Adapted from [AI Agent for realtime insights on meetings](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/OpenAI_and_LLMs/AI%20Agent%20for%20realtime%20insights%20on%20meetings.json) in [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates).

Source collection notice: © 2024–2026 Enes Cingoz, [CC BY 4.0](https://github.com/enescingoz/awesome-n8n-templates/blob/827110332c21cbe000ab13f6d292d5adb1f1f8db/LICENSE). The source credits [Mark Shcherbakov](https://www.linkedin.com/in/marklowcoding/) from the [5minAI community](https://www.skool.com/5minai); it does not identify a separate template license. See [repository licensing](../../README.md#licensing) for the scope of OOMOL contributions and third-party material.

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
