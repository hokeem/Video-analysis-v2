# Video Analysis V2 SOP

## Purpose

Analyze short videos with a two-route workflow, then output a directly viewable HTML script table with embedded keyframes.

This skill preserves the old concrete first two steps:
1. download locally
2. extract metadata

Then it switches to the new v2 method:
- first judge whether usable audio information exists
- if yes, use the audio SOP
- if no, switch to the keyframe SOP

---

## Full workflow

1. Download video
2. Extract metadata
3. Audio information judgement
   - 3.1 decide whether usable audio information exists
   - 3.2 audio-sop
   - 3.3 keyframe-sop
4. Visual alignment and output
   - 4.1 frame extraction and frame analysis
   - 4.2 segment-level multimodal integration and adversarial check
   - 4.3 whole-video synthesis
   - 4.4 script-table integration
   - 4.5 HTML rendering and chat delivery
5. Self-evolution after human reference
   - 5.1 trigger condition
   - 5.2 comparison summary
   - 5.3 SOP improvement candidates
   - 5.4 special-pattern summary
   - 5.5 retention rule

---

## Part 1. Download video

### Goal
Download the user-provided short-video URL to a local file before any interpretation.

### Input
- Xiaohongshu / Kwai / TikTok / Reels style link

### Output
- `video.mp4` or equivalent local file

### Rule
Do not analyze title pages, snippets, or descriptions alone. Work from the downloaded local file.

---

## Part 2. Extract metadata

### Goal
Confirm whether the video is ready for v2 analysis.

### Required fields
- duration
- resolution
- video codec
- audio stream exists or not
- audio codec
- audio stream count

### Rule
- If no audio stream exists, skip audio analysis and go directly to `keyframe-sop`.
- If audio exists, continue to Part 3.

---

## Part 3. Audio information judgement

## 3.1 Decide whether usable audio information exists

### Goal
Make one binary judgement:
- `yes`: the video contains usable audio information that helps explain the content
- `no`: the video does not contain usable audio information, so analysis should switch to keyframes

### Core question
Ask only this:

> Does the audio contain enough usable information to help explain what the video is saying, doing, or structuring?

Do not over-design this step.
Do not create multi-route grey zones.
Only decide whether audio information exists in a practically usable way.

### Simple score
Use one compact score:
- `audio_information_score: 0-10`

This score is only used to support the binary judgement.

### How to think about the score
You may consider these factors together, without expanding them into a large scoring system:
- whether there is speech or meaningful event sound
- whether the audio helps explain the content
- whether useful audio covers important parts of the video
- whether the audio can be stably recognized and segmented

### Threshold
- `>= 6` → `audio_information_exists: yes` → go to `audio-sop`
- `< 6` → `audio_information_exists: no` → go to `keyframe-sop`

### Direct no-audio-information rules
Do not bother scoring in these cases. Go directly to `keyframe-sop`:
- no audio stream
- full-video BGM only
- only weak environment noise with no explanatory value
- severe distortion, masking, or clipping makes audio unusable
- audio exists but does not help explain the video content

### Mandatory output of Step 3.1
Always output this decision block:
- `audio_information_score: x/10`
- `audio_information_exists: yes | no`
- `reason: one short sentence`
- `selected_route: audio-sop | keyframe-sop`

---

## 3.2 audio-sop

### Goal
Use audio as the main analysis backbone.

### When to use
Use this route only when Step 3.1 decides that usable audio information exists.

### Applicable content types
- voiceover-led short videos
- monologues
- dialogues
- interview clips
- commentary / explanation clips
- videos where spoken audio materially drives structure or meaning

### Step 1. Whole-audio understanding
Before segmentation, build a reversible whole-audio hypothesis.

### Must output
- main hypothesis
- alternate hypothesis
- uncertainties

### Analyse these layers
1. What is the audio source profile?
   - human speech
   - single voiceover
   - dialogue
   - environment sound
   - animal-like sound
   - object-like sound
   - human imitation of animal/object
   - mixed field

2. What is the overall audio form?
   - single-speaker news voiceover
   - monologue
   - two-person dialogue
   - multi-person dialogue
   - interview clip
   - misleading imitation clip
   - mixed structure

3. How many stable sources exist?
   - 1 stable speaker
   - 2 stable speakers
   - 1 speaker + imitation
   - unstable multi-source

### Step 2. Timestamped audio segmentation
Convert the full audio into a structured, time-aligned segment list.

### Segmentation rule
- Voiceover / monologue: use one complete sentence or one complete information unit
- Dialogue: use one complete exchange round
- Important non-speech audio: create standalone segments when they affect interpretation

### Each segment should record
- segment_id
- start
- end
- duration
- segment_type
- speaker_or_source
- text
- summary
- confidence
- hypothesis_note

### Anti-error rule
The whole-audio judgement is provisional only.
If later segment evidence conflicts with it, revise the whole-audio hypothesis instead of forcing later analysis to fit the first guess.

