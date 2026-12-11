# Oddly Specific — posting runbook

Each scheduled run posts ONE item: the first entry in `queue.json` that still has any platform marked `pending`.

## Order of work
1. Clone the repo (`gh repo clone rileyush-cell/oddly-specific-shorts`) and read `queue.json`.
2. Pick the first entry where `youtube`, `instagram` or `tiktok` is `"pending"`. If none, stop: the queue is empty.
3. Post to each platform still `pending` for that entry, in this order:
   - **YouTube Shorts:** Windsor.ai `execute_action`, connector `youtube`, account `104347`, action `upload_video`.
     - `video_url` = entry `video_url`
     - `title` = entry `title`
     - `description` = entry `caption`
     - `privacy_status` = `public`
     - `made_for_kids` = false
     - `category_id` = `27` (Education)
   - **Instagram Reels:** Windsor.ai `execute_action`, connector `instagram`, account `17841410598644134`, action `create_video_post`.
     - `video_url` = entry `video_url`
     - `caption` = entry `caption`
     - `share_to_feed` = true
     - `is_ai_generated` = true (the voice is AI)
   - **TikTok:** in the person's Chrome (Claude in Chrome; load the chrome-browser skill first).
     1. Open https://www.tiktok.com/tiktokstudio/upload in a new tab.
     2. Upload the video file. Download it from `video_url` first if the browser needs a local file.
     3. Paste entry `caption` as the description.
     4. Turn on the "AI-generated content" label.
     5. Post publicly.
     - If Chrome isn't reachable or TikTok wants a sign-in, leave `tiktok` as `pending` and say so in the run summary. The next run tries again.
4. After each platform succeeds, set its field to `"done"` (or `"failed: <reason>"` after two failed tries). Commit and push `queue.json` straight away, so a crash never double-posts.
5. Never post the same entry twice to a platform marked `done`.

## Rules
- Post only what's in the queue. Don't edit titles or captions.
- If Windsor returns an auth or quota error, stop for that platform and report it. Don't retry in a loop.
