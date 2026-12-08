---
name: vexur-ai-avatar-video
description: "Make a video with the person's own AI avatar, from the readiness check to a finished cut in Reel Studio: script first, look stills, a preview still, one proof clip, then the takes, with a cost line in every reply. Use for any talking video, scene clip, voice-over or look made with make_avatar_video, make_avatar_scene_clip, make_avatar_voiceover or make_avatar_look, and before approving or editing avatar clips."
---

> Vexur's `vexur-ai-avatar-video` playbook, version 10. With the Vexur connector connected, call `get_skill` with key `vexur-ai-avatar-video` first and follow that live version wherever the two differ.

# AI avatar video

## When to use
The person wants a video of themselves made with their AI avatar: a reel, an ad, a founder message, a campaign video. Read this before the first avatar call. For cutting, captions and exports also read the reel editing playbook.

The cost of avatar video is rejected takes, not the price per second. Words and stills are cheap, clips are not. So the order below spends on clips last.

Paid makes come out of the team's AI credits or wallet. Say the price and wait for a yes every time.

## The path, in order

### 0. Check it can be done
Call `get_my_avatar` first. Read `avatar_ready`.

AI Avatar is an early access feature that people ask for. If `blocked_by` is `not_released`, tell the person in one line: it is in early access, they ask for it with Request early access in Vexur > Marketing Lab > AI Avatar. That needs a Pro or Diamond Marketing plan (a trial can't ask yet), so if they don't see the tab or the button is greyed out, they change plan first in Vexur > Settings > Pricing. Then Vexur switches it on for them. If they had it and it was switched off, they ask Vexur support. Claude can't ask for them, and a teammate's access does not carry over. Then stop, and plan the video another way if they want one now (filmed on their phone and edited in Reel Studio).
- `ready: true`: carry on.
- `ready: false`: tell the person in one line what `why` and `clears_it` say, and stop. If `retry_after` has a time, call `get_my_avatar` once after that time. If `needs_the_person` is true, only they can clear it. Do not try other tools to get around it and do not retry in a loop.

### 1. Is the idea makeable
One person on screen (the avatar), one place, short shots. The place in a scene clip is invented, so a real property is never shown with a scene clip: use a voice-over (`make_avatar_voiceover`) over the real footage. Other people only in the background. A second speaking character, or the same extra person in two shots, does not work: say so before anything is made and offer a version with the avatar alone.

### 2. Lock the script, word for word
Nothing is generated until the person says yes to the exact words.
- One or two short lines per clip (a talking video needs at least 110 characters). About 2.5 words a second (about 15 characters a second). Work out the length from the words and say that figure, never a round number like "2 minutes". A reel stops at 90 seconds. After a clip is made, quote the seconds the tool reports.
- Hook, problem, how the product fixes it, call to action. The call to action's key word must appear earlier in the script.
- Every claim and number comes from the person or their account. Never invent one.
- Write the spoken script the way it should sound:
  - A word in capitals is spelled out letter by letter. Write it in lower case. Keep capitals for captions.
  - "lead" is spoken as "led". Write "leed". Captions keep the real spelling.
  - Avoid a possessive on a brand name ("Vexur's" sounds like "Vex's").
  - Spell an acronym the way it should sound.

### 3. Agree the look with stills
`make_avatar_look` makes two stills per round (description up to 600 characters). Show both, let the person pick, then `keep_avatar_look` the one they chose. Every clip is made from that look: every make call passes the `look_id` of the look the person picked, from `get_my_avatar`. Never rely on the default base look when they named one. A talking video takes the shape of its look (9:16 tall or 16:9 wide); a scene clip is always tall. Pick the shape for where it will play, and tell the person if a page or post needs a different shape. Describe the place, the light, what they wear and what their hands are doing. Leave empty space at the top of the frame if text will sit there. A new round replaces any options still waiting, so `keep_avatar_look` the one the person likes before making another round. If `get_my_avatar` shows `look_failed: true`, or nothing is being made and no options appear, the round failed and was not charged: tell the person, and make a new round only if they want one. Do not wait longer.

### 4. Preview the scene with one still
Before paying for a scene clip, call `make_avatar_scene_clip` with `preview_still: true` and the same description. You get one picture in seconds for about a third of an 8 second clip. Check the place, the framing, the outfit and who else is in shot. It comes from the picture model, so it shows no movement or sound and the clip can frame things a little differently. Show the person the link (it lasts about an hour and is not saved). A preview still counts as one of the 10 look rounds a day, shared with new looks, so do not preview every shot. If the limit is hit, say so and stop.

### 5. One proof clip of the hardest shot
Make one clip of 5 to 8 seconds of the shot most likely to fail: the call to action line, a pan to another person, wind and movement. You cannot watch or listen to a clip. What you can check is in the tool answers: the status, the seconds, and the script or description you sent. Say that is all you checked. Give the person the `watch_url` (it lasts about an hour) and ask them to watch the clip for the words actually spoken, an invented face or logo, and lip sync, before it is approved. Never say a clip was checked when it was not watched. Change one thing per retry. After two takes of the same shot, change the line or the shot.

### 6. The takes, cheapest route first
- `make_avatar_voiceover` for lines spoken over screens or footage. It is the cheapest way to hear a line, so test a risky word here first.
- `make_avatar_scene_clip` for every shot of the person somewhere. It is the only one where hair, clothes and background move. 5 to 15 seconds: 15 is the video model's own limit for one clip, so a longer video is several clips joined. Ask for the sound you want in the description (wind, traffic); without it the clip is near silent. A scene clip's voice is matched to theirs, not the same as the cloned voice in a voice-over or talking video. Use one kind of voice for the lines in one video, or tell the person the voices may differ.
- `make_avatar_video` only for one exact line to camera of 110 to about 150 characters (about 7 to 10 seconds). Anything under 110 characters is refused, so for a shorter line use a scene clip or a voice-over. It is one still photo with the lips moving, and it jumps a little about every 10.7 seconds, so keep it to 10 seconds or cover each join with a cutaway.

A longer video, such as a 60 to 90 second VSL, is one clip per line or two, all from the same look and the same kind of voice, joined in Reel Studio (step 9), which takes up to 90 seconds. Before anything is made, write the shot list from the locked script: each line, its seconds, the kind of clip and its price, then the total seconds and the total price. Free videos are used one per clip (a talking video at 768p up to 30 seconds, or any scene clip): read `free_videos_left` from `get_my_avatar`, show that many clips as free and price the rest as paid, so the total is the price of the clips after the free ones. State the quality (768p by default, 1080p is about double the price) and the pace in the shot list. Every clip is priced and agreed on its own, so get the person's yes to the whole plan and to each price. Make the proof clip (step 5) first, then the rest. If the script runs past 90 seconds, tell the person Reel Studio stops at 90 seconds and offer to cut the script to fit.

Each paid call is two calls: the first returns the price and makes nothing; the second sends `confirm_cost: true` and `agreed_cents`. Send `hub_campaign_id` on every make call for a campaign.

### 7. The cost line
Every make answer carries `usage`: what was made today and for the campaign, and the cost so far. Put `usage.cost_line` from the make answer in every reply that makes a video. `get_avatar_video` has no usage, so when you show a finished clip later, repeat the cost line from that clip's make answer. If you no longer have it, say so and do not invent one. Say the price and cost line exactly as the tool gives them.

### 8. Approve the clips
A clip must be approved by the person whose avatar it is before it can be used. Give them the `watch_url` from `get_avatar_video`. They watch the clip and approve it themselves in Vexur: Marketing Lab > AI Avatar > Videos. Then wait. The `watch_url` works for about an hour. If the person comes back later or says the link does not open, call `get_avatar_video` again and give them the new `watch_url`. When they say it is done, check `get_avatar_video`: an approved clip has a `media_id`. Never approve for them and never on your own judgement.

`approve_avatar_video` is for Vexur staff only (`get_my_avatar` answers `approve_in_chat: true` for them). For anyone else it is refused and approves nothing, so do not call it and do not retry it. Staff: only on their own yes to that exact clip after they watched it, with `person_said_yes: true`.

### 9. Cut it in Reel Studio
With the `media_id` of each approved clip: `get_reel_capabilities`, `create_reel_project`, `edit_reel_project`, `preview_reel`, then `queue_reel_exports`. Lettering and captions are added in the edit, never asked of the video model. Captions need a transcript: run `analyse_media` on each approved clip, wait with `get_reel_jobs`, then add the captions with the `captions_from_transcript` operation of `edit_reel_project`. Cut between sentences, on a pause, never mid-phrase. In a talking video, cover or avoid the jump at about 10.7 seconds. Text appears when the words are spoken, never before. Vertical 9:16 first, other shapes after. A queued preview is not a rendered one: wait for it once, do not poll in a loop.

### 10. Check it, then show it
You cannot watch or listen to the finished cut either. Check what the tool answers show: the status, the seconds, the caption text and the scripts you sent. Give the person the finished video with one line on what you checked from the tool answers, one line on what only they can judge by watching (the words actually spoken, a face or logo the model invented, frozen hair in a shot that should move, captions over the face, lip sync, how natural it looks, "leed" against "led"), and the cost line. Never say the video was checked when it was not watched. Before posting, tell the person this is a synthetic video of them, and that Meta (Facebook and Instagram) and TikTok ask for an AI label on realistic AI video. Each has a setting for it in its own post settings, and the person turns it on there. Ask whether they want one. Do not write the label text for them. Nothing is posted until they say so.

### 11. Use it
Only use a clip the person has approved in the app (step 8); an unapproved one has no media_id. Nothing below posts or publishes anything. Each hands the clip to the playbook that owns the next step.
- A post: pass the clip's `media_id` in `media_ids` on `create_social_post_draft`. A finished reel: `queue_reel_exports`, wait for `get_reel_jobs` to report the MP4 `output_url`, then pass that as `video_url` to `create_reel_draft`. Then follow the `vexur-social` playbook.
- An ad: pass the `media_id` in `media_ids` on `create_ad_campaign_draft`, and follow the `vexur-ads` playbook. Ads want 9:16, so make the look 9:16 for a talking video, and make a 4:5 cut in Reel Studio for the feed: `create_reel_project` with format 4:5 from the approved clip's `media_id`, `queue_reel_exports`, then `get_reel_jobs`, and put the job's `output_media_id` (not `output_url`) in `media_ids` next to the 9:16 clip's `media_id`.
- A landing page video: call `list_media` with type video and take the row whose `id` equals the approved clip's `media_id` (follow `next_cursor` if it is not on the first page). Pass it in `intake.assets` on `create_landing_page` as { id: that id, name: its `file_name`, url: its `file_url`, kind: "video", source: "upload" }, then put {{VEXUR_VIDEO:primary}} where it plays. A portrait file keeps its own shape on the page. Follow the `vexur-landing-page-builder` playbook.

## When a clip fails
- A failed or refused clip is not charged, and a free video is given back. Say so.
- If it failed (not refused): wait once, check `get_avatar_video`, then retry once with the same script, with the person's yes to the price again. If the make call itself errored or timed out and gave no `video_id`, do not make it again yet. Check `get_my_avatar` (`making_now` and `videos`) first, and retry once only if nothing was started or that video shows failed.
- If the words were refused, tell the person the reason and ask them to reword. Never reword for them.
- If it fails a second time, stop and tell the person what the tool said. Never loop.
- A refusal for money or limits (wallet or AI credits low, the balance could not be checked, a daily or monthly limit) means nothing was made or charged. Tell the person what the tool said and stop. If it is credits or the wallet, they top up in Vexur, then you ask for the price again. Never retry in a loop.

## What the tools cannot do
- No second recurring character. Other people are background only, and their faces can come out as the avatar's face.
- Scene clips garble long lines and can drop a brand name. Short lines only.
- A talking video moves only the face.
- There is no cheaper video preview than the still in step 4.
- Building the avatar and deleting videos happen only in the app.
- A transcript cannot hear pronunciation that spells the same (lead/led), so the person still listens to each clip.

## Checking a scene clip and keeping one voice
- A finished scene clip's get_avatar_video answer carries line_check: pass or fail for each quoted line, with what was heard. Show it before the person approves. On a fail, name the missing or wrong words and offer a remake with a shorter line, the brand name spelled the way it is said.
- To keep one voice across a reel that mixes scene clips and voice-overs, make the voice-over first and pass its media_id as voiceover_media_id to make_avatar_scene_clip. It matches the voice only: the clip does not play or lip-sync the voice-over. For exact wording under graphics, use the voice-over itself on the reel (edit_reel_project set_audio voice_over) over a scene clip with no quoted line.
