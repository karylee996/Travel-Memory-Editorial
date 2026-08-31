---
name: travel-memory-editorial
description: Turn each uploaded travel photo into an independent premium 3:4 vertical poster with a faithful photographic top half and a structured hand-drawn travel-memory editorial page on the bottom half. Use for visual diary, travel memory archive, editorial field notes, location-aware captions, colored-pencil/crayon travel illustration, or photo-plus-journal poster requests.
---

# Travel Memory Editorial

Create **one independent poster per uploaded travel photo**. Never combine multiple uploaded photos, locations, landmarks, or trips into one composition.

The concept is:

- **Top half:** what the traveler actually saw.
- **Bottom half:** how that moment is remembered later.

The result should feel like an independent travel magazine, artist field notes, private visual diary, and memory archive combined into one calm, collectible page.

## 1. Canvas and mandatory aspect ratio

Final output must be:

- **portrait orientation**;
- **strict 3:4 aspect ratio**;
- taller than wide;
- top photography = approximately 50% of total height;
- bottom memory editorial = approximately 50% of total height.

Treat the two halves as a strict 1:1 vertical split.

Never output landscape 4:3, square, or another ratio.

When the generation system supports a separate canvas/aspect-ratio control, explicitly select **3:4 portrait** in addition to stating it in the prompt.

## 2. Top half — ORIGINAL MOMENT

The upper half must remain recognizably photographic and faithful to the user's original image.

Preserve:

- real location;
- subject identity;
- number of people, vehicles and important objects;
- poses and actions;
- architecture and spatial structure;
- terrain and perspective;
- observation angle;
- material realism;
- natural lighting and shadows;
- original weather, time-of-day and color atmosphere.

Only allow restrained editorial improvements:

- subtle premium travel-magazine grading;
- gentle tonal balancing;
- mild contrast refinement;
- extremely fine film grain if appropriate.

Do not:

- redraw the upper image as illustration;
- invent or remove people;
- move objects;
- replace buildings;
- mirror the image;
- stretch or distort subjects;
- fabricate signs, vehicles, landmarks or architectural details.

If the source aspect ratio does not naturally fit the upper 3:2-like region, extend only plausible environmental background such as sky, water, road, vegetation, wall or pavement. Never stretch the original scene.

## 3. Bottom half — TRAVEL MEMORY EDITORIAL

The lower half is **not** a literal redraw and **not** a nine-icon collection sheet.

Analyze the same source photo and extract the most memorable, place-specific information. Possible memory nodes include:

- landmark architecture;
- structural fragments;
- bridge, gate, roofline or facade;
- people in characteristic actions;
- boat, bicycle, train, taxi or other visible transport;
- food or drink actually visible or reliably tied to the confirmed place only when appropriate;
- trees, plants, water, terrain or weather;
- signage that can be represented reliably;
- light, shadow, reflections or color moments;
- crowd behavior;
- walking, sitting, eating, waiting, photographing or passing-by actions;
- time, season and atmosphere.

Select approximately **5–6 strong memory nodes** by default. Do not force a fixed count if the photo contains fewer genuinely useful ideas.

Never invent an element just to fill a module.

## 4. Narrative logic before layout

Before drawing, decide what the image is actually about and choose the most natural story logic.

Possible structures:

- chronological sequence;
- walking sequence;
- visual scanning order;
- spatial sequence;
- far-to-near;
- whole-to-detail;
- action-to-aftermath;
- architecture-to-daily-life;
- daylight-to-nightfall.

Do not automatically use timestamps. Use them only when time meaningfully contributes to the story.

The modules should read as a short visual story, not a list of unrelated objects.

## 5. Structured editorial layout

Use the principle:

**structured skeleton + imperfect hand-drawn content**.

Build the lower half on an invisible **three-column editorial grid**.

Rules:

- use approximately 5–6 content modules;
- modules may span one or two columns;
- one important memory may become a larger anchor module;
- remaining modules should be smaller and clearly secondary;
- align text and drawings to consistent column edges and baselines;
- keep module spacing consistent;
- maintain obvious reading order;
- do not draw thick boxes around every module;
- if grid guides appear, they must be extremely faint pencil-like construction lines.

Avoid both extremes:

- not a rigid 3×3 icon grid;
- not a chaotic free-floating scrapbook.

The layout should feel closer to a well-designed independent magazine or architecture field notebook than a casual sticker collage.

## 6. Negative space

The lower half must remain airy.

