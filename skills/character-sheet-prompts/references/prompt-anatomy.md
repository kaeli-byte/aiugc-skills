# Character Sheet Prompt Anatomy

Use this structure when building the final image generation prompt.

## Overall Format

- Aspect ratio: landscape 16:9 or 4:3 unless the user requests otherwise
- Background: clean off-white, pale gray, warm paper, or neutral studio backdrop
- Layout: centered production design sheet
- Subject count: one primary subject
- Purpose: consistency reference for future image or video generation

## Required Zones

### Header

- Centered title in all caps
- Optional subtitle describing role, age, species, or sheet type
- Thin border or simple production-design framing if appropriate

Example:

```text
MAIN ACTOR (YOUNG) - CHARACTER TURNAROUND SHEET
```

### Main Turnaround

The central area contains 5 full-body views of the exact same subject by default.

Default view set:

1. Front view
2. 3/4 front view
3. Side profile
4. 3/4 back view
5. Back view

For a compact cinematic actor sheet, use three large views only when the
user asks for a simpler layout:

1. Front view
2. Side profile
3. Back view

Rules:

- Same height and scale across all views
- Same ground line under the feet/paws/base
- Neutral pose with arms relaxed unless anatomy requires another pose
- Full body visible with no cropping
- Consistent clothing, fur, markings, hair, accessories, and proportions

### Portrait Views

For characters with recognizable faces or heads, include portrait panels
above or beside the main turnaround:

- Front portrait/head view
- 3/4 portrait/head view
- Optional side head profile if silhouette or hairstyle matters

Keep portrait views consistent with the full-body views. Match the same
face shape, eye shape, brow, nose, mouth, chin, jawline, hairline, hair,
skin/fur/surface texture, palette, and accessories.

### Detail Callouts

Use optional callouts only when they help reproduce the character:

- Head close-up
- Eye detail close-up
- Chin detail close-up
- Hairline detail close-up
- Jawline detail close-up
- Expression row
- Hands, paws, claws, hooves, wings, tail, horns, ears, or mechanical parts
- Fabric, armor, jewelry, scars, tattoos, markings, fur pattern, color swatches
- Signature prop

Do not let callouts compete with the main turnaround.

### Notes Panel

Optional short labels can define the character for model consistency:

- Age or life stage
- Build or body type
- Height impression
- Posture
- Face or head shape
- Hair, fur, skin, or surface
- Outfit and accessories
- Palette
- Defining silhouette

Keep labels concise. Avoid paragraph blocks inside the generated image.

## Final Prompt Template

```text
Create a single polished character reference sheet in landscape format.

TITLE:
"[CHARACTER NAME OR ROLE IN ALL CAPS]"

SHEET PURPOSE:
Design a clean production-ready character sheet that can be used as a
consistency reference for future image and video generation. This is not
a storyboard and not an action scene.

SUBJECT:
[Describe the character in one compact source-of-truth paragraph:
species/type, age or life stage, gender if relevant, build, face/head,
hair/fur/skin/surface, clothing or markings, palette, accessories,
posture, personality impression, and any essential props.]

[If a reference image is used:
Use the attached [REFERENCE IMAGE] as the primary identity reference.
Preserve the same face/head shape, body proportions, hairstyle/fur/
markings, clothing, palette, accessories, and overall silhouette across
all views. If some sides are not visible, infer them conservatively from
the visible design.]

LAYOUT:
- Clean neutral off-white studio background
- Thin production-design border
- Centered title at the top in all caps
- Main turnaround views across the center
- Portrait/head views grouped above or beside the main turnaround when
  the character has a recognizable face/head
- All main views aligned to the same ground line
- Same scale and height across every view
- Full body visible in every main view, with no cropped head, feet,
  tail, ears, wings, clothing, or defining props

MAIN TURNAROUND VIEWS:
1. FRONT VIEW:
   Full-body front view, neutral stance, arms relaxed, face visible,
   all outfit/anatomy details clearly readable.
2. 3/4 FRONT VIEW:
   Full-body three-quarter front view, same scale and stance, showing
   facial structure, chest/front silhouette, and side depth.
3. SIDE PROFILE:
   Full-body side view, same exact proportions and outfit/markings,
   neutral posture, silhouette clearly readable.
4. 3/4 BACK VIEW:
   Full-body three-quarter rear view, same scale, showing rear silhouette,
   hairstyle/back details, and side depth.
5. BACK VIEW:
   Full-body back view, same scale, showing rear clothing/fur/marking
   details, hairstyle/tail/back accessories visible.

PORTRAIT VIEWS:
[Use when the subject has a face/head:
1. FRONT PORTRAIT - head and shoulders, matching the full-body front view.
2. 3/4 PORTRAIT - head and shoulders, matching the full-body 3/4 front view.
Optional side head profile if hairline, jaw, ears, horns, muzzle, or head
silhouette matters.]

OPTIONAL CALLOUTS:
[Choose only what fits the character:
- Eye detail close-up
- Chin detail close-up
- Hairline detail close-up
- Jawline detail close-up
- Head close-up showing face structure and hair/fur/eyes
- Detail close-up of hands/paws/shoes/claws/wings/tail/prop
- Small material or color swatches
- 3-5 expression heads if animation consistency is important]

VISUAL STYLE:
[Paste or write the chosen style phrasing. Use descriptive style
language, not copyrighted studio/franchise/artist names.]

RENDERING REQUIREMENTS:
- Consistent character identity across every view
- No extra characters
- No background scene, props, furniture, or environmental clutter unless
  essential to the character
- Neutral readable lighting
- Clear silhouette
- Accurate mirrored design logic between front, side, and back
- Professional concept art / production design sheet quality
- Labels should be minimal, clean, and readable
```

## View Set Variations

### Three-View Cinematic Actor Sheet

```text
MAIN TURNAROUND VIEWS:
1. FRONT VIEW - full-body, neutral stance, face and clothing readable.
2. SIDE PROFILE - full-body, same scale, posture and outfit consistent.
3. BACK VIEW - full-body, same scale, rear clothing and hair visible.

PORTRAIT VIEWS:
1. FRONT PORTRAIT - head and shoulders, matching the full-body front view.
2. 3/4 PORTRAIT - head and shoulders, matching the same identity.
```

### Five-View Production Sheet

```text
MAIN TURNAROUND VIEWS:
1. Front view
2. 3/4 front view
3. Side profile
4. 3/4 back view
5. Back view

PORTRAIT VIEWS:
1. Front portrait/head view
2. 3/4 portrait/head view

FACIAL DETAIL CALLOUTS:
- Eyes
- Chin
- Hairline
- Jawline
```

### Animal Or Creature Sheet

```text
MAIN TURNAROUND VIEWS:
1. Front view with head, chest, legs, paws/claws/hooves visible
2. 3/4 front view showing head volume, chest, legs, and side depth
3. Side profile showing full body length, tail/wings/spines/horns
4. 3/4 back view showing rear volume, markings, tail base, and side depth
5. Back view showing markings, spine line, tail base, rear silhouette

DETAIL CALLOUTS:
- Head close-up
- Front and 3/4 head portraits
- Eye, chin, hairline, and jawline details when applicable
- Paw/claw/hoof/wing/tail detail
- Fur/scales/skin/feather pattern swatches
```
