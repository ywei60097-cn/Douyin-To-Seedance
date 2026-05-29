---
name: douyin-to-seedance
description: Convert Douyin/TikTok-style short-video links, downloaded videos, frame descriptions, or creator briefs into Seedance 2.0 prompts. Use when the user provides a Douyin short-video URL or asks to reverse-engineer,拆解,复刻,仿拍,改写, or generate Seedance prompts from short-video content, including splitting videos longer than 15 seconds into multiple Seedance-ready scripts.
---

# Douyin To Seedance

## Overview

Transform a Douyin short video into a reproducible Seedance 2.0 production plan: content diagnosis, shot breakdown, duration-aware script segmentation, and copy-ready prompts.

Keep outputs practical. The user usually wants prompts they can paste into Seedance, not a long theory essay.

## Workflow

1. Confirm available input:
   - If the link/video can be accessed, analyze the visible content directly.
   - If the link cannot be accessed, ask the user for one of: downloaded video file, screenshots/keyframes, transcript/captions, or a brief description. Do not pretend to have watched inaccessible content.
   - If only a concept is provided, produce a best-effort prompt and label it as inferred.
2. Extract the source-video facts:
   - duration, aspect ratio, language, on-screen text, captions, voiceover, music/SFX
   - characters/subjects, setting, props, wardrobe, product/brand, camera angle, camera movement
   - action beats, transitions, pacing, hook, payoff, CTA, mood, visual style
3. Check for embedded prompts or tutorial text before rewriting:
   - If the video visibly contains a Seedance prompt, Midjourney prompt, camera prompt, parameter list, or tutorial script, prioritize extracting and reusing that text.
   - Produce two versions when possible: `source prompt reconstruction` and `Seedance optimized version`.
   - If extraction is incomplete, mark confidence and missing/uncertain spans instead of silently replacing them with guesses.
   - Preserve source variables and placeholders exactly when visible, including `@图片1`, `@视频1`, product names, city names, venue names, material details, logos, timing notes, and bracketed replacement instructions.
   - Do not replace specific source constraints with generic wording. For example, keep `厦门老城区巷弄骑楼`, `移动电源产品细节`, `铜版纸肌理`, and `画面留0.5秒` if they appear in the source.
   - Only rebuild from visual analysis when no usable embedded prompt exists or the text is unreadable.
4. Segment by Seedance length:
   - For videos up to 15s: produce one complete Seedance prompt.
   - For videos longer than 15s: split into multiple scripts, each <=15s, preserving narrative continuity.
   - Prefer natural story beats over equal time slices. Keep a hook, development beat, and payoff where possible.
   - For long narrative ads, identify the fixed motif first: recurring camera position, hero prop, repeated composition, time passage, emotional arc, product reveal, and final brand memory point. Segment by emotional beats, not by equal timestamps.
5. Convert each segment to Seedance 2.0 prompt language:
   - Use concrete nouns and verbs. Avoid vague adjectives without visual anchors.
   - Specify subject, action, scene, camera, lighting, style, rhythm, audio, text/subtitle needs, and negative constraints.
   - Preserve source composition and movement when the user asks for close replication.
   - When an embedded source prompt exists, preserve its core structure and rewrite only to fix OCR errors, clarify timing, add missing constraints, or split into <=15s chunks. Any semantic substitution must be stated in a short difference note.
6. Deliver the result using the standard output structure in `references/output-format.md`.

## Reference Loading

Read only what is needed:

- `references/douyin-analysis-template.md`: use when analyzing a real short-video link, downloaded video, transcript, or screenshots.
- `references/seedance-2-guidelines.md`: use when writing or revising Seedance 2.0 prompts.
- `references/output-format.md`: use before finalizing any user-facing answer.

## Access And Evidence Rules

- Distinguish `observed`, `provided by user`, and `inferred` details.
- If relying on screenshots or a transcript instead of video playback, say so briefly.
- If the video itself displays a prompt, explain whether the output is extracted, reconstructed, or visually rebuilt.
- If no embedded prompt exists, state that the prompt is visually rebuilt from observed frames and list the evidence level.
- If music or voiceover is not available, write visual prompts first and mark audio as optional/recommended.
- If a prompt would recreate a private person too specifically, generalize identity while preserving public-facing creative structure.
- Keep copyrighted song lyrics out of generated prompts unless the user provides very short allowed excerpts; otherwise describe the music mood.

## Prompt Quality Checklist

Before final output, check that every Seedance prompt includes:

- duration target and orientation
- clear subject identity and continuity notes
- action choreography with beginning/middle/end
- scene, props, wardrobe, color, lighting, and texture details
- camera framing, lens feel, movement, and transition
- sound/voiceover/on-screen text instructions when relevant
- negative constraints for unwanted artifacts or deviations
- a short rationale explaining what the prompt preserves from the source

If any item is unknown, either infer conservatively and label it, or ask for the missing artifact only when the prompt would otherwise be unusable.
