---
name: andrew-frontend-design
description: >-
  Design and build non-slop visual artifacts across web interfaces, full pages,
  wireframes, skeleton prototypes, minimalist black-and-white layouts, technical
  diagrams, custom SVGs, generated images, and data visualizations. Enforces
  restraint, explicit fidelity modes, domain-adaptive aesthetics, unslopped
  copy, and rendered visual verification. Use when designing or building UI,
  landing pages, web apps, wireframes, skeletons, monochrome layouts,
  architecture or concept diagrams, SVG or Canvas graphics, image-generation
  prompts, charts, or when the user invokes andrew-frontend-design.
---

# Andrew's frontend and visual design

Build web interfaces, wireframes, diagrams, generated images, and data visualizations that look designed by a disciplined human rather than a default AI template. Prioritize restraint, structural clarity, typography, and verified pixels over decoration.

## Hard rules (always apply)

1. **Match the requested fidelity.** If the user asks for a wireframe, skeleton, draft, or minimal black-and-white layout, stay strictly at that fidelity. Never sneak in SaaS gradients, color accents, rounded feature cards, or marketing polish.
2. **Write a short brief before building.** Lock the job, fidelity mode, aesthetic direction, token budget, and single focal point before writing HTML, CSS, SVG, or image prompts.
3. **Reject both layers of AI slop.** Avoid first-order SaaS slop (purple gradients, glowing orbs, glassmorphic card soup, 3-column icon-in-circle grids) and second-order "anti-slop" slop (forced brutalism, neon-on-black, oversized serifs on a utility screen, gratuitous grain overlays).
4. **Respect existing systems.** When editing an existing codebase or brand, inherit its tokens, fonts, spacing, and components unless asked to redesign.
5. **Use real, unslopped copy.** Never fill layouts with lorem ipsum, buzzwords ("Supercharge", "Seamless", "Elevate"), em dashes, exclamation marks, or placeholder names like "Acme Corp" or "Sarah Chen". Follow `unslop` rules on every heading, button, caption, and diagram label. In wireframes, use honest structural labels (`Page title`, `16:9 hero photo`).
6. **Inspect rendered pixels before finishing.** Never deliver CSS, SVG, charts, or generated images unseen. Render the actual output, view it, fix overlaps or weak hierarchy, and re-check.
7. **Keep code direct and lean.** Use semantic CSS custom properties, plain HTML/SVG, and clean layout primitives. Do not add decorative JS animations, unused frameworks, or speculative theme systems.

## Step 1: Lock a 5-line design brief

Before creating any visual artifact, decide these five fields (internally for quick tasks, or in 5 concise bullets when aligning on a larger build):

- **Job:** What the viewer must understand or do within 5 seconds.
- **Fidelity:** `wireframe`, `skeleton`, `minimal-bw`, or `production`.
- **Direction:** One direction from `references/aesthetic-directions.md`, or the existing codebase's system.
- **Token budget:** Exact surfaces, ink levels, border color, and accent count (`0` for wireframe, skeleton, and minimal B&W; `1` for most production work; at most `2` when semantic encoding requires it).
- **Focal point:** The single primary anchor on screen. Everything else steps back.

## Fidelity modes

Pick the lowest fidelity that answers the user's actual need.

### Wireframe draft
Use for layout exploration, information architecture, page flow, and early feedback.
- Canvas `#FFFFFF`, primary ink `#111111`, secondary `#666666`, rules `#D4D4D4`, media fill `#F5F5F5`.
- `1px` crisp strokes, `0px` to `4px` corners, zero shadows, zero color accents, zero gradients.
- Represent images and media as framed rectangles with thin diagonal lines or a centered aspect-ratio label (`16:9 hero`, `1:1 avatar`).
- Use real structural labels and realistic word counts so proportions hold up when copy arrives.
- Optional numbered callout annotations (`[1]`, `[2]`) cleanly separated in a margin or toggleable layer.

### Skeleton / layout prototype
Use for interactive shells, responsive layout validation, and loading-state architecture.
- Real responsive grid, sticky headers/sidebars, exact typography scale, real navigation items, and working breakpoints.
- Dynamic content slots use flat neutral blocks (`#EBEBEB` light, `#222222` dark) with subtle low-contrast opacity pulse only when demonstrating a loading state. Never use bright gradient shimmer sweeps.
- Include realistic state switches (empty, loading, populated, error) when prototyping an app view.

### Minimal monochrome (B&W)
Use for clean finished pages, personal sites, technical docs, diagrams, editorial essays, and distraction-free tools.
- Pure black, white, and at most 4 calibrated neutral gray steps (light: `#FFFFFF`, `#F7F7F7`, `#E5E5E5`, `#525252`, `#0A0A0A`; dark: `#0A0A0A`, `#141414`, `#262626`, `#8F8F8F`, `#F5F5F5`).
- Hierarchy comes strictly from type scale, weight, alignment, negative space, and `1px` hairline dividers.
- No drop shadows, no gradients, no colored pills. Emphasis uses solid ink inversion (black pill or button with white text, or reversed in dark mode) or crisp underlines.

