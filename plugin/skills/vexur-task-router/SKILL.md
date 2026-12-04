---
name: vexur-task-router
description: "Start here: routes any Vexur task to the right area playbook and carries the shared conventions (draft, schedule, publish and launch verbs, team-timezone times (Perth if none is set), and what each connection may publish). Use first whenever the owning playbook is not obvious."
---

> Vexur's `vexur-task-router` playbook, version 24. With the Vexur connector connected, call `get_skill` with key `vexur-task-router` first and follow that live version wherever the two differ.

# Start here: routing and conventions

## When to use
First call on any Vexur task when the owning playbook is not obvious, and the home of the conventions every flow shares. The area playbooks below plus this router cover the full tool surface. Route first, then execute.

## Routing map
- Landing pages, funnels, opt-in pages, reusable lead forms, and page leads: `get_skill` vexur-landing-page-builder. Any landing page task also starts at `get_landing_page_workflow`.
- Social posts, stories, reels, and media into or out of the library: `get_skill` vexur-social.
- Editing a video in Reel Studio (analysing footage, cutting and captioning a reel project, hook variations, background exports): `get_skill` vexur-reel-editor. Scheduling or publishing the finished reel stays with vexur-social.
- A video of the person's own AI avatar (talking video, scene clip, voice-over or look): `get_skill` vexur-ai-avatar-video first, then vexur-reel-editor for the cut.
- Campaigns of any kind, campaign audiences and targeting, email blasts, SMS drafts, paid ad drafts, nurture sequences, launches, and campaign reporting: `get_skill` vexur-campaign. It also disambiguates the three campaign concepts (hub campaigns, ad-builder drafts, platform-synced ad campaigns). Paid ads on Meta, Google or LinkedIn: call get_skill with key vexur-ads first. Ask the goal, where people land and the budget before any draft. Publishing starts spending.
- New enquiries, unworked leads, and follow-up: `get_skill` vexur-lead-followup.
- Contacts, companies, deals and pipelines, the Action Centre task list, saved segments, buyer briefs, and debugging an automation that misbehaves: `get_skill` vexur-crm.
- Building or changing an automation ("when this happens, do that", follow-ups, date or weekly triggers): `get_skill` vexur-automations. Note that where a person is up to is the deal's stage, not the contact's lifecycle_stage.
- Inbox, DMs, comments, replies, WhatsApp/SMS threads, auto-replies, keyword rules, Auto Reply journeys, reply metrics, and comments on posts and ads (`list_post_comments`, `reply_to_comment`): `get_skill` vexur-conversations. Replying to a customer, switching a channel on, enabling a rule and publishing a journey all reach real people; confirm first; each needs this connection's Send / publish permission for that area.
- Saved Propalyser analyses of one property (residential, commercial, New Build) and suburb research: `get_skill` vexur-property-analysis.
- Airbnb or short-term rental analysis, including one built from a market report PDF: `get_skill` vexur-airbnb-analysis.
- Development deals: a site to subdivide, amalgamate, or build several homes, townhouses, apartments or strata units on, any development or subdivision feasibility, and saved Project Feasibility projects: `get_skill` vexur-project-feasibility. A New Build is one dwelling on one lot; never model a development as one.
- Portfolio Blueprint, the user's own or a client's (the household, properties and loans, the forecast, the Growth Engine plan, scenarios, the Portfolio Management ledger and saved reports), and loading a client's spreadsheet, fact find or statements into it: `get_skill` vexur-portfolio-blueprint.
- Sales listings, the AI listing page, open homes, buyer links, offers and the vendor report: `get_skill` vexur-sales-agent. Building the page makes a draft; publishing needs the user's yes.
- Properties the agency FOUND for a client: adding one from an agent's email or an off-market listing, updating it, moving it along the board, or clearing it out: `get_skill` vexur-ba-property-pipeline. Distinct from the two above: a buyer brief is what the client WANTS, a Propalyser analysis is the numbers on a property, and this is the client's actual property board.
- The customer's own website: changing its wording, images, pages or styling and previewing the change: `get_skill` vexur-website-editor. This is their real website, a different product from landing pages, and it is edited through a file snapshot rather than GitHub. The customer publishes the change from Website Lab.
- Blog posts in the Website Lab blog CMS (drafting, templates, scheduling, releasing): `get_skill` vexur-blog. `launch_campaign` never publishes blog drafts; release them with `publish_blog_post` or from the blog editor in the app.
- Newsletter issues and campaign emails to a list (drafting, editing, audience count, performance): `get_skill` vexur-newsletter-email. For how the email looks (brand, blocks, small edits, preview), also read `get_skill` vexur-email-design before drafting. The send itself stays a human action in the app.
- Working a shift as one of the organisation's AI roles (clock in, backlog, proposals, lessons, report, clock out): `get_skill` vexur-org-role.
- The brand kit and brand voice: `get_brand_kit` gives the email colours, fonts and logo (read it before writing any email, blog or page); `get_branding` reads the trading name, logos and colours; `update_branding` changes them (account owner or admin only, confirm with the user first). For how an email looks, `get_skill` vexur-email-design.
- No playbook yet, so read each tool's own description and confirm with the user before any write: the team Knowledge vault (`search_knowledge`, `get_knowledge_note`, `create_knowledge_note`), client documents and e-signature (`list_client_documents`, `create_document_draft`, `request_document_signature`), invoices and expenses (`list_invoices`, `create_invoice_draft`, `send_invoice`), Meta ad audiences (`list_ad_audiences`, `create_ad_audience`, `sync_ad_audience`), client video testimonials (`list_video_testimonials`, `publish_video_testimonial`), and tracking pixels (`get_tracking_settings`, `set_default_pixels`).

## Lifecycle verbs (the same everywhere)
- Draft: content create_* tools (posts, reels, email, ads, blog, landing pages) write a row and nothing ships. Exceptions: `create_form` publishes the form by default (pass publish false for a draft) and `create_calendar_widget` creates the widget enabled. A published form or enabled widget is embeddable, but nothing is sent to any audience. Passing schedule_at to a create tool is a Schedule, not a Draft: the row lands scheduled and ships automatically (unless a review-first connection or missing publish permission downgrades it; see Publishing permission below).
- Schedule: arms auto-publishing (the social scheduler cron runs every 5 minutes; email sends at schedule_at). Times without a UTC offset are read in the team's timezone (Australia/Perth if none is set); past times are rejected.
- Publish and launch: make content public NOW (`publish_landing_page`, `publish_form`, `publish_social_post`, `publish_blog_post`, `launch_campaign`). Read back exactly what will happen and get explicit user confirmation first.
- Unpublish and delete: `unpublish_landing_page` reverts to draft. Post deletes are guarded by status (draft, failed or pending approval only; unschedule first; published never). `delete_media` is NOT guarded: it removes the row and the stored file, and only warns when ad creatives reference it.

## Publishing permission
Each connection's own permissions, ticked when it was connected, decide what it may publish, send or schedule. There is no account-wide approval setting. When a publish or schedule is refused or comes back pending_approval, this connection lacks Send / publish for that area, or was made on an older consent screen and needs review: drafts still save, and the user publishes in Vexur or ticks Send / publish for this connection in Team Lab > Integrations > MCP & AI. Always report the true stored status, never the intent.

## Done means
The task is running under the right area playbook (loaded with `get_skill`), with the owning tool identified before any write.
