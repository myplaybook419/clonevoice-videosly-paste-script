# Make a narrated video from a pasted script

The deliverable is one editable Videosly project with the user's exact narration script, spoken in their own cloned voice. The user pastes the script directly into chat. The MP3 is only needed to create a new voice clone; reuse a finished clone when available. VideoExpress supplies private silent shots, and Videosly assembles the clips, cloned voice and captions.

## 1. Collect the inputs
Require the complete script pasted as text. Do not ask for a separate video idea or write narration from a topic. If no suitable completed CloneVoice voice exists, also require an MP3 of the user's voice. Honor supplied preferences. Defaults are about 30 seconds, 9:16, captions on and no music. Estimate the spoken runtime; never shorten or truncate the script to fit. If the user's requested duration conflicts with the script, explain the estimate and ask how to proceed.

Check browser automation and Videosly MCP in the current chat. Read videosly_get_guide and videosly_get_usage; inspect current tool schemas and limits. Ask only for missing inputs or ownership/permission clarification. The user handles sign-in, credentials, codes, keys, permissions, consent, Terms, billing and user screens privately.

## 2. Reuse or create the voice
Reuse a completed clone of this speaker in CloneVoice My Voices. If one is missing, use app.clonevoice.ai and have the user attach their MP3 and tick the terms box. Record the exact clone name and visible nonsecret numeric ID; Videosly direct generation uses clonevoice:<numeric id>, not the uuid. Apply only the requested clone. If the picker exposes Sugar Voice by name, choose it in the same project. If the intended clone cannot be applied without a different/temporary narrator, stop and report the blocker.

## 3. Preserve and approve the script
The pasted script is the full and exact narration. Do not revise, paraphrase, expand, shorten or add any spoken words. Preserve punctuation and order. Divide it into natural scene passages that are exact substrings of the original. Show the passage list and estimated runtime to the user before creating voiceovers or videos. Wait for approval of segmentation. Never let visual prompts or a generated story add words to the spoken script.

## 4. Make private silent clips
Use app.videoexpress.ai to create one silent clip for each approved passage. Start both image and motion prompts with the same unique project, shot and take tag. Prompts describe visuals only. Disable public gallery sharing before creating any image or video. Set the requested ratio, Advanced Mode, Video Only (No Sound), and Manual Video Length. Turn narration and lip sync off. Preview each accepted take and record its tag and ID.

## 5. Assemble in Videosly
Call videosly_find_media {"source":"videoexpress"} and map accepted clips by their unique tags; preview each match. Choose captions and music with videosly_find_options. Assemble one project in passage order using the exact approved narration passages, matched silent clips, the requested CloneVoice narrator, ratio, captions and music. Use a unique idempotencyKey. Do not start with a temporary narrator. If the voice connection or picker cannot supply the exact clone, stop before voice generation.

Poll videosly_get_video at pollAfterSec. Reconcile timeouts before retrying; use one project at a time. On ready, open the project and verify the narration against the original script, scene order, captions, actual duration and requested clone. Apply fixes only on the same videoId. If a browser fallback is needed for one unsupported operation, return to MCP on that same project.

## 6. Deliver
Return the real player or project link, project ID, exact voice and actual duration where available. Disclose checks that remain unverified. Render an MP4 only if the user asks. Leave posting, scheduling and deletion outside this workflow.