### Output
- a complete structured audio timeline

This timeline is the segmentation basis for Part 4.1 and Part 4.2.

---

## 3.3 keyframe-sop

### Goal
When audio does not carry usable information, switch the analysis backbone to keyframes and visual structure.

### When to use
Use this route when:
- there is no audio stream
- the video is BGM-only
- the audio is unusable
- the audio does not materially help explain the content
- Step 3.1 selects `keyframe-sop`

### Core principle
Do not pretend weak audio is analytically useful.
When audio information does not exist, use visual changes as the segmentation backbone.

### Step 1. Whole-video visual scan
First inspect the whole video and judge what primarily carries meaning.

Possible primary carriers:
- action demonstration
- subtitle / text-card explanation
- product display
- reaction / expression
- visual rhythm / editing rhythm
- before-after comparison
- screen recording / UI operation

### Step 2. Visual segmentation
Segment the video by visual structure, not by audio.

Primary segmentation signals:
- scene change
- action change
- camera / shot change
- subtitle or text-card change
- object state change
- product state change
- screen-state change

### Each segment should record
- segment_id
- start
- end
- keyframe_start
- keyframe_end
- visual_structure_role

### Recommended `visual_structure_role` values
- hook
- setup
- demo
- comparison
- reaction
- proof
- CTA
- ending

### Step 3. Keyframe extraction
For each segment, keep at least:
- one chosen start frame
- one chosen end frame

If necessary, also keep:
- one meaningful middle frame for critical action or state change

### Step 4. Segment-level visual analysis
For each segment, analyse:
- visual description
- main subject / action
- shot / camera angle
- scene / props
- visible text or screen text
- segment role in the overall structure

### Audio handling rule in keyframe-sop
Do not produce detailed transcript-like output.
Only record one short audio status when useful, such as:
- `no usable audio information`
- `BGM only`
- `audio not used for structural analysis`

### Output
- a complete visual-first segment structure with keyframes

This structure becomes the segmentation basis for Part 4.1 and Part 4.2.

---

## Part 4. Visual alignment and output

## 4.1 frame extraction and frame analysis

### Goal
Extract representative frames for each segment and convert them into usable visual observations.

### If the route is `audio-sop`
Use default frame points around each segment:
- `start`
- `start + 0.3s`
- `start + 0.8s`
- `end - 0.2s`

### If the route is `keyframe-sop`
Use visual sampling points such as:
- segment start frame
- visually meaningful midpoint if needed
- segment end frame

### Required steps
- extract candidate frames for the current segment
- analyse each candidate frame using `references/frame-analysis-guide.md`
- choose one representative start frame and one representative end frame
- keep their structured frame analyses for the next step

### Required selected outputs
- one chosen start-frame image
- one chosen end-frame image
- start-frame analysis
- end-frame analysis

These become the default visual evidence passed into Part 4.2 and the final HTML table.

### Reference
- `references/frame-analysis-guide.md`

---

## 4.2 segment-level multimodal integration and adversarial check

### Goal
Integrate ordered evidence into one stable explanation of what the segment is doing.

Use these inputs in order:
1. start-frame analysis
2. segment audio information when available
3. end-frame analysis

### Required steps
- build an ordered evidence chain: `start state -> audio event -> end state`
- form one segment hypothesis about what the segment is doing
- check whether start-frame, audio, and end-frame evidence support the same interpretation
- classify the result as `consistent`, `weakly_consistent`, or `inconsistent`
- if the result is `inconsistent`, trigger targeted frame re-sampling and re-evaluate

### Re-sampling priority
When the current end frame does not support the audio meaning or segment hypothesis:
- first sample additional frames before the current end frame
- if needed, add a middle transition frame
- if the start state is unclear, adjust the start-side sampling

### Rule
Do not force an explanation when ordered evidence is inconsistent.
Prefer targeted re-sampling over over-explaining.

### Typical inconsistency signals
- the audio describes people, actions, or objects that the selected end frame does not support
- the start frame and end frame appear to belong to different narrative moments with no clear transition
- the audio implies a result or reaction that the visual evidence does not show
- the selected frame misses the actual information carrier such as subtitle, label, product detail, popup, or result screen

### Output expectation
For each segment, produce at least:
- ordered evidence chain
- segment hypothesis
- consistency result
- re-sampling decision when needed

---

## 4.3 whole-video synthesis

### Goal
After segment-level analysis is complete, produce one concise whole-video summary.

### Input
Use the validated segment hypotheses and keep important concrete details.
Do not ignore the sequence of segments.

### Required task
Summarize the full video with this simple frame:
- who
- in what situation
- did what
- got what result

### Rule
- keep the summary concise
- preserve the video's key concrete details
- do not collapse the whole video into a vague topic label
- if the video contains a clear turn, reaction, or result, include it in the summary

### Output expectation
Produce:
- `whole_video_summary`: one short paragraph or 1-2 sentences

