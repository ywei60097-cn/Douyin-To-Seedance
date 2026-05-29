# Output Format

Use this structure for final user-facing responses.

## If Video Was Analyzed

````markdown
**视频拆解**
来源状态：已观看/基于用户上传/基于截图/基于描述/无法访问，以下为推断
时长与分段：原视频约 X 秒，拆为 N 段，每段 <=15 秒
核心复刻点：一句话总结 hook、视觉风格、动作和镜头
内嵌提示词：有/无；提取方式；置信度；是否有缺失
长片母题：固定视角/核心道具/时间流逝/情绪弧线/产品角色

**分镜表**
| 段落 | 时长 | 画面/动作 | 镜头 | 音频/字幕 | 复刻目的 |
|---|---:|---|---|---|---|

**原提示词复原版**
说明：仅在视频中存在可读提示词时输出。保留原文结构；无法确认的词用 `[不清晰]` 标出。
```text
[reconstructed source prompt]
```

**Seedance 2.0 提示词**
说明：这是基于原提示词/画面拆解整理后的可直接使用版本。
1. 片段 1（X 秒）
```text
[copy-ready prompt]
```
建议参数/备注：比例、风格、可选参考图/视频、需要用户补充项

2. 片段 2（X 秒）
```text
[copy-ready prompt]
```

**可选优化**
- 如果想更像原片：补充/上传这些素材
- 如果想更商业化：可替换的表达方向

**与原提示词的差异**
- 保留：原文中的关键变量、占位符、城市/产品/材质/镜头约束
- 修改：为了 Seedance 可执行性而压缩、拆分或补充的内容
- 不确定：无法识别或需要用户确认的文字
````

## If Link Is Inaccessible

````markdown
我现在无法直接读取这个抖音链接的视频内容，所以不能声称已经看过原片。

你可以发我任意一种材料，我就能按同一框架输出 Seedance 2.0 提示词：
- 下载后的视频文件
- 3-8 张关键帧截图
- 原视频字幕/口播文案
- 你对画面和节奏的简短描述

先给你一个基于现有信息的占位拆解模板：
[template]
````

## Tone

Be direct and production-oriented. Use Chinese by default unless the user asks for English prompts. Keep explanations short; put the most value into the copy-ready prompts.
