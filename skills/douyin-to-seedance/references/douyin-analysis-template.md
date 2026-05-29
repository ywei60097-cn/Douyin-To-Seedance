# Douyin Analysis Template

Use this reference to turn a Douyin/TikTok-style video into structured creative facts before writing Seedance prompts.

## Source Intake

Capture:

- Source: URL, uploaded file, screenshots, transcript, or user description
- Access status: watched directly / extracted from file / based on screenshots / inferred
- Duration: exact if available, estimated if not
- Orientation: vertical 9:16 unless evidence says otherwise
- Language: spoken language, captions, on-screen text
- Commercial intent: entertainment, product ad, tutorial, story, vlog, transformation, comparison, challenge, meme, or other

## Embedded Prompt Extraction

Before writing any new prompt, inspect the video for existing prompt text.

Capture:

- Prompt visibility: full / partial / unreadable / absent
- Extraction method: OCR, manual reading from frames, user-provided transcript, or inferred from visuals
- Confidence: high / medium / low
- Source text type: Seedance prompt, image prompt, camera prompt, parameter list, subtitle tutorial, or caption
- Missing spans: mark with `[unclear]` or `[missing]`
- Exact variables/placeholders: preserve tokens such as `@图片1`, `@视频1`, `【替换为...】`, city names, products, materials, logo/brand terms, venue names, and final timing instructions

Decision rule:

- If an embedded prompt is readable, reuse it as the primary source and produce an optimized version.
- If only part is readable, preserve readable clauses and fill gaps from visual analysis, clearly marking reconstructed parts.
- If the text is unreadable, state that the final prompt is visually rebuilt from frames.
- If a detail is visible in the prompt but not obvious in the frame, trust the prompt and keep it. Do not drop product details, material details, or placeholders just because they are small on-screen.
- If optimizing, keep a `difference note` listing removed, generalized, or added details.

For prompt-heavy tutorial videos, prioritize enlarging/cropping the text area, sampling multiple frames, and checking whether the creator caption/description duplicates the prompt.

## Beat Sheet

Make a compact beat sheet with rows:

| Timecode | Visuals | Action | Camera | Text/Audio | Purpose |
|---|---|---|---|---|---|

Use 2-5 second beats for dense short-form videos. Use fewer rows for simple clips.

## Visual Extraction

Look for:

- People: number, approximate age range, styling, pose, expression, continuity identifiers
- Products/objects: exact placement, use, texture, color, packaging, reflections
- Scene: location, background depth, time of day, weather, practical lights
- Motion: subject movement, object movement, interaction, gesture, facial timing
- Camera: shot size, angle, lens feel, handheld/stabilized, pan/tilt/dolly/zoom/orbit/POV
- Editing: cuts, speed ramps, match cuts, text pop-ins, split screen, before/after reveal
- Style: documentary, cinematic, UGC, beauty ad, food macro, street interview, comedy skit, fantasy, tutorial

## Narrative Diagnosis

Identify:

- Hook: what happens in the first 1-3 seconds
- Tension: what question or expectation keeps attention
- Payoff: final reveal, punchline, result, product benefit, or CTA
- Repeatable format: the structural idea that can be reused without copying unnecessary details

## Long Narrative Ad Pattern

Use this for videos longer than 45 seconds, especially emotional brand ads, family stories, product films, or one-location stories.

Extract:

- Fixed motif: repeated POV, static frame, hero prop, location, product, or visual metaphor
- Time progression: child to adult, morning to night, meal to meal, seasons, life stages, or repeated rituals
- Character arc: who changes, what conflict appears, what reconciliation or product benefit resolves it
- Product role: background prop, emotional trigger, functional helper, final reveal, or brand memory point
- Composition continuity: camera position, frame-within-frame, lighting transition, table/room layout, recurring object placement
- Compression plan: how to condense the long story into <=15s segments without losing the emotional logic

When the video uses a fixed camera position, preserve that position as a high-priority constraint. For example: "camera stays inside microwave looking outward through the open door" is more important than secondary props.

## Segmentation Rules

Seedance output target is at most 15 seconds per prompt.

- 0-15s source: one prompt.
- 16-30s source: two prompts.
- 31-45s source: three prompts.
- Longer videos: continue in 10-15s story units, but for narrative ads prefer 4-8 emotional beats over many tiny timestamp slices.

Prefer segment boundaries at cuts, scene changes, before/after reveals, dialogue turns, or major action beats. Include continuity notes between segments.
