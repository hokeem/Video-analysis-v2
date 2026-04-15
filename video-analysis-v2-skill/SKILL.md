---
name: video-analysis-v2-skill
description: Two-route short video analysis workflow for Xiaohongshu/Kwai/TikTok/Reels links. Use when analyzing short videos from a URL and the desired final output is an embedded HTML script table published back to chat. This version keeps the concrete setup and download steps, then switches to v2: judge whether usable audio information exists, route into audio-sop or keyframe-sop, align frames by the selected route, and output a script_table.html with embedded start/end keyframes.
---

# Video Analysis V2 Skill

Use this skill for short-video analysis when the user wants a **directly viewable HTML script table** with each segment aligned to embedded keyframes.

## Core rule

Do not start with uniform frame sampling.

Keep the concrete setup and download steps, then switch to the v2 workflow:
1. Download video locally.
2. Extract metadata.
3. Judge whether usable audio information exists.
4. Route the analysis into one of two paths:
   - `audio-sop`
   - `keyframe-sop`
5. Build segment structure according to the selected route.
6. Sample frames around route-level segments.
7. Output an HTML script table with embedded start/end keyframes.

## Setup / prerequisites

Before using this skill on a new machine or environment, verify local dependencies first.

Minimum required tools:
- `yt-dlp`
- `ffmpeg`
- `python3`

Recommended ASR path:
- Prefer OpenAI Whisper API when `OPENAI_API_KEY` is available.
- If Whisper API is unavailable, stop and explicitly report that the v2 pipeline cannot be fully completed.

Debian/Ubuntu example:

```bash
apt-get update
apt-get install -y ffmpeg python3 python3-pip
pip3 install -U yt-dlp
```

Verification:

```bash
yt-dlp --version
ffmpeg -version
python3 --version
```

## Fixed workflow

### Part 1. Download video
Download the source link locally first.

### Part 2. Extract metadata
Collect duration, resolution, codecs, and audio-stream presence.

### Part 3. Audio routing analysis
Read `references/audio-first-sop-v2.md` and follow it strictly.

### Part 4. Visual alignment
Read `references/audio-first-sop-v2.md` and follow its route-specific frame-selection and segment-alignment rules.

## Fixed final output

The fixed final output for this skill is **not** markdown.

It must produce and return:
- `script_table.html`
- `script_table.json`
- `selected_frames/`
- `selected_frames_end/`

The HTML file must:
- embed images directly in the table
- show **start frame + end frame** for each segment
- indicate which route was selected
- be viewable without manually opening local image paths
- be sent back to the current chat when the user asks to see or receive the result

## Read this reference

- `references/audio-first-sop-v2.md`: the full v2 operating procedure, including route selection, route-specific analysis rules, and fixed HTML output standard
- `references/frame-analysis-guide.md`: frame-level image analysis and start-end frame comparison rules used by both routes
- `references/evolution-rules.md`: confirmed reusable SOP-level improvements learned from case comparison
- `references/special-video-patterns.md`: reusable special-pattern cards for non-default video structures

## Output expectation

The final HTML table should default to these columns:

| 时间段 | 路由 | 脚本结构 | 句式理解 | 台词/音频线索 | 参考画面（首帧 / 尾帧） | 画面描述 | 镜头/机位 | 主体/动作 | 场景/道具 |
|---|---|---|---|---|---|---|---|---|---|

## Self-evolution rule

When one interaction completes this loop:
1. the agent analyzes the original video first
2. the human provides a good human reference or corrected example afterward

trigger a self-evolution pass.

The self-evolution pass must do two things only:
- extract `1-3` reusable SOP improvement candidates
- extract `0-1` reusable special-pattern summary

Do not auto-edit the skill immediately from a single case unless the human explicitly asks.
First summarize what was learned.
If the human confirms it should be retained, then write the stable result into:
- `references/evolution-rules.md` for SOP-level improvements
- `references/special-video-patterns.md` for special video classes

Do not memorize one-off wording changes as evolution.
Prefer method improvements, segmentation improvements, speaker-attribution improvements, frame-selection improvements, multimodal-consistency improvements, and whole-video-structure improvements.

## Operational rule

If the user asks to “发到群里” or “直接给我看”, do not stop at file paths. Return the generated `script_table.html` to the current chat.