### Production domain-adaptive
Use for finished products, landing pages, rich visuals, and brand-expressive work.
- Load `references/aesthetic-directions.md` and select one clear direction (Swiss/editorial, utilitarian tool, warm studio/paper, or technical archival) that fits the subject matter.

## Reference routing

Load only the reference files needed for the current task. Do not load all of them by default.

- `references/anti-slop-catalog.md`: Concrete banned patterns and replacements across web UI, copy, diagrams, images, and charts. Load when designing from scratch or auditing an existing visual for AI tells.
- `references/aesthetic-directions.md`: Blank-slate visual systems (Minimal B&W, Wireframe/Skeleton, Swiss/Editorial, Utilitarian Tool, Warm Studio/Paper, Technical Archival) with exact tokens, typography pairings, and layout rules.
- `references/web-interfaces.md`: Layout grids, typography mechanics, color/dark-mode discipline, interactive states, responsive behavior, motion restraint, and wireframe HTML/CSS patterns.
- `references/diagrams-and-svg.md`: Custom SVGs, architecture/flow/sequence diagrams, HTML+SVG hybrid diagrams, and technical figures. For LaTeX academic paper figures, also follow `andrew-research-writing/references/figures.md`.
- `references/image-generation.md`: Art-direction prompt structure, physical mediums, lighting, composition, and B&W/editorial/photographic recipes for image-generation tools.
- `references/data-visualization.md`: Minimal-ink charts, honest scales, direct labeling, small multiples, tables, and dashboards.

## Universal visual craft laws

1. **Token restraint.** Define semantic tokens (`--bg`, `--surface`, `--ink`, `--ink-muted`, `--border`, `--accent`) first. Keep 90% or more of any interface neutral canvas and ink.
2. **Proximity over boxes.** Group related items with tighter internal spacing and wider external whitespace before reaching for borders or cards. Never nest bordered cards inside bordered cards.
3. **One focal point per viewport.** A page, diagram, or image needs one obvious entry point for the eye. When every card glows, bolds, or badges for attention, nothing stands out.
4. **Consistent spatial grid.** Snap layout spacing and SVG coordinates to a `4px` or `8px` scale. Align edges deliberately so elements share vertical and horizontal rails.
5. **Honest contrast and sizing.** Keep body text at or above `4.5:1` contrast (WCAG AA) and UI borders/large headings at or above `3:1`. Never let diagram text shrink below legible reading size at its real display width.

## Visual verification loop (mandatory)

Never declare visual work complete from source code or prompts alone.

1. **Render the real artifact:**
   - **Standalone HTML visual shown in chat:** Check with `html_preview` first, inspect the returned PNG and `contentHeight`, fix issues, then display with `html_render` (or save `.png` if the user asked for a file to post or export).
   - **Web app or local page:** Capture desktop (`~1280px`) and mobile (`~390px`) screenshots when browser verification is requested or via headless render/screenshot scripts, and inspect the saved PNGs via `read_file`. Respect harness rules on not opening shared browser preview tabs unasked.
   - **SVG diagram:** Rasterize to PNG at target display width (for example `rsvg-convert -w 1200 diagram.svg -o /tmp/diagram.png` or `html_preview` wrapping the SVG) and view the PNG.
   - **Generated image:** Open the generated PNG/WebP with `read_file` and inspect every detail.
   - **PDF / TikZ / matplotlib figure:** Render with `pdftoppm -r 200 -png -singlefile` and inspect the PNG.
2. **Run the 2-second squint test and detail scan on the rendered image:**
   - Does the eye land immediately on the intended focal point?
   - Is any text clipped, awkwardly wrapped, colliding with a border, or overlapping an arrow?
   - Are margins balanced and edges aligned along clear rails?
   - Do contrast, font size, and line spacing hold up at actual viewing size?
   - Does anything read like an AI template from `references/anti-slop-catalog.md`?
3. **Fix defects and re-render** until the rendered image passes cleanly.

## Pre-finish anti-slop gate

Before returning the work, verify every item:

1. Fidelity matches the request (no unrequested polish on wireframes, skeletons, or minimal B&W).
2. Palette stays within the token budget (no random rainbow boxes or purple/cyan neon defaults).
3. Typography uses 4 to 5 intentional sizes with proper line-height, tracking, and `tabular-nums` on numbers.
4. Layout relies on spacing, alignment, and hairline rules rather than nested card soup.
5. Every visible string is plain, concrete, and free of AI buzzwords, em dashes, and fake placeholder clichés.
6. Every interactive element has visible hover, focus-visible, and disabled states (for UI).
7. Every diagram edge routes cleanly with readable, unclipped labels (for diagrams and charts).
8. The actual rendered pixels were inspected and verified.
