---
name: vexur-lead-followup
description: "Triages leads and drives fast first contact. Use when the user mentions new leads, enquiries, unworked leads, follow-up, or who has not been contacted. Reads leads and prepares reply drafts. A first email goes out with preview_email then send_email, only after the user says yes to that exact message."
---

> Vexur's `vexur-lead-followup` playbook, version 5. With the Vexur connector connected, call `get_skill` with key `vexur-lead-followup` first and follow that live version wherever the two differ.

# Triage leads and drive fast first contact

## When to use
The user mentions new leads, enquiries, unworked leads, follow-up, speed to lead, or asks who has not been contacted yet. Also the standing follow-through after any campaign launch or landing page publish.

## Why speed matters
First contact within minutes materially improves contact and qualification odds compared with waiting hours. Work the oldest unworked leads and the highest-intent sources first, and state how old each lead is.

## Prerequisites
None. The default is read and draft. One email to one lead can go out with `preview_email` then `send_email` (from the user's own mailbox, logged on the contact's timeline), but only after the user has seen the preview and says yes to that exact message. A reply on an existing Messenger, Instagram, WhatsApp or SMS thread uses `send_conversation_reply`, also only after the user's yes. Sending needs the connection's Send permission; if it is missing, hand over the draft instead. Do not use a bulk email campaign for 1:1 follow-up. The deliverable is a triaged queue plus a ready-to-send draft per lead. To log a follow-up, use `update_contact` with next_action (this already creates the follow-up task, so do not also call `create_task` for it), or `add_contact_note` for what happened. Never claim a message was sent unless the send result or `get_email_send_status` says so.

## Steps
1. Campaign leads: `get_campaign_unworked_leads` (campaign_id) returns one row per attributed contact with their first outbound touch after attribution, plus unworked_count, worked_count and the median first-response minutes. Find the campaign_id with `list_campaigns`: call with status active first, then sweep other statuses (results are newest-first, not sorted by status).
2. Page leads: `list_page_submissions` (page_id or slug) unions native page submissions and form submissions attributed to the page. Form rows carry name, email and phone as top-level fields; native page rows carry the raw `data` payload instead, so read contact details out of `data`. Both carry UTM fields and referrer.
3. Prioritise: unworked before worked, oldest first; use UTM source and the originating page or campaign to judge intent. Before drafting a first message, check `list_conversations` (social, SMS and WhatsApp threads) for an existing thread with the person; if they already wrote in, reply on that thread rather than starting a new first message.
4. Resolve context before drafting (read before write): `get_landing_page` or `get_form` for what the person actually enquired about, `get_campaign_performance` for the campaign frame. Never invent enquiry details; if the source cannot be resolved, draft a generic but honest message and flag the gap.
5. Draft a short first message per lead, specific to their enquiry, referencing what they asked about.
6. Present the queue (name, contact, source, age) with each draft. For any lead the user wants to email, run `preview_email`, which says whether the contact can be emailed; opted-out or unsubscribed people cannot be sent to, so keep those as drafts only. `get_contact_consent` shows recorded consent if the user asks. Show the preview, and only after the user says yes to that exact email call `send_email`. For leads with no email address, leave the draft for the user to send themselves.
7. Report the funnel honestly: unworked_count and median first-response minutes are the numbers to move.

## Rules and gotchas
- Leads carry only what the forms captured; never fabricate contact details or enquiry content.
- Leads are personal data: summarise, do not dump full submission payloads when a summary does the job.
- The same person can appear through both the page union and the campaign attribution; dedupe by email before counting.
- `get_campaign_unworked_leads` is per campaign; a full sweep means iterating the campaigns from `list_campaigns`.

## Failure handling
- Empty result on a campaign known to have leads: check attribution first (pages linked with `link_landing_page_to_campaign`, posts carrying hub_campaign_id) rather than assuming zero enquiries.
- Page not found by slug: `list_landing_pages` for the right slug or id.

## Done means
A prioritised queue with age and source, a ready-to-send draft per lead, honest funnel numbers, and no claim that anything was sent unless the send result or `get_email_send_status` confirms it.
