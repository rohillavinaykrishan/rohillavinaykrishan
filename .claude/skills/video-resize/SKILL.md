---
name: video-resize
description: Change the aspect ratio of an existing video with the shot-plan workflow, for example a landscape video to 9:16 for TikTok, Reels or Shorts, or a vertical one to 16:9 for YouTube.
---

Use the `shot-plan` skill for this request. No script or shot plan is needed: resize the video the user provided under `Aspect ratio versions` in that skill's OpenArt execution reference. Carry over everything the user provided, including the video and the ratios or placements they named.

If the `shot-plan` skill is not installed, tell the user to install it with `npx skills add OpenArt-AI/skills --skill shot-plan`.
