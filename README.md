# Douyin To Seedance

Codex skill for converting Douyin short-video links, downloaded videos, screenshots, or creator briefs into Seedance 2.0 prompts.

The skill prioritizes embedded prompt extraction when a tutorial video already displays usable prompt text, then provides cleaned and optimized Seedance-ready versions.

## Contents

- `skills/douyin-to-seedance/SKILL.md` - main workflow and trigger instructions
- `skills/douyin-to-seedance/references/douyin-analysis-template.md` - Douyin video analysis and embedded prompt extraction template
- `skills/douyin-to-seedance/references/seedance-2-guidelines.md` - Seedance 2.0 prompt construction guidance
- `skills/douyin-to-seedance/references/output-format.md` - standard response format

## Key Rules

- Prefer source prompt reconstruction when the video contains embedded tutorial prompt text.
- Preserve placeholders such as `@图片1`, city names, product details, material details, logos, venue names, and timing notes.
- Split source videos longer than 15 seconds into multiple Seedance-ready scripts.
- Clearly label observed, user-provided, inferred, and uncertain details.