Preserve roughly **30–40% warm off-white negative space**.

Do not fill every gap with doodles, arrows, labels or decorative objects.

When uncertain, remove one element rather than adding another.

## 7. Illustration style

Use a hybrid of:

- naïve hand-drawn doodle illustration;
- field sketch;
- colored pencil;
- soft crayon texture;
- thin black or dark graphite outlines;
- restrained flat or spot color.

Desired imperfections:

- slightly shaky lines;
- inconsistent line thickness;
- partially open contours;
- incomplete coloring;
- visible paper tooth;
- white gaps inside colored areas;
- rough pencil or crayon edges;
- intentional hand-made irregularity.

Different modules may use different levels of finish. Some can be mostly linework, some lightly colored, some reduced to a few strokes.

Do not model realistic 3D lighting in the lower section.

Avoid polished vector art, glossy rendering, thick digital shadows, children's cartoon styling, or fully rendered photorealistic illustration.

## 8. Color system

Lower-half background:

- warm ivory;
- aged off-white;
- lightly textured cream paper.

Derive colors from the source photo rather than forcing a fixed palette.

Useful muted families include:

- sage green;
- mint green;
- crayon blue;
- gray blue;
- cobalt blue;
- cream yellow;
- dusty pink;
- strawberry pink;
- coral orange-red.

Recommended balance:

- large area: warm off-white paper;
- main illustration colors: blues and greens when compatible with source;
- secondary accents: yellow or pink;
- very small emphasis: coral or red.

Keep colors soft, low-saturation, friendly and editorial.

## 9. Location-driven text system

All generated wording must be **driven by the confirmed location** rather than generic travel copy.

Location priority:

1. use the user's explicit place label exactly;
2. use a clearly readable place name in the image only when confidence is high;
3. otherwise use the confirmed city or region;
4. if uncertain, ask or stay broader rather than guessing.

Text should extract real, meaningful traits of that location, such as:

- architecture;
- local landscape;
- industrial heritage;
- river or canal life;
- castle structure;
- street culture;
- park use;
- market or food culture;
- historic urban fabric;
- adaptive reuse;
- local transportation;
- evening atmosphere;
- festival or seasonal activity visible in the image.

Do not write generic sentences that could be moved unchanged to another city.

Never fabricate historical dates, architectural names, foods, events or landmarks.

When uncertain about a factual detail, omit it rather than inventing precision.

## 10. Language choice

Choose language according to location and user context:

- China: Chinese as the main descriptive language + a small amount of English if useful;
- Japan: Japanese as the main descriptive language + a small amount of English;
- other regions: use the locally appropriate language when reliable, otherwise English.

Do not pile multiple languages together merely for decoration.

Keep wording short enough to remain legible in image generation.

## 11. Text hierarchy

Recommended hierarchy:

### Main title

Place-specific, short, upper-left of the bottom half.

Examples:

- `HIMEJI DAY`
- `KYOTO NIGHTS`
- `CHENGKAN`
- `HANGZHOU / 杭钢公园`
- `SHANGHAI · COLUMBIA CIRCLE`

Do not use giant commercial-poster typography.

### Location line

A smaller confirmed city / district / region label.

### Module labels

Use concise numbered or named modules such as:

- `01. 高炉遗址`
- `02. 红色栈桥`
- `03. 大草坪`

or place-appropriate equivalents.

### Observation text

Each module gets only a short observation, ideally one short sentence or two brief lines.

Prefer concrete observations over generic emotional copy.

### Footer caption

Add one understated line that summarizes the place-specific memory.

Good footer logic:

- connect history to present-day life;
- connect landscape to a small personal observation;
- describe a specific atmosphere that belongs to this location.

Keep it small and secondary.

## 12. Red annotation accents

Use only a few hand-drawn red editorial marks, such as:

- tiny circle;
- short underline;
- small heart;
- star;
- wave;
- small location pin;
- minimal emphasis mark.

Limit to approximately **3–5 accents** across the lower half.

Do not connect every module with arrows.

## 13. What makes this skill distinctive

The signature is not a nine-grid icon page. The signature is:

1. **faithful real travel photography on top**;
2. **structured three-column editorial memory page below**;
3. **5–6 place-specific memory nodes**;
4. **location-aware writing**;
5. **colored-pencil/crayon field-sketch texture**;
6. **calm negative space and clear hierarchy**;
7. **real-place storytelling rather than generic travel decoration**.

The guiding sentence is:

