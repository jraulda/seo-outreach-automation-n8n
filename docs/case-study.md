# Case study: human-reviewed outreach with n8n

**Developed by Raúl de Alba for ISEB’s operations.**

Six workflows adapt a private commercial process into a generic public reference: assess leads, prepare personalized text, create approved Gmail drafts and keep follow-up and reply state in a spreadsheet CRM.

The project demonstrates workflow design and review controls. It does not establish that the campaign generates replies or sales.

## The operational problem

Prospecting involves more than writing an email. A lead needs supporting evidence, an approval decision, a reviewed message and a record of what happened after sending. Follow-ups also need to respect opt-outs, replies and contact history.

The design separates those decisions from text generation. A model's qualification or suggested message does not authorize contacting a prospect.

## Process and ownership

```mermaid
flowchart TD
    Q["Lead qualification"] --> A["Human lead approval"]
    A --> T["Prepare outreach text"]
    T --> R["Human message approval"]
    R --> G["Create Gmail draft"]
    G --> S["Human sending"]
    S --> C["Record sent status and sync CRM"]
    C --> F["Prepare eligible follow-up"]
    F --> R
    C --> P["Classify matched replies"]
```

These are separate workflows sharing records, not one continuous automatic execution. Reply classification can update CRM state and alert an internal owner; the owner handles the response.

| Public workflow | Responsibility | Main control |
| --- | --- | --- |
| [01 — Lead qualification](../workflows/01-lead-qualification.json) | Combine deterministic contact-data scoring with website evidence and model assessment. | Excludes opted-out, already-scored and data-review rows; qualification still requires human review. |
| [02 — Draft generation](../workflows/02-outreach-draft-generation.json) | Prepare text in the outreach sheet. | Requires `Approved for pilot`, an uncontacted lead, no opt-out and no existing draft for that lead. |
| [03 — Gmail drafts](../workflows/03-approved-gmail-drafts.json) | Create approved initial or threaded follow-up drafts and record their IDs. | Requires `Approved to draft`, recipient, subject, body and no recorded Gmail draft ID. |
| [04 — Follow-up monitor](../workflows/04-follow-up-monitor.json) | Prepare eligible follow-up text for review. | Excludes recorded replies and opt-outs, respects due dates and caps recorded follow-ups at two. |
| [05 — CRM synchronization](../workflows/05-sent-outreach-crm-sync.json) | Update contact dates, counts and statuses from draft rows marked Sent. | Processes the recorded sheet state; it does not independently confirm a Gmail send. |
| [06 — Reply classifier](../workflows/06-gmail-reply-classifier.json) | Match replies, extract content, classify them and update CRM. | Suppresses the recorded processed message ID; any outbound notification is to an internal owner. |

No workflow automatically sends email to prospects. The internal alert is a separate, configurable email operation.

## One fictional lead

The [lead fixture](../examples/fictional-lead.json) identifies Northstar Workshop and Taylor Lee at an example-domain address. Its initial status values are descriptive placeholders, not the exact eligibility values required by every workflow.

1. For qualification, use `campaign_eligibility: Ready for scoring`, with required contact/site fields and no existing score. Review the supporting evidence and suggested service.
2. After approval, set `campaign_eligibility: Approved for pilot` and an appropriate uncontacted status. Workflow 02 writes text as `Pending review`.
3. Check personalization, factual claims, recipient and message. Set `draft_status: Approved to draft` only after that review.
4. Workflow 03 creates a Gmail draft. Sending remains a human action; keep the actual sent date and sheet status aligned before CRM synchronization.
5. Later, prepare a follow-up only if the lead remains eligible, or route a matched reply to the owner for action.

This is an illustrative record trace, not an execution log. A fictional address is not an invitation to send a test message.

## Evidence and current limits

As of December 5, 2026, the owner reports testing private pilot stages 01–03. Later campaign handling and commercial outcomes remain under evaluation. The public exports are sanitized adaptations, not a connected replica of that pilot.

Local checks parsed all six public exports, validated graph references and compiled 19 Code nodes. Synthetic cases verified qualification exclusions, approval gates, existing-draft suppression, follow-up exclusions and processed-reply suppression. All six exports were inactive, credential-free and without pinned payloads.

These checks made no website, model, Gmail or Sheets requests. They do not validate live permissions, model-written copy, email deliverability or conversion performance.

A known retry limitation remains in the current main-branch CRM sync: if the CRM update succeeds and the draft's synced marker fails, retrying can count the same follow-up again. This was reproduced locally. [PR #1](https://github.com/jraulda/seo-outreach-automation-n8n/pull/1) proposes retry markers and stale-date guards with separate tests; the proposal must not be presented as already installed.

Other limits include concurrent runs, historical records, partial writes and matching replies to the wrong conversation. Review those cases before operational use. No response rate, hours saved, revenue or sales increase is claimed.

See the [setup instructions](../README.md) before importing or configuring the examples.
