---
name: paint-photo-impressionist
description: Transform a user-supplied photograph into generated oil-painting candidates by reading the scene, automatically choosing a Vincent van Gogh-inspired or Claude Monet-inspired visual treatment, applying faithful, interpretive, or expressive transformation strength, and recommending the strongest result after comparison. Use for photo-to-oil-painting edits, automatic Van Gogh-versus-Monet selection, painterly reinterpretation of portraits, travel photos, landscapes, gardens, water, city scenes, night scenes, or requests for multiple Impressionist/Post-Impressionist candidates while preserving source identity as requested.
---

# Photo to Impressionist Oil

Turn an ordinary photograph into finished raster oil-painting candidates. Read the photograph before selecting the painter; use concrete pictorial mechanisms instead of pasting a famous painting's signature motifs over every scene.

## Required references

Read both references before generating:

- [references/style-routing.md](references/style-routing.md) for painter grammar, automatic routing, and source-based research notes.
- [references/prompt-compiler.md](references/prompt-compiler.md) for transformation modes, variant construction, prompt fields, and quality gates.

## Operating rules

- Treat a supplied photo plus a request to transform it as consent to use image generation. Do not reconfirm.
- Use the built-in image-generation tool by default. Treat the photo as an edit target, not merely a loose reference.
- If the edit target exists only as a local file, inspect it with `view_image` before generation.
- Preserve the source orientation and aspect ratio unless the user requests another format.
- Default to `interpretive` transformation. Honor `faithful` or `expressive` when requested.
- Default to three separately generated candidates. Generate one candidate only when the user explicitly asks for one.
- After generating the default three candidates, always select and clearly identify one unique best recommendation. Do not leave the user to compare them without guidance.
- Preserve recognizable faces. Do not change apparent age, skin tone, hairstyle, body type, pose, clothing category, or number of people unless the user requests it.
- Preserve source-specific spatial relationships before small detail. Do not invent prominent people, objects, architecture, weather, or text.
- Use no typography, frame, border, signature, logo, caption, or watermark unless requested.
- Do not browse, upload, save, or share the user's source photo outside the image-generation flow. Do not add it to project files unless requested.
- Do not ask the user to choose Van Gogh or Monet when the photograph supplies enough evidence. Make the routing decision and state it briefly.

## Workflow

### 1. Read the photograph

Build an internal Scene Card:

- core subject and supporting elements;
- spatial invariants: horizon, relative position, scale, perspective, pose, gaze, silhouette, and overlap;
- dominant gesture: horizontal calm, vertical structure, diagonal motion, curve, repetition, or swirl already present;
- light evidence: time of day, softness, haze, reflections, dapple, backlight, or high contrast;
- color evidence: temperature, dominant families, complementary tensions, and local accents;
- surface rhythm: water, foliage, clouds, grass, masonry, fabric, skin, or artificial light;
- emotional temperature;
- identity-sensitive regions and details that must remain legible.

Describe what is actually visible. Do not diagnose a story from a face or infer sensitive personal traits.

### 2. Choose the painter

Apply the router in `references/style-routing.md`.

- Choose Monet when light, atmosphere, water, reflection, haze, gardens, subtle time-of-day color, or soft edge relationships carry the scene.
- Choose Van Gogh when directional rhythm, expressive contour, night illumination, charged complementary color, strong silhouette, dramatic sky, or emotional movement carry the scene.
- In a close tie, choose the painter whose mechanisms require fewer invented changes to the photograph.

Write one internal routing sentence: `<painter> because <two or three source-visible reasons>.` Do not base the choice on popularity or a famous-work resemblance alone.

### 3. Set transformation strength

- `faithful`: lock composition, people, objects, geometry, pose, and lighting direction; translate surfaces and color into oil paint.
- `interpretive` (default): preserve subject identity and key spatial relationships; allow controlled changes to palette, atmosphere, edge handling, and background detail.
- `expressive`: preserve semantic minimum and identity-critical features; allow bolder simplification, spatial compression, color departure, and brush rhythm.

Never let painter style silently override the selected preservation level.

### 4. Design three candidates

Unless the user requests another count, create:

1. **Primary** — selected painter, strongest source-compatible treatment.
2. **Primary variation** — same painter and preservation mode, but change one major visual axis such as palette temperature, brush scale, edge hierarchy, or light moment.
3. **Counterpoint** — the other painter, adapted honestly to the same source without forcing signature clichés.

Keep composition and invariants consistent enough that the user can compare treatments rather than three unrelated scenes. Issue one built-in image-generation call per candidate.

### 5. Compile prompts

Use the ordered fields in `references/prompt-compiler.md`. Compile only instructions that can become visible pixels. Repeat identity and structural invariants in every candidate prompt.

Name the selected painter, then describe the exact applicable mechanisms. Do not use a painter's name as the entire style instruction. Do not recreate a specific painting's composition unless the user explicitly asks for that reference.

### 6. Generate and inspect

Inspect every result for:

- source identity and spatial invariants;
- correct painter-specific color, light, brushwork, edge, and surface behavior;
- genuine oil-paint materiality rather than a digital filter;
- accidental additions, anatomy drift, duplicated features, text, frames, or watermarks;
- meaningful difference between candidates.

Regenerate a failed candidate once with one targeted correction. Strengthen the violated invariant or missing visual mechanism; do not rewrite unrelated parts of the prompt.

### 7. Select the recommendation

After all candidates pass inspection, compare them using this priority order:

1. preservation of source identity, composition, pose, geometry, and defining relationships;
2. compatibility between the photograph's visible evidence and the applied painter grammar;
3. convincing oil-paint materiality and coherent brush direction;
4. focal clarity, absence of distracting inventions, and strength at both full view and thumbnail size;
5. overall emotional and pictorial resolution.

Choose exactly one candidate as **Recommended**. Do not hedge with a tie. When two candidates are close, prefer the one that preserves the source more faithfully while achieving a complete painterly transformation. Give a concise reason grounded in visible evidence, then state what preference each non-recommended candidate better serves.

### 8. Return the work

Show all generated images, then report:

- the unique recommended candidate first, with a concise evidence-based reason;
- automatic choice and a one-sentence reason;
- transformation strength;
- candidate labels and the major difference among them;
- the specific preference or use case better served by each non-recommended candidate;
- final prompt for each candidate;
- saved paths when the outputs are project-bound.

Do not bury the images beneath a long art-history essay.

## Example requests

- `Use $paint-photo-impressionist to decide whether this photo suits Van Gogh or Monet and generate three candidates.`
- `把这张旅行照变成油画，自动判断更适合梵高还是莫奈，使用 faithful 模式。`
- `用 expressive 模式处理这张夜景，只生成一个最佳版本。`
