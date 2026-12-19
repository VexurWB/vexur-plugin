---
name: vexur-ai-avatar-video
description: "Make a video with the person's own AI avatar, from the readiness check to a finished cut in Reel Studio: script first (write it with the team's Video Script Writer, hear a risky line first, save names the voice says wrong), look stills, a preview still, one proof clip, a cheap Draft before full quality, then the takes, with a cost line in every reply. Use for any talking video, scene clip, voice-over or look made with make_avatar_video, make_avatar_scene_clip, make_avatar_voiceover, hear_avatar_line or make_avatar_look, for write_avatar_script and save_avatar_words, and before approving or editing avatar clips. For a video with more than one shot (what happens throughout), use plan_avatar_story, get_avatar_story, edit_avatar_story and make_avatar_story: the scenes are planned, shown, edited, quoted and made, and the person approves and finishes them in the app."
---

> Vexur's `vexur-ai-avatar-video` playbook, version 15. With the Vexur connector connected, call `get_skill` with key `vexur-ai-avatar-video` first and follow that live version wherever the two differ.

# AI avatar video

## When to use
The person wants a video of themselves made with their AI avatar: a reel, an ad, a founder message, a campaign video. Read this before the first avatar call. For cutting, captions and exports also read the reel editing playbook.

The cost of avatar video is rejected takes, not the price per second. Words and stills are cheap, clips are not. So the order below spends on clips last: write the words, hear the risky ones, draft a talking video cheaply, and only then pay for full quality.

Paid avatar makes debit the wallet. A$20 is required to start setup, not to continue. Owners and remaining legacy entitlements can have zero quotes. Show the quoted maximum for each paid step and wait for agreement. The final wallet price is actual fal cost converted at the order rate plus 20%, rounded up once to cents, within the agreed maximum.

## Promotional reels

For a new vertical promotion, default to one approved recording. Ask who should watch, what they should do next, which facts or offer text are confirmed and how names and codes should sound. Keep a written offer separate from its spoken pronunciation. Use an authorised source for each price, code, event date, condition and address. If the source is missing, leave the claim out or keep the draft private for verification.

Use plan_avatar_story with audience, offer and call_to_action for the vertical reel. Show the script, exact end card and planned shots together. Open review_voice_in_app and let the person choose an existing recording or approve a priced new one in AI Avatar. Listen for pronunciation, extra words and the complete ending. Reuse the approved recording. In the app, fit silent action shots or real photos to it and confirm the price for the visuals. Finish in Reel editor. Check the exported file for audible speech, matching captions, correct branding, an intact ending and the exact offer. Keep export separate from permission to publish.

Use scene_dialogue only when the person wants the shots to speak individually. Wide stories and dialogue projects follow the scene instructions below. Preserve existing projects. Never substitute a different speech mode because a tool input is unavailable. In that case open AI Avatar in the app.

## The path, in order

### 0. Check it can be done
Call `get_my_avatar` first. Read `avatar_ready`.