A good summary should still make sense to someone who has not seen the video.

---

## 4.4 Script-table integration

### Goal
Integrate all completed segment analyses into one final script table.

### Rule
This step does not create new analysis. It only organizes already-validated segment results.

### Final required outputs
Produce exactly these two final outputs:
- `whole_video_summary`
- `script_table`

The final deliverable must also retain the original video link as source context.

### Script-table backbone rule
- In `audio-sop`, use the audio timeline as the segment backbone.
- In `keyframe-sop`, if a usable audio timeline still exists, keep using segment-level timing consistently; otherwise use the visual/keyframe timeline.
- carry the `whole_video_summary` forward with the segment results

### Fixed script-table columns
| 视频链接 | 时间 | 画面内容 | 动作 | 关键对白/旁白 |
|---|---|---|---|---|

### Column source rules
- `视频链接`: use the original source URL of the analyzed video. Keep it visible in the final script table so the result can always be traced back to the source.
- `时间`: use the segment start/end timing, preferably from the audio segmentation when available.
- `关键对白/旁白`: use the original transcript content of the segment as the source, and present it in **Chinese** as a faithful translation without changing the original meaning.
- `画面内容`: describe what is visually presented in the segment as a whole, based on audio meaning plus start/end frames and any supplemental frames when needed.
- `动作`: describe what changes or actions happen across the segment, based on audio meaning plus start/end frame change and any supplemental frames when needed.

### Dialogue / voiceover rule
For `关键对白/旁白`:
- keep the original information unchanged
- translate faithfully into Chinese
- do not summarize instead of translating
- do not inject interpretation into the dialogue field
- when the speaker can be identified, mark the speaking subject explicitly, such as `男：...` / `女：...`
- if the source is narration or voiceover, label it explicitly, such as `旁白：...`
- if speaker identity is uncertain, use a neutral label such as `人物A：...` rather than guessing

### Writing split rule
- `画面内容` answers: what is shown in this segment overall
- `动作` answers: what happens or changes in this segment

---

## 4.5 HTML rendering and chat delivery

### Fixed final output standard
The v2 skill must end with one directly viewable HTML deliverable, not only markdown.

### Required files
- `script_table.html`
- `script_table.json`
- `selected_frames/`
- `selected_frames_end/`

### HTML composition rule
The HTML deliverable must clearly contain both final outputs in the same page:
1. `whole_video_summary`
2. `script_table`

### HTML requirements
- show the `whole_video_summary` near the top of the page
- show the `script_table` below the summary
- the final table must use the five-column format defined in Part 4.4, including the source video link
- images must be directly visible inside the HTML when visual references are included
- do not only provide local image paths
- if segment frames are displayed, each segment should show:
  - start frame
  - end frame
- the page should remain readable as a single deliverable
- include the selected route near the top of the output

### Display rule
Internal analytical fields may still exist during processing, but they do not need to be exposed in the final displayed HTML.
The final user-facing HTML should focus on the summary plus the four-column script table.

### Chat delivery rule
If the user asks to see the result or asks to send it to the group, return the generated `script_table.html` to the current chat directly so the group can view it immediately.
Do not stop at a local file path.

---

## Part 5. Self-evolution after human reference

## 5.1 trigger condition

Trigger this pass when the workflow has already completed one analysis and the human then provides a good reference, corrected version, or better human-made case for the same or highly similar video.

## 5.2 comparison summary

Do not jump directly into editing the skill.
First compare:
- the agent's own output
- the human reference

Then write one short difference summary:
- where the gap is largest
- whether the gap is caused by SOP weakness or by a special video pattern

## 5.3 SOP improvement candidates

If the gap is caused by general workflow weakness, output `1-3` reusable improvement candidates.
Each candidate should include:
- `problem`
- `failure_cause`
- `improvement_action`
- `applies_when`
- `sop_target`

Use `references/evolution-rules.md` as the target format.

## 5.4 special-pattern summary

If the gap is caused by a special class of videos, output at most `1` pattern summary.
The summary should include:
- `pattern_name`
- `video_type`
- `core_features`
- `recommended_strategy`
- `common_mistakes`
- `output_note`

Use `references/special-video-patterns.md` as the target format.

## 5.5 retention rule

Do not retain everything.
Only retain:
- repeatable SOP improvements
- repeatable special video patterns

Do not retain:
- one-off wording preferences
- one-off story details
- accidental corrections that do not generalize

When the human explicitly asks to update the skill or references, write the confirmed result into the proper reference file.
Without explicit confirmation, keep the result as a comparison summary only.

---

## One-sentence definition

This v2 skill keeps the old concrete download and metadata steps, judges only whether usable audio information exists, then routes the video into either an audio SOP or a keyframe SOP, finishes by delivering a directly viewable HTML script table with embedded start/end keyframes, and after human comparison can extract reusable evolution rules and special-pattern summaries.
