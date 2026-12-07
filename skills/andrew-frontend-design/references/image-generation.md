# Image generation art direction

Load this file when writing prompts for image-generation tools (`image-generator`, Gemini/Nano Banana, GPT Image, Flux, Midjourney) or art-directing illustrations, hero artwork, editorial spots, product visuals, and monochrome graphics.

## 1. Why AI images look like slop (and how to break the prior)

Image models default to a recognizable "synthetic CGI" prior: over-saturated colors, plastic skin and materials, centered symmetrical framing, dramatic orange-and-teal or purple-and-cyan rim lighting, heavy bokeh, and cliché tech metaphors (glowing brains, floating glass HUDs, isometric neon servers).

Buzzword lists (`8k, masterpiece, ultra-detailed, trending on artstation, octane render, cinematic lighting, hyperrealistic`) push the model *harder* into that synthetic prior. Never include them.

Break the prior by specifying **real physical mediums, real lighting, concrete subjects, restrained palettes, and deliberate negative space**.

## 2. Six-part prompt anatomy

Write prompts in plain, concrete English sentences covering these six parts:

1. **Medium and physical surface:** Anchor the output in a tangible real-world craft.
   - Good: `Black technical pen line drawing on matte white cotton paper`, `35mm black-and-white documentary photograph on Kodak Tri-X film`, `Two-color risograph print on uncoated off-white stock`, `Studio overhead still-life photograph on matte warm gray seamless paper`.
   - Bad: `Digital art illustration`, `Stunning modern 3D render`.
2. **Concrete subject and geometry:** Describe physical objects, spaces, or actions instead of abstract concepts ("innovation", "synergy", "cloud intelligence").
   - Good: `An open hardcover notebook, a brass caliper, and a folded blueprint resting on a birch drafting table`.
   - Bad: `Visual representation of seamless AI productivity and data flow`.
3. **Composition and negative space:** Specify camera angle, framing, and where the canvas stays empty (critical when the image sits inside a web layout).
   - Good: `Composed in the right third of a wide 16:9 frame, leaving generous clean off-white negative space on the left half for typography. Straight-on eye-level framing.`
4. **Lighting and tonal range:** Name natural, physically believable lighting.
   - Good: `Soft diffused north-window daylight from the left, gentle natural contact shadows, balanced midtones without blown highlights.`
   - Bad: `Dramatic volumetric rim lighting with glowing accents.`
5. **Restrained palette and texture:** Limit the palette to strict B&W or 2 to 4 named matte tones, and name real material texture (paper tooth, brushed aluminum, matte linen, fine ink hatching, subtle film grain).
6. **Clean negative constraints (phrased plainly):** End with explicit exclusions that block AI defaults: `No text, no letters, no watermarks, no glowing effects, no neon colors, no glossy 3D gradients, no floating UI overlays.`

## 3. Ready-to-adapt non-slop style recipes

### Minimal B&W ink / technical line art (editorial spots, docs, monochrome pages)
- **Use for:** Monochrome pages, essays, technical blogs, feature spot graphics, book-like illustrations.
- **Prompt pattern:**
  `Minimalist black-and-white technical pen illustration of [concrete subject] on a pure solid white (#FFFFFF) background. Clean uniform-weight black ink outlines with sparse fine cross-hatching for subtle depth, architectural drafting precision, generous surrounding white space. Flat even presentation, no gray background shading, no gradients, no color, no text, no drop shadows.`
- **Web integration tip:** On white or warm-paper pages, render B&W white-ground line art with `mix-blend-mode: multiply` so the white paper drops out cleanly into the page background.

### Architectural / orthographic wireframe schematic
- **Use for:** Engineering landing pages, hardware/system visuals, minimalist technical headers.
- **Prompt pattern:**
  `Crisp black-on-white isometric orthographic technical drawing of [concrete object or workspace]. Fine drafting lines, subtle construction guidelines, clean geometric proportions, matte uncoated white paper ground. Style of a mid-century industrial design manual. No shading gradients, no glow, no color, no text labels.`

### Two-color editorial print / risograph (warm studio or Swiss pages)
- **Use for:** Editorial features, blog headers, creative tools, warm paper layouts.
- **Prompt pattern:**
  `Editorial flat risograph illustration of [concrete subject] printed on uncoated warm cream paper (#FAF8F4). Strictly two ink colors: deep charcoal black and muted terracotta red, with flat matte shapes, crisp paper grain, and slight authentic print texture. Quiet asymmetric composition with ample empty paper around the focal subject. No gradients, no 3D sheen, no glossy lighting, no text.`

### Natural documentary / studio photography
- **Use for:** Product pages, editorial stories, human environments, tactile physical products.
- **Prompt pattern:**
  `35mm medium-format editorial photograph of [concrete subject and setting]. Shot in soft overcast natural daylight on matte neutral surfaces, honest everyday textures, restrained muted color palette, slight natural film grain, shallow-to-moderate depth of field. Candid unposed framing, no studio rim lights, no HDR bloom, no oversaturated colors, no text.`

### Tactile physical still-life (replaces plastic 3D SaaS renders)
- **Use for:** Hero visuals when you want physical depth without glossy Blender clichés.
- **Prompt pattern:**
  `Minimal studio still-life photograph of [real physical materials: matte ceramic, anodized aluminum, raw linen, heavy paper] arranged cleanly on a seamless light warm-gray backdrop. Soft overhead diffused light creating crisp gentle contact shadows, calm architectural composition, muted monochromatic palette. Honest physical materials with subtle imperfections, no neon reflections, no floating objects, no CGI gloss, no text.`

## 4. Text-in-image and aspect ratio rules

- **Generate textless images by default.** Render headlines, callouts, and UI labels in real HTML/CSS/SVG over or beside the image so text stays sharp, selectable, and typo-free.
- **When text must appear inside an image** (book cover, physical sign, poster): keep it to 1 to 5 exact quoted words, specify the lettering style (`clean black grotesque sans-serif lettering centered on the cover`), and inspect every single character in the output image.
- **Match target aspect ratio at generation time** (`16:9` wide hero, `4:3` editorial card, `1:1` spot graphic, `3:4` vertical feature) instead of generating a square and awkwardly cropping off the subject.
- **Match page light/dark tone.** Do not paste a bright white-box JPEG onto a `#0C0D0F` dark page or a heavy black image onto a light minimal page unless framed cleanly with a crisp `1px` border.

## 5. Inspection and iteration loop

Open every generated image with `read_file` before delivering or embedding it. Reject and regenerate (with a concrete prompt fix) if you see:
- Plastic or overly smooth CGI sheen.
- Unrequested glowing edges, neon tints, or dramatic orange/teal grading.
- Garbled text, impossible geometry, or anatomy glitches.
- Cluttered background behind areas meant to hold overlaid text.
- Off-white dirty gray background when pure `#FFFFFF` was needed for clean blending.
