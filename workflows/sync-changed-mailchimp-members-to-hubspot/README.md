# Sync Changed Mailchimp Members to HubSpot

Sync changed members from one Mailchimp audience to HubSpot contacts by email each morning.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/sync-changed-mailchimp-members-to-hubspot/) [![n8n JSON](../../assets/n8n-json.svg)](templates/sync-changed-mailchimp-members-to-hubspot.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. In **Sync the chosen audience**, set one Mailchimp audience ID and its data center, such as `us19`. Set the secret Variable **MAILCHIMP_API_KEY** to a Marketing API key for that audience. Check that the audience uses the merge tags `FNAME` and `LNAME`. [Mailchimp audience members API](https://mailchimp.com/developer/marketing/api/lists/members/list-members)
2. Set **HUBSPOT_CONTACTS_TOKEN** to a HubSpot private app token with `crm.objects.contacts.read` and `crm.objects.contacts.write` for the destination account. Keep one workflow per Mailchimp audience and HubSpot destination. [HubSpot Contacts API](https://developers.hubspot.com/docs/api-reference/latest/crm/objects/contacts/guide)
3. The default schedule is 07:00 UTC every day. The source used the instance timezone. Set the timezone in **Daily at 07:00** if you use a local clock. Enable the workflow to establish the initial watermark.

## Behavior

The first scheduled run saves its time as the baseline. Later runs read the complete change window for that audience and match each person to a HubSpot contact by primary email. If the contact exists, only changed, nonblank first and last names are sent. A confirmed not-found response allows creation with the same email. The workflow skips name updates when the values already agree.

The watermark advances after every page and contact succeeds. An empty completed window also advances it. A failed page or contact leaves the previous watermark available for the next run. When a write may have succeeded, a later run checks the email again before deciding whether a write is needed. Check an unconfirmed write in HubSpot before an operator replay. These runs sync contact identity and names. Marketing permissions remain managed by your existing setup.

Allow the scheduled run to finish within its execution limits. If an interrupted run leaves an active reservation in State, confirm the run and its writes have finished before clearing that reservation. Keep the previous watermark when recovering the run.

<details>
<summary>In n8n</summary>

Set the data center and audience ID in **Set audience and sync window**. On **Read changed Mailchimp members**, use a Header Auth credential with header name `Authorization` and value `Bearer <Mailchimp API key>`. Add a separate Header Auth credential with `Authorization` and `Bearer <HubSpot token>` to **Find the HubSpot contact by email** and **Create or update the HubSpot contact**.

Enable the workflow for scheduled executions so the native workflow static data can persist the watermark. Test runs do not persist it. Keep executions serial for this workflow. The schedule uses UTC.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Read all pages inside a fixed time window, preserve HubSpot names when Mailchimp's merge field is blank, and move the watermark only after the batch is complete.

Adapted from [Send or update new Mailchimp subscribers in HubSpot](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Hubspot/0244_HubSpot_Mailchimp_Create_Scheduled.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: n8n Team (original workflow) and Zie619 (collection). See the [original n8n gallery template](https://n8n.io/workflows/1771-send-or-update-new-mailchimp-subscribers-in-hubspot/).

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
