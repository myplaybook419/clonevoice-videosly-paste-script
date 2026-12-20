---
name: clonevoice-videosly-videoexpress-your-voice-videos
description: Turn a user-pasted narration script into a captioned Videosly project in the user's own cloned voice, using private silent VideoExpress clips. A voice MP3 is needed only when a finished clone does not exist.
---

# Make a video from the user's pasted script

The user pastes the complete narration directly into chat. Use it verbatim as the entire spoken script. Do not write or revise narration. The MP3 is only for creating a new voice clone; reuse an existing finished clone when possible.

1. Require the pasted script. Ask for a separate idea only if the user explicitly wants visual direction; never generate narration from it. Ask for a voice MP3 only if there is no reusable completed clone. Establish voice ownership or written permission before cloning. The user handles credentials, sign-in, keys, permissions, consent, Terms, billing and private user screens.
2. Check browser automation and the Videosly MCP. Read videosly_get_guide and videosly_get_usage. Default to about 30 seconds, 9:16, captions on and no music unless the user specifies otherwise. Estimate actual script runtime; never trim a script to fit.
3. Reuse the exact finished CloneVoice clone, including Sugar Voice where that is the user's requested voice. Otherwise use app.clonevoice.ai; the user attaches their MP3 and ticks the terms box. Resolve the numeric ID from the clone result or use a visibly named picker in the same Videosly project. Do not guess IDs or use another/temporary voice. If the exact clone is unavailable, stop and report the blocker.
4. Preserve every script word, punctuation mark and its order. Split into natural scene passages that are exact substrings of the script. Show the segment plan and estimated runtime; wait for approval before recording narration. Do not add hooks, CTAs, transitions or other spoken text.
5. Create one private, silent VideoExpress clip per approved passage. Tag the image and motion prompt with a unique project/shot/take label. Describe visuals only. Disable public gallery sharing before asset creation. Set ratio, Advanced Mode, Video Only (No Sound), and Manual Video Length; leave narration and lip sync off. Preview each accepted clip.
6. Match clips to videosly_find_media results by tag and preview. Select captions/music with videosly_find_options. Assemble one project with passages verbatim and in order, matched clips, the exact CloneVoice voice, ratio, captions, music and a unique idempotency key. Poll videosly_get_video; open and verify narration, scene order, captions and runtime. Edit only the same project. Stop if the exact clone cannot be applied before narration.
7. Return the actual Videosly project link, project ID, voice and duration. Disclose checks that were not possible. Render an MP4 only on request. Leave posting, scheduling and deletion outside this workflow.

See [PLAYBOOK.md](../../../PLAYBOOK.md) for the full workflow and the existing reference files for app controls and recovery.
