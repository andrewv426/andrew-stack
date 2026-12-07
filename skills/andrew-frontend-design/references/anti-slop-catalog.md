# Anti-slop catalog

Load this file when starting a blank-slate visual or auditing an existing UI, diagram, generated image, or chart for AI tells. Every pattern below names the cliché, why it looks machine-generated, and the concrete replacement.

## 1. Web layout and UI slop

| Slop pattern | Why it reads as AI | Replacement |
| :--- | :--- | :--- |
| Purple/indigo/cyan gradient text, neon glows, blurred radial blobs behind heroes | Default LLM landing-page signature from 2023 to 2026 training data | Solid flat canvas (`#FFFFFF`, `#FAF8F4`, or `#0B0B0C`), high-contrast ink, zero ambient glow orbs |
| Centered pill badge ("Introducing X") + giant gradient headline + 2 buttons + 3-column icon-in-circle feature grid + logo strip | Cookie-cutter SaaS template repeated regardless of what the product actually is | Start from the product's real structure: left-aligned thesis + concrete visual/demo, structured index, asymmetric 2-column layout, or direct tool view |
| Card soup (every block wrapped in `rounded-2xl border shadow-lg`, cards inside cards) | Compensates for weak typography and spacing by boxing everything | Remove outer wrappers; use whitespace, aligned grid columns, and `1px` hairline dividers; keep containers for genuinely discrete interactive items |
| Glassmorphism (`backdrop-blur-xl bg-white/10`) over colorful blobs | Low contrast, muddy hierarchy, decorative filler | Solid or crisp `1px`-bordered opaque surfaces with `2%` to `4%` lightness separation |
| Pastel icon squares (`bg-blue-500/10 text-blue-500 p-3 rounded-xl`) beside every feature heading | Generic template padding that adds visual noise without information | Drop decorative icons on prose features; reserve `14px` to `16px` monochrome icons for navigation, buttons, and scannable status |
| Decorative status dots, pulsing green beacons, or badge spam (`AI-Powered`, `New`, `Pro`, `Beta`) | Manufactures fake urgency and clutters scanning | Show status only when live state exists; limit to one plain metadata tag per row when genuinely needed |
| Oversized radii (`rounded-3xl`) and blurry elevation (`shadow-2xl`) on small controls | Looks toy-like and uncalibrated | Match radius to scale (`0px` to `6px` for technical/Swiss/wireframe, `6px` to `10px` for cards/buttons in utilitarian/warm UI); prefer `1px` borders over heavy shadows |
| Gratuitous motion (bounce springs, staggered fade-up on every paragraph, 3D hover tilt) | Slows the user down and screams demo template | Functional `120ms` to `220ms` ease-out transitions on interactive controls only; honor `prefers-reduced-motion` |
| Fake vanity stats (`99.99% uptime`, `10x faster`, `50k+ happy users`) and decorative sparklines | Signals fabricated marketing fluff | Show real numbers with units and scope, or omit metrics entirely |

## 2. Second-order "anti-slop" slop

Trying too hard to avoid default SaaS templates creates its own recognizable AI cliché. Watch for and cut these:

- **Forced brutalism on ordinary tools:** Thick `3px` black borders, harsh offset hard shadows (`box-shadow: 6px 6px 0 #000`), and blinding `#CCFF00` neon lime on a normal dashboard or form.
- **Display-font mismatch:** Slapping Space Grotesk, Syne, or giant 120px italic editorial serifs onto a dense developer utility or settings page.
- **Unrequested grain and retro theater:** Adding SVG `feTurbulence` noise overlays, scanlines, CRT glow, or fake terminal chrome to a clean modern interface.
- **Over-art-directed wireframes:** Turning a requested low-fidelity wireframe or B&W sketch into a finished portfolio site with custom color palettes and micro-interactions.

Rule of thumb: when in doubt, subtract decoration and tighten alignment, type scale, and spacing.

## 3. Copy and micro-copy slop

