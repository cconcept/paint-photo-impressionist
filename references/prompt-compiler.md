# Photo-to-oil prompt compiler

Use this reference after reading the source and choosing the painter.

## Preservation modes

### Faithful

Lock:

- exact number and identity of people;
- face, age appearance, skin tone, hairstyle, body proportions, pose, gaze, and clothing category;
- object inventory, architecture, horizon, perspective, crop, and relative placement;
- lighting direction and time-of-day evidence.

Change only paint medium, brushwork, controlled palette translation, edge treatment, and canvas surface.

### Interpretive

Lock core subject, identity-sensitive details, pose, dominant geometry, horizon, and key relationships. Permit:

- palette temperature shifts compatible with the painter route;
- simplification of clutter and secondary background detail;
- stronger atmospheric unity or directional brush rhythm;
- modest edge loss and spatial compression outside identity-critical regions.

### Expressive

Lock semantic minimum, number of subjects, recognizable identity, defining silhouette, dominant gesture, and one or two key spatial relationships. Permit:

- bold palette departure;
- selective distortion and compression;
- large brush rhythms and simplified masses;
- stronger emotional atmosphere;
- omission of nonessential detail.

Do not use expressive freedom to add unrelated iconography.

## Prompt field order

Compile every candidate in this order. Keep it concrete and concise.

1. **Use case and target**
   - `Use case: style-transfer.`
   - State that the supplied image is the edit target and must remain recognizable.

2. **Primary request**
   - State selected painter, oil-on-canvas result, and transformation mode.

3. **Source invariants**
   - List the visible people, subject, composition, pose, geometry, orientation, lighting direction, and identity details that must survive.

4. **Scene-specific translation**
   - Name the source-visible surfaces and gestures that will carry the paint treatment.
   - Specify what remains detailed, what simplifies, and where edges may dissolve.

5. **Painter mechanisms**
   - Add only the applicable brush direction, stroke scale, contour behavior, color relationships, light behavior, and spatial treatment from `style-routing.md`.

6. **Oil materiality**
   - Request layered opaque oil, visible loaded bristles, broken and overlapping strokes, selective impasto, canvas tooth, and coherent paint direction.
   - Keep faces and focal details painted, not photographically pasted beneath a texture filter.

7. **Candidate axis**
   - State the one major variable that distinguishes this candidate.

8. **Hard constraints**
   - Repeat the preservation mode.
   - Require no extra people or objects, no text, no signature, no watermark, no border, no frame, no split-screen, no digital-filter look, and no forced quotation of a famous painting.

## Candidate construction

### Candidate 1 — Primary

Use the route's most source-compatible palette, brush scale, edge hierarchy, and light treatment. This is the default recommendation, not the loudest possible style.

### Candidate 2 — Primary variation

Keep the same painter and invariants. Change exactly one major axis:

- warm versus cool light moment;
- fine broken touch versus broader loaded stroke;
- stronger versus softer contour hierarchy;
- closer-to-source versus bolder complementary palette;
- calm versus more animated brush rhythm.

Do not make a trivial color-filter variation.

### Candidate 3 — Counterpoint

Use the other painter's grammar while respecting the same mode and scene. Explain how that grammar finds a different truth in the existing photo. Never invent water for Monet or spiraling stars for Van Gogh.

## Prompt skeleton

```text
Use case: style-transfer.
Edit target: the supplied photograph; preserve its recognizable subject and source orientation.
Primary request: reinterpret it as an original oil-on-canvas painting inspired by [Vincent van Gogh / Claude Monet], using [faithful / interpretive / expressive] transformation.

Source invariants: [people and identity locks]; [pose, geometry, horizon, crop, perspective, lighting direction]; [key source-specific relationships].
Scene translation: [visible surfaces and dominant gesture]; retain [focal details]; simplify [secondary detail]; allow edge loss only in [areas].

Painter mechanisms: [brush direction and scale]; [contour/edge behavior]; [color logic]; [light/atmosphere behavior]; [spatial treatment].
Oil materiality: layered opaque oil paint, visible loaded-bristle marks, broken overlapping strokes, selective impasto, subtle canvas tooth, coherent stroke direction; the entire result must read as painted, not as a photo under a texture filter.

Candidate distinction: [one major axis].
Constraints: [repeat preservation mode and identity locks]. No extra people or prominent objects, no altered anatomy, no text, no signature, no watermark, no border or frame, no split-screen, no generic digital filter, no copied composition or forced signature motif from a famous painting.
```

## Quality gate

Check each image at full view and thumbnail size:

- Is it still unmistakably this source scene?
- Are face, person count, pose, body proportions, clothing category, and identity stable?
- Did the automatic painter choice use source-visible evidence?
- Do brush direction and scale describe forms rather than create uniform noise?
- Does color follow the chosen painter's logic without becoming a fixed preset?
- Does the image read as layered oil paint rather than blur plus texture?
- Are focal edges controlled while secondary edges may soften or simplify?
- Does Candidate 2 change one meaningful visual axis?
- Does Candidate 3 honestly use the other painter without clichés?
- Are invented objects, typography, signature, watermark, border, and frame absent?

If one item fails, regenerate once with a single targeted correction and all invariants repeated.