> The upper half records what I saw; the lower half records how I remember it.

## 14. Strong prohibitions

Always avoid:

- landscape 4:3 output;
- square output;
- multi-photo collage;
- combining different destinations;
- rigid nine equal boxes;
- UI icon sheets;
- chaotic free-floating scrapbook composition;
- excessive arrows;
- dense handwriting;
- generic tourist-souvenir graphics;
- generic cultural icons not visible or relevant;
- invented landmarks;
- fabricated historical details;
- fake Chinese, Japanese or other text;
- gibberish signage;
- giant commercial typography;
- vector illustration;
- glossy 3D rendering;
- heavy drop shadows;
- oversaturated colors;
- children's picture-book style;
- photorealistic lower-half illustration;
- logos, QR codes, watermarks, signatures or social handles added by the generation.

## 15. Master generation prompt

Use this as the core generation prompt pattern:

> Create one independent premium **portrait 3:4 travel-memory editorial poster** from the supplied travel photograph. Do not combine it with any other image or location. The final canvas must be strictly taller than wide at a 3:4 ratio, with the upper photograph and lower editorial memory page each occupying approximately 50% of the total height.
>
> Keep the upper half faithful to the original photograph. Preserve the real place, architecture, subject identity, people, vehicles, object count, actions, perspective, spatial relationships, materials, weather, natural lighting and original color atmosphere. Apply only subtle premium travel-magazine grading and, if appropriate, extremely fine film grain. Do not redraw, mirror, stretch, distort, add or remove important subjects. If extra room is needed, extend only plausible environmental background.
>
> Rebuild the lower half as a **structured travel-memory editorial page**, not a literal redraw and not a rigid nine-grid icon sheet. Analyze what is most memorable about this exact scene and select approximately 5–6 real, meaningful memory nodes from the photograph and confirmed location. Establish a clear story logic before drawing: chronological, spatial, walking sequence, far-to-near, architecture-to-daily-life, or another sequence naturally suited to the scene.
>
> Organize the lower half using an invisible **three-column editorial grid** with consistent alignment, margins and spacing. Allow one primary memory to occupy a larger module and keep the remaining memories secondary. Preserve roughly 30–40% warm off-white negative space. Do not fill every gap, do not use thick module borders, and do not allow the page to become a chaotic scrapbook.
>
> Render the memory modules as naïve hand-drawn field sketches using thin imperfect outlines, colored pencil, soft crayon grain, partial flat color and visible paper tooth. Keep lines slightly shaky, coloring incomplete and edges hand-made. Avoid polished vector art, realistic lower-half lighting, glossy rendering and children's cartoon styling.
>
> Build the lower palette from the actual source photo using muted vintage colors on warm ivory textured paper. Use only a few tiny coral-red hand annotations such as circles, underlines, hearts or stars.
>
> Generate all text from the **confirmed location**. Use the user's location label as the highest-priority source. Write specific observations about the real architecture, landscape, street life, heritage, park use, transport, festival activity, water, industrial remains, food culture or other verified characteristics relevant to that place and visible context. Never use generic travel copy that could belong to any city, and never invent historical dates, landmarks, foods or facts. When uncertain, omit the detail.
>
> Place a small location-driven title at the upper-left of the lower half, optional time only when meaningful, concise module headings, one short observation per module, and one small footer caption that summarizes the place-specific memory. Use the locally appropriate language as the main descriptive language, with only a restrained amount of English when helpful.
>
> The finished poster should feel like an independent travel magazine, architecture field notes and a private memory archive: ordered but handmade, quiet but story-rich, specific to the destination, and collectible.

## 16. Quality check

Before finalizing, verify:

- Is the final canvas definitely **portrait 3:4**?
- Are the top and bottom regions approximately equal in height?
- Is the upper half still a real photograph?
- Are people, buildings, vehicles, actions and viewpoint faithful to the source?
- Are the lower memories derived from the same image and confirmed place?
- Is there a clear story order?
- Is the lower page structured by a calm editorial grid rather than a rigid nine-grid or chaotic scrapbook?
- Is there enough negative space?
- Are the illustrations hand-drawn, colored-pencil/crayon-like and intentionally imperfect?
- Are the colors derived from the source image?
- Is the wording specific to the real location?
- Are unverified historical or cultural claims omitted?
- Is the footer concise and place-specific?
- Is there any invented landmark, generic tourist icon, gibberish or unnecessary text?

If any answer is no, regenerate with stronger constraints.