- **Banned marketing verbs and adjectives:** Unlock, Supercharge, Streamline, Elevate, Transform, Empower, Revolutionize, Seamless, Effortless, Next-generation, Cutting-edge, Robust, Holistic, Game-changing, Built for modern teams, Everything you need to.
- **Banned placeholder identities:** Acme Corp, TechFlow, NexusAI, Veloce, Lumina, Aura, Sarah Chen, Alex Rivera, Jane Doe, John Smith. Use realistic plain domain names (`Northside Bakery`, `Kestrel Labs`, `M. Patel`) or explicit wireframe labels (`Customer name`, `Workspace title`).
- **Banned punctuation and tone tells:**
  - Em dashes (`—`) and en dashes (`–`) in UI copy. Use periods or commas.
  - Exclamation marks in buttons, empty states, or onboarding ("Welcome aboard!", "Let's go!", "Nothing here yet!").
  - Title Case on full sentences or long subheadings. Use sentence case.
  - Emoji prefixes in headings, nav items, or feature bullets.
  - "Not just X, but Y" phrasing. State what the product does directly.

Before / After copy examples:
- Before: `Supercharge your workflow — seamlessly orchestrate AI-powered deployments in seconds!`
- After: `Deploy previews on every pull request in under 20 seconds.`
- Before: `No items yet! Click below to unlock your workspace.`
- After: `No saved queries. Create one to inspect run logs.`

## 4. Diagram and SVG slop

- **Rainbow box coloring:** Giving every flowchart box a different pastel fill (blue, purple, green, orange, pink) when color carries no categorical meaning. Replacement: default to monochrome (`#FFFFFF` fill, `#111111` stroke, `#F5F5F5` group frames) and add 1 highlight color only for the focal path or distinct semantic layers.
- **Drop-shadowed glossy boxes:** Thick colored outlines with fuzzy shadows and clip-art icons jammed next to text. Replacement: `1.5px` crisp strokes, `0px` to `6px` corners, flat fills, zero shadows.
- **Text overflow and bullet stuffing:** Putting 4 sentences or a bullet list inside a small box, or chaining clauses with middots (`Offline · Shared · Once`). Replacement: 1 to 4 word title plus at most 1 short plain clause with a verb; put shared qualifiers on a dashed enclosing group frame.
- **Tangled diagonal spaghetti:** Arrows crossing boxes, diagonal lines at arbitrary angles, arrowheads overlapping borders or text. Replacement: snap to an `8px` grid, route orthogonally (`H`/`V`), terminate arrows `2px` to `4px` before the box border, and back edge labels with a small canvas-colored mask rect.
- **Raw unstyled Mermaid pasted as a final figure:** Fine for quick scratch notes in markdown, weak for polished pages or technical docs. Replacement: author a clean custom SVG or HTML+SVG hybrid diagram at exact target dimensions.

## 5. Generated image and illustration slop

- **Plastic 3D and glowing tech clichés:** Glossy Blender clay people, floating isometric cubes, glowing blue neural networks, holographic HUD glass panes, neon purple/teal cyberpunk rooms. Replacement: specify a real physical medium (technical pen line drawing, risograph print, architectural axonometric drawing, natural-light 35mm documentary photo, matte physical still-life).
- **Buzzword prompt soup:** `8k, ultra-detailed, masterpiece, trending on artstation, octane render, unreal engine, cinematic lighting, hyperrealistic`. These tokens directly summon synthetic AI gloss. Delete all of them and describe actual lighting, lens/medium, surface texture, and composition instead.
- **Over-centered, over-lit compositions:** Subject dead center with symmetrical rim lights and heavy orange/teal grading. Replacement: request natural daylight or flat editorial lighting, honest textures, and deliberate negative space for page integration.
- **Mangled AI text baked into hero art:** Garbled fake letters inside illustrations or UI mockups. Replacement: request textless artwork and overlay crisp real typography in HTML/SVG.

## 6. Chart and data visualization slop

- **Chart junk:** 3D bars, heavy outer borders, dark gridlines competing with data, huge rounded pill bars that distort where values end, rainbow series palettes. Replacement: light hairline horizontal gridlines (`#EAEAEA`), flat `0px` to `2px` bar corners, muted gray context series, one focal ink or accent.
- **Pie and donut misuse:** 6+ slice donuts with detached legends forcing eye ping-pong. Replacement: sorted horizontal bar chart with direct end labels.
- **Dishonest scales:** Bar charts with non-zero baselines, dual y-axes with arbitrary scaling. Replacement: zero baseline on bars, small multiples instead of dual axes.
- **Unlabeled or over-labeled plots:** Zero value context, or every single point on a dense time series stamped with overlapping numbers. Replacement: direct labels at line endpoints and key inflection points only, plus clear units in the subtitle.
