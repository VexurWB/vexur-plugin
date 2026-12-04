---
name: vexur-blog
description: "Draft a blog post from the account's blog template into the Website Lab blog CMS with the SEO fields, images and campaign link filled, then release it only on the user's say-so. Use when the user wants a blog post written, scheduled or published."
---

> Vexur's `vexur-blog` playbook, version 9. With the Vexur connector connected, call `get_skill` with key `vexur-blog` first and follow that live version wherever the two differ.

# Blog: draft, structure and release a post

## When to use
Writing or updating a blog post in the Website Lab blog CMS: a new article, a post that belongs to a campaign, a scheduled piece, or checking what is drafted and published. Not for the customer's website pages (vexur-website-editor) or landing pages (vexur-landing-page-builder).

## Prerequisites
`list_blog_templates` first. If the account has a default template, follow its heading outline and suggested tags; if the user names a structure, use the matching template. `list_blog_posts` with status draft so a second draft of the same subject is not written. When the post belongs to a push, `list_campaigns` for the hub campaign id.

## Steps
1. Agree the subject, the reader and the one thing they should do at the end. One post, one point.
2. Use the account's blog template (`list_blog_templates`) and write the body as plain sections: h2, h3, p, ul, ol, blockquote, img, table, strong, em, a (anything else is flattened to text), plus the note, call to action, pull quote and video blocks in Design tools. Use the `vx-post` house layout only when the user asks for that look (see Design). Never include a `<style>` block, and never write [INFO_CARD], [CTA] or [PULL_QUOTE] markers.
3. Images: reuse a library item from `list_media` or bring one in with `upload_media`, then reference its public URL in an img tag with alt text.
4. `create_blog_post_draft` with title, content_html, excerpt, slug (lowercase words and hyphens only), tags, meta_title (under 60 characters), meta_description (under 155), hub_campaign_id when it belongs to a campaign, and scheduled_for only when the user asked for a date. A time without a UTC offset is read in the team's timezone (Australia/Perth if none is set).
5. Read the response back: the post id, its status and where it appears (Marketing Lab, CMS, Blog, then the blog editor).
6. Release only when asked. `publish_blog_post` publishes now, or schedules with scheduled_for. The post needs somewhere to appear (a Website Lab site, a public blog slug, a website blog URL, or the blog widget switched on); the tool says so when it has none. Launching a campaign never publishes its blog draft.

## Rules and gotchas
- To change a draft or scheduled post, use `update_blog_post_draft` (read it first with `get_blog_post`). A published post is changed in the blog editor.
- Excerpt, meta title and meta description are what listings and search show. Write them rather than leaving them to be derived.
- Slugs are permanent once shared. Keep them to lowercase words and hyphens; apostrophes and punctuation have broken live links before.
- Follow the voice the person gives you; with none, use Australian spelling and no em dashes. No compliance outcome claims. A claim needs a checkable basis or it is left out. Use the prices and fees the user gives you, and no others.
- A post scheduled for the future is invisible on the public blog until its time. A published post shows on every surface that carries the account's blog.

## Failure handling
- "needs somewhere to appear": the account has no blog surface set up. Point the user to Marketing Lab, CMS, Blog settings (public slug, website URL or widget) rather than retrying.
- A draft that opens empty in the editor means the HTML used unsupported markup; send the body again with `update_blog_post_draft` using the allowed tags, so there is still only one draft.
- A scheduled_for in the past is refused: resend with an explicit offset, or publish now.

## Done means
A draft exists with title, excerpt, slug, tags and SEO fields filled, the body renders as sections in the editor, the campaign link is set when there is one, and it was published or scheduled only on the user's say-so with the outcome read back from the tool.


<!-- design-section-v1 -->
## Design

Make the post easy to scan.

- Structure: a short opening paragraph that says what the reader will get, then h2 sections of two to four short paragraphs each, with an h3 only inside a long section. End with a short takeaway and one next step. Do not repeat the post title as a heading in the body, because the page already shows it.
- Lists and tables: use a bullet list for three or more parallel points and a numbered list for steps. Use a table for any comparison of numbers, such as suburbs or loan options. Keep a table to five columns or fewer.
- Pictures: use pictures the team already has. Call list_media and use a file's file_url as the image address in an img with alt text. Set the featured image with `update_blog_post_draft` (featured_image_url and featured_image_alt) using a file_url from `list_media`, and tell the person which picture you used. Never link a picture from another website.
- Quotes: use a blockquote for a client's or an expert's words, and only with their permission.
- Search and sharing: write a meta_title of about 60 characters or fewer, a meta_description of about 155 characters or fewer that makes someone want to click, and an excerpt of one or two sentences. Use two to four tags.
- House layout: a body wrapped in <div class="vx-post"> is stored as Vexur's house layout with its own stylesheet. Use it only when the person asks for that look, and never add a style block. Otherwise send plain headings, paragraphs, lists, blockquotes, images and tables and they become editable sections.
- Finish: call list_blog_templates first if the person has a standard structure, create the draft, tell the person where to review it, and publish only when they say so.


<!-- design-tools-v1 -->
## Design tools

- Start with get_brand_kit. A house layout post (a body in <div class="vx-post">) is drawn in the account's own blog colours from Blog settings, so you do not choose colours.
- Change a draft without re-sending it: get_blog_post numbers its blocks (add include_preview: true for a page you can show the person), and update_blog_post_draft changes the title, excerpt, tags, SEO fields, featured image or the whole body, or replaces, inserts, removes or moves one block by number. It only works on drafts and scheduled posts.
- Extra blocks you can write as HTML, each becomes one editable block:
  - A note: <div class="info-card tip"><div class="info-card-title">Title</div><div class="info-card-content">Words</div></div>. The class tip, warning or success sets the icon; leave it off for a plain note.
  - A call to action: <div class="cta-block"><h3>Heading</h3><p>Words</p><a class="cta-button" href="https://...">Button words</a></div>
  - A pull quote: <blockquote class="pull-quote">The words<cite>Who said it</cite></blockquote>
  - A video: <div class="video-block" data-video-url="https://www.youtube.com/watch?v=..."></div>
- generate_image can make a new picture, but it costs money: it quotes the price first and only makes the picture after the person agrees. Prefer list_media for pictures the team already has.