AI Avatar is an early access feature that people ask for. If `blocked_by` is `not_released`, tell the person in one line: it is in early access, they ask for it with Request early access in Vexur > Marketing Lab > AI Avatar. That needs a Pro or Diamond Marketing plan (a trial can't ask yet), so if they don't see the tab or the button is greyed out, they change plan first in Vexur > Settings > Pricing. Then Vexur switches it on for them. If they had it and it was switched off, they ask Vexur support. Claude can't ask for them, and a teammate's access does not carry over. Then stop, and plan the video another way if they want one now (filmed on their phone and edited in Reel Studio).
- `ready: true`: carry on.
- `ready: false`: tell the person in one line what `why` and `clears_it` say, and stop. If `retry_after` has a time, call `get_my_avatar` once after that time. If `needs_the_person` is true, only they can clear it. Do not try other tools to get around it and do not retry in a loop.
- No avatar yet (`blocked_by` is `avatar_not_built`): the person builds it themselves in Vexur > Marketing Lab > AI Avatar. Claude can't build it. Before you send them there, pass on the filming tips, because most rejected builds come from the filming:
  - Film by a window, facing the light, so the face is evenly lit.
  - Use a quiet room, or a clip-on mic if the room echoes.
  - Hold the phone at eye level.
  - About 30 seconds a video, talking the whole time.
  - After the consent line, pause with lips closed, and again between sentences.
  - Wear plain clothes (no fine stripes).

`get_my_avatar` also shows `voice_source` (what the voice was made from, and how clean each video sounded), `say_it_like` (the person's saved words) and `talk_style` (how they talk, used by the script writer). If a video sounded noisy, the voice may be weaker than they expect: say so, and the person can replace the voice sample in the app.

### 1. Is the idea makeable
One person on screen (the avatar), one place, short shots. The place in a scene clip is invented, so a real property is never shown with a scene clip: use a voice-over (`make_avatar_voiceover`) over the real footage. Other people only in the background. A second speaking character, or the same extra person in two shots, does not work: say so before anything is made and offer a version with the avatar alone.

### 2. Lock the script, word for word
Nothing is generated until the person says yes to the exact words.
- If they have no words yet, offer `write_avatar_script`: a topic, optionally one of their blog posts, newsletters, social posts, case studies, Team Knowledge notes or approved videos (or text they paste) to draw from, a length (short is about 10 seconds, medium about 30, long about 60) and a purpose (talking, voiceover or caption). It uses the team's Video Script Writer, an Organisation agent the person can open and edit at the `edit_link` in the answer, and it returns 3 drafts. Show every draft with its seconds. The person picks one or edits it; never pick for them. Vexur charges nothing for it beyond the platform's own AI use. A draft under 110 characters is too short for a talking video: use a scene clip or a voice-over.
- One or two short lines per clip (a talking video needs at least 110 characters). About 2.5 words a second (about 15 characters a second). Work out the length from the words and say that figure, never a round number like "2 minutes". A reel stops at 90 seconds. After a clip is made, quote the seconds the tool reports.
- Hook, problem, how the product fixes it, call to action. The call to action's key word must appear earlier in the script.
- Every claim and number comes from the person or their account. Never invent one.
- Write the script the normal way, with the real spelling and capitals. The server cleans the words before the voice says them: capitals (a word in capitals is said as a word, an acronym like CBD stays as letters), "lead" (said "leed"), money like $650k, percentages, phone numbers, web and email addresses and times. Never write "leed" or lower-case a word by hand. Captions keep the real spelling.
- Every quote for a talking video, voice-over or heard line returns `spoken`: the words the voice will say and each change the server made. Read it, and tell the person what will change before they agree to the price. Lines in quotes in a scene clip description get the same fixes.
- The clean-up cannot fix everything. A possessive on a brand name ("Vexur's") can still sound clipped, so avoid it. A name or word it says wrongly (a suburb, a surname) is fixed with `save_avatar_words`: say Mandurah as man-dura. It applies to every later line. It replaces the whole saved list, so send the current `say_it_like` from `get_my_avatar` plus the new word.
- Before a long or risky script (a brand name, numbers, an address, a suburb), call `hear_avatar_line`. It is a voice-only take of the script at the voice-over price, quoted first like every make, and it returns a link for the person to listen to (you cannot listen) and a `hear_id`. If it sounds right, pass `hear_id` to `make_avatar_video` with the same script, speed and tone within 24 hours: the video uses that exact reading and only the picture is charged. If a word is wrong, `save_avatar_words`, then hear it again. A heard line that cannot be reused (a word changed, or it is too old) is refused with nothing charged: hear it again, or make the video without `hear_id`.

### 3. Agree the look with stills
`make_avatar_look` makes two stills per round (description up to 600 characters). Show both, let the person pick, then `keep_avatar_look` the one they chose. Every clip is made from that look: every make call passes the `look_id` of the look the person picked, from `get_my_avatar`. Never rely on the default base look when they named one. A talking video takes the shape of its look (9:16 tall or 16:9 wide); a scene clip is always tall. Pick the shape for where it will play, and tell the person if a page or post needs a different shape. Describe the place, the light, what they wear and what their hands are doing. Leave empty space at the top of the frame if text will sit there. A new round replaces any options still waiting, so `keep_avatar_look` the one the person likes before making another round. If `get_my_avatar` shows `look_failed: true`, or nothing is being made and no options appear, the round failed and was not charged: tell the person, and make a new round only if they want one. Do not wait longer.

### 4. Preview the scene with one still
Before paying for a scene clip, call `make_avatar_scene_clip` with `preview_still: true` and the same description. You get one picture in seconds for about a third of an 8 second clip. Check the place, the framing, the outfit and who else is in shot. It comes from the picture model, so it shows no movement or sound and the clip can frame things a little differently. Show the person the link (it lasts about an hour and is not saved). A preview still counts as one of the 10 look rounds a day, shared with new looks, so do not preview every shot. If the limit is hit, say so and stop.

### 5. One proof clip of the hardest shot
Make one clip of 5 to 8 seconds of the shot most likely to fail: the call to action line, a pan to another person, wind and movement. You cannot watch or listen to a clip. What you can read is in the tool answers: the status, the seconds, the script or description you sent and, for a scene clip, `line_check`.
- For a scene clip, read `line_check` from `get_avatar_video` first. It says pass or fail for each quoted line, with what was actually heard. Show it to the person. On a fail, name the missing or wrong words and offer a remake with a shorter line and the brand name spelled the way it is said. If its status is `not_checked`, say so: the words were not checked (its `reason` says why), so the person listens for every word.
- Then give the person the `watch_url` (it lasts about an hour) and ask them to listen and watch only for what a transcript cannot hear: lead against led, lip sync, and an invented face or logo. A talking video has no `line_check`, so ask them to listen to its words as well.
- Never say a clip was checked when it was not watched. Change one thing per retry. After two takes of the same shot, change the line or the shot.

### 6. The takes, cheapest route first
- `hear_avatar_line` to hear a script before any picture is paid for (step 2).
- `make_avatar_voiceover` for lines spoken over screens or footage. It is the cheapest way to save a line, so test a risky word here first. `tone` is natural (the default), warm or calm.
- `make_avatar_scene_clip` for every shot of the person somewhere. It is the only one where hair, clothes and background move. 5 to 15 seconds: 15 is the video model's own limit for one clip, so a longer video is several clips joined. Ask for the sound you want in the description (wind, traffic); without it the clip is near silent. A scene clip's voice is matched to theirs, not the same as the cloned voice in a voice-over or talking video. To keep one voice across a reel that mixes scene clips and voice-overs, make the voice-over first and pass its `media_id` as `voiceover_media_id` to `make_avatar_scene_clip`. It matches the voice only: the clip does not play or lip-sync the voice-over. For exact wording under graphics, use the voice-over itself on the reel (`edit_reel_project` `set_audio` `voice_over`) over a scene clip with no quoted line. Otherwise use one kind of voice for the lines in one video, or tell the person the voices may differ.
- `make_avatar_video` only for one exact line to camera of 110 to about 150 characters (about 7 to 10 seconds). Anything under 110 characters is refused, so for a shorter line use a scene clip or a voice-over. It is one still photo with the lips moving, and on the default model it jumps a little about every 10.7 seconds, so keep it to 10 seconds or cover each join with a cutaway.
  - Draft first: `resolution` 480P is a cheap draft to check the words, pace and look. It is always paid (a free video is 768P only). The finished draft says `draft: true`.
  - When the draft is right, call `make_avatar_video` again with `from_video_id` set to the draft's `video_id` (`get_my_avatar` shows `can_upgrade: true`), the draft's script (`get_avatar_video` returns it) and the quality wanted (768P suits social; 1080P costs about twice as much). The words, voice and look are reused, so they are identical, and only the picture is charged.
  - `tone` is natural (the default), warm or calm. `speed` is the pace.
  - With a `hear_id` the quote says `hear_reused: true` and charges the picture only.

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
You cannot watch or listen to the finished cut either. Check what the tool answers show: the status, the seconds, the caption text, the scripts you sent and each scene clip's `line_check` (read it first; if a clip's status was `not_checked`, say so). Give the person the finished video with one line on what you checked from the tool answers, one line on what only they can judge by watching and listening (what a transcript cannot hear: lead against led, lip sync, an invented face or logo, and also frozen hair in a shot that should move, captions over the face, how natural it looks), and the cost line. Never say the video was checked when it was not watched. Before posting, tell the person this is a synthetic video of them, and that Instagram, TikTok and YouTube ask for an AI label on realistic AI video. Vexur sets the AI label on a post made from it, for every label network (step 11). Do not write label text into the caption unless they ask. Nothing is posted until they say so.

### 11. Use it
Only use a clip the person has approved in the app (step 8); an unapproved one has no media_id. Nothing below posts or publishes anything. Each hands the clip to the playbook that owns the next step.
- A post: pass the clip's `media_id` in `media_ids` on `create_social_post_draft`. A finished reel: `queue_reel_exports`, wait for `get_reel_jobs` to report the MP4 `output_url`, then pass that as `video_url` to `create_reel_draft`. Then follow the `vexur-social` playbook. A post with an approved clip's `media_id` is labelled as made with AI by itself, with the label set for every label network whether or not it is ticked (the answer says `ai_label: true`). A finished reel's MP4 is not recognised, so pass `ai_label: true` on `create_reel_draft` for any cut made from avatar clips. Relay the AI label line in `notes[]`: Facebook Reels and Stories carry Meta's label, Facebook feed videos and LinkedIn have none, and a TikTok post sent to the creator's inbox carries none, so they turn TikTok's AI label on in TikTok. No label line goes in the caption unless the person asks. In the app, Make a post (Marketing Lab > AI Avatar > Videos) labels the post the same way, on by default, with an opt-in Also say it in the caption. Never take the label off unless the person asks, and never post without their yes.
- An ad: pass the `media_id` in `media_ids` on `create_ad_campaign_draft`, and follow the `vexur-ads` playbook. Ads want 9:16, so make the look 9:16 for a talking video, and make a 4:5 cut in Reel Studio for the feed: `create_reel_project` with format 4:5 from the approved clip's `media_id`, `queue_reel_exports`, then `get_reel_jobs`, and put the job's `output_media_id` (not `output_url`) in `media_ids` next to the 9:16 clip's `media_id`.
- A landing page video: call `list_media` with type video and take the row whose `id` equals the approved clip's `media_id` (follow `next_cursor` if it is not on the first page). Pass it in `intake.assets` on `create_landing_page` as { id: that id, name: its `file_name`, url: its `file_url`, kind: "video", source: "upload" }, then put {{VEXUR_VIDEO:primary}} where it plays. A portrait file keeps its own shape on the page. Follow the `vexur-landing-page-builder` playbook.

## When a clip fails
- Check the job and wallet status before promising a release, refund or restored entitlement. Delayed settlement needs reconciliation before any retry.
- If it failed (not refused): wait once, check `get_avatar_video`, then retry once with the same script, with the person's yes to the price again. If the make call itself errored or timed out and gave no `video_id`, do not make it again yet. Check `get_my_avatar` (`making_now` and `videos`) first, and retry once only if nothing was started or that video shows failed.
- If the words were refused, tell the person the reason and ask them to reword. Never reword for them.
- If it fails a second time, stop and tell the person what the tool said. Never loop.
- When the wallet is low or a limit blocks a request, check the status and stop. Show the reason and ask for a fresh quote after it is resolved. Never automatically repeat a charge.
- If `hear_avatar_line` times out, the take may still have been made and charged and is not saved anywhere: tell the person, and try once more only if they want to.

## Videos in scenes
When the person wants more than one shot, or asks what happens throughout the video, make it in scenes instead of one script. A video in scenes is a story: an ordered list of up to 10 scenes, each one of three kinds. Talk to camera is the person speaking the exact words (110 to 600 characters, best lip sync). Action is the person somewhere doing something (what happens, framing, 5, 8, 10 or 15 seconds, an optional line of up to 90 characters; lip sync is close, not exact; Tall 9:16 only, so none in a Wide story). Photos are Media Library pictures with slow movement, with no avatar and no cost.

1. `plan_avatar_story` with the brief, a length (short about 15 seconds, medium about 30, long about 60) and Tall or Wide. The team's Video Script Writer saves a draft of 2 to 8 scenes and picks a kept look for each. It makes and charges nothing. The first and last scenes are talk (the hook and the call to action).
2. Show the person every scene: its number, kind, look, the line or what happens, seconds and any on-screen text, and the total length. Let them change it. A photos scene comes empty: they pick pictures from the Media Library (`list_media` gives the ids and links).
3. `edit_avatar_story` changes the title, shape, settings or the whole scene list. Send the whole list, keep each scene's `scene_id`, and a scene whose words, look, framing and length are unchanged keeps its clip. A change after the clip was made shows as Changed and is made again.
4. `make_avatar_story` first returns each scene's price and the total and makes nothing. Show the list and the total. Only after the person agrees, call it again with `confirm_cost: true` and `agreed_cents` set to the total they agreed to. Each scene is quoted again just before it is made. If a price rises or one scene fails, it stops, keeps the scenes already made and says which are left: tell the person, and ask again for the new total. Only new, changed or failed scenes are made; a Made scene is left alone.
5. `get_avatar_story` shows each scene as Not made, Making, Made, Failed or Changed, with the clip's watch link. Put the cost in the reply. You cannot watch or listen to a clip: say what you checked from the answers and ask the person to watch and listen.
6. Send them to Vexur > Marketing Lab > AI Avatar > Videos to watch every scene, approve and finish. Customers approve in the app, never in the chat. Finishing builds the reel in Reel Studio to caption, add music and export. Deleting a video in scenes also happens only in the app.

Not in scenes yet: hand gestures, two people in one scene, a spoken line over photos, and more than 90 seconds in all.

## What the tools cannot do
- No second recurring character. Other people are background only, and their faces can come out as the avatar's face.
- Scene clips garble long lines and can drop a brand name. Short lines only.
- A talking video moves only the face.
- A scene clip's cheapest preview is the still in step 4. For a talking video, use a Draft (480P) and a heard line.
- Building the avatar, replacing the voice sample, adding photos and deleting videos happen only in the app.
- A transcript cannot hear pronunciation that spells the same (lead/led), lip sync or an invented face, so the person still listens and watches for those.
