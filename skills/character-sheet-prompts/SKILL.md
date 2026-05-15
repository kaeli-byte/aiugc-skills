---
name: character-sheet-prompts
description: Create ready-to-paste image generation prompts for single-character reference sheets, model sheets, turnaround sheets, actor sheets, mascot sheets, creature sheets, expression sheets, or design sheets. Use when the user wants one consistent human, animal, creature, robot, mascot, hybrid, or object character shown from multiple views for future image/video consistency, including requests with reference images.
---

# Character Sheet Prompts

## Overview

Create production-ready prompts for one-character reference sheets. Build a clean model sheet with one consistent subject, neutral background, front/side/back views, shared scale, and optional callouts that improve reproducibility.

This skill creates prompts only. Do not generate the image unless the user explicitly asks for image generation.

## Workflow

### 1. Plan First

Unless the user says "just build it", respond with a light plan before writing the final prompt.

Cover:

- Subject type: human, animal, creature, robot, mascot, object character, or hybrid
- Identity and role: actor, hero, villain, guide, pet, companion, worker, elder, child, etc.
- Sheet format: standard turnaround, three-view actor sheet, five-view production sheet, creature anatomy sheet, stylized model sheet, or expression sheet
- Views: front, 3/4 front, side, 3/4 back, back, portrait views, expression heads, or detail callouts
- Style direction: selected preset or rights-safe descriptive phrasing
- Reference handling: whether `[REFERENCE IMAGE]` should be used as the identity source

End the plan with:

```text
Want me to show the full sheet breakdown first, or shall I build the final prompt now?
```

### 2. Build Immediately When Asked

If the user says "just build it", list 3-5 assumptions and produce the final prompt in the same response.

Default assumptions:

- Standard production character sheet
- One consistent subject
- Five large full-body views: front, 3/4 front, side profile, 3/4 back, back
- Portrait row with front and 3/4 head views when the subject has a face/head
- Facial detail callouts for eyes, chin, hairline, and jawline when relevant
- Neutral warm off-white studio or paper background
- Realistic cinematic production concept art, unless another style is requested
- Minimal title and labels

### 3. Use Reference Images Correctly

If the user supplies or mentions a reference image, treat it as the source of truth for identity, proportions, clothing, palette, markings, accessories, and silhouette.

Include this language in the final prompt:

```text
Use the attached [REFERENCE IMAGE] as the primary identity reference.
Preserve the same face/head shape, body proportions, hairstyle/fur/
markings, clothing, palette, accessories, and overall silhouette across
all views. If some sides are not visible, infer them conservatively from
the visible design.
```

### 4. Write The Final Prompt

When approved, output only:

1. A short intro sentence.
2. The full prompt in a fenced `text` code block.
3. A short usage note.

Use `references/prompt-anatomy.md` for the final prompt structure and sheet-type variations.

## Hard Rules

- Build a reference sheet, not a storyboard or action scene.
- Show one consistent subject. Do not create multiple redesigned variants unless requested.
- Include front, side, and back views.
- Include 3/4 full-body views unless the user explicitly requests a simpler sheet.
- Include front and 3/4 portrait/head views for humanoid, animal, creature, mascot, and robot characters with recognizable faces.
- Include facial detail callouts for eyes, chin, hairline, and jawline when those traits affect identity consistency.
- Keep every main view full body and uncropped.
- Align all main views to the same scale and ground line.
- Preserve the same outfit, anatomy, colors, markings, accessories, and silhouette across all views.
- Keep the background neutral and uncluttered.
- Use English labels only.
- Avoid copyrighted studio, franchise, character, logo, or living-artist names in the final prompt. Rewrite them as descriptive style language.

## Sheet Types

- Standard turnaround: use for most requests; include full-body front, 3/4 front, side, 3/4 back, back, plus portrait and facial detail callouts when the character has a face/head.
- Three-view actor sheet: use only when the user asks for a simpler cinematic human, fashion, costume continuity, or compact reference sheet; include front, side profile, and back, plus front and 3/4 portrait heads.
- Five-view production sheet: use for animation, games, mascots, robots, and complex creatures; include front, 3/4 front, side, 3/4 back, and back.
- Creature or animal sheet: include front, side, back, head close-up, paw/claw/hoof/wing/tail/horn/marking details, and a scale cue if useful.
- Expression sheet: use only when the user asks for emotions or animation readiness; keep the same design across all expression heads.

## Style Handling

Use descriptive visual language rather than protected names.

- For common style requests, read `references/style-presets.md` and adapt the closest preset.
- For custom style requests, rewrite the user's style into a concise descriptive phrase.
- If the user names a copyrighted studio, franchise, character, logo, or living artist, translate it into generic aesthetic attributes in the final prompt.

## Final Quality Checklist

Before delivering any prompt, verify:

- The sheet title is clear and in all caps.
- The subject is defined once as the source of truth.
- Front, side, and back views are included.
- Full-body 3/4 front and 3/4 back views are included unless intentionally simplified.
- Portrait front and 3/4 views are included when the subject has a recognizable face/head.
- Eye, chin, hairline, and jawline callouts are included for face-driven character identity.
- Main views are full body and uncropped.
- All views align to the same scale and ground line.
- Identity, outfit, anatomy, markings, palette, and silhouette are consistent.
- The background is neutral.
- Optional callouts improve reproducibility.
- Style language is descriptive and rights-safe.
- The final answer includes a code block and a short usage note.
