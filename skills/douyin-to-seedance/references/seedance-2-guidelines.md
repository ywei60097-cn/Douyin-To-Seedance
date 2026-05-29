# Seedance 2.0 Prompt Guidelines

This reference summarizes the practical prompt rules for Seedance 2.0 work. When the user supplies official guides, treat those as higher priority and update this reference if needed.

Official documentation entry points provided by the user:

- Doubao Seedance 2.0 series tutorial: https://www.volcengine.com/docs/82379/2291680?lang=zh
- Doubao Seedance 2.0 prompt guide: https://www.volcengine.com/docs/82379/2222480?lang=zh
- Video generation tutorial / Seedance SDK examples: https://www.volcengine.com/docs/82379/2298881?lang=zh

## Core Formula

Write prompts in this order:

1. Output format: duration, orientation, quality target
2. Subject: who/what, appearance, wardrobe, props, product details
3. Action: exact choreography and timing
4. Scene: location, background, time, light, atmosphere
5. Camera: framing, lens feel, camera movement, edit rhythm
6. Style: realism level, genre, color palette, texture
7. Audio/text: voiceover, ambient sound, music mood, captions, on-screen text
8. Constraints: keep continuity, avoid artifacts, avoid extra characters/text/logos unless requested

## Prompt Style

- Use one coherent paragraph or a structured shot list. For multi-shot prompts, use time-coded bullets.
- Prefer physically plausible motion and specific camera verbs.
- Put the most important continuity constraints near the beginning and end.
- Avoid asking for too many unrelated scene changes in one 15s prompt.
- For UGC-style Douyin replication, keep the camera language informal: handheld phone camera, natural indoor light, quick cuts, native vertical framing.
- For polished ad replication, specify product-safe details: clean reflections, controlled highlights, readable package, no distorted labels.

## Useful Camera Language

- close-up, medium shot, wide shot, over-the-shoulder, POV, top-down, macro
- handheld tracking, slow push-in, pull-back reveal, whip pan, snap zoom, orbit, dolly left/right
- match cut, jump cut, speed ramp, rack focus, shallow depth of field

## Segment Template

```text
Vertical 9:16 video, [duration] seconds. [Subject continuity]. [Timecoded action beats]. [Scene and lighting]. Camera: [framing and movement]. Style: [visual style]. Audio/text: [voiceover/music/captions]. Constraints: preserve [source-specific traits], avoid [unwanted changes].
```

## Negative Constraints

Use concise negatives when helpful:

- no extra people, no extra limbs, no face morphing
- no unreadable or random text, no fake brand marks unless requested
- no sudden scene change, no inconsistent wardrobe, no product deformation
- avoid overly cinematic look if source is UGC; avoid shaky footage if source is polished
