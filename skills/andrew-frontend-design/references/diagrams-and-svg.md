# Diagrams and technical visuals

Load this file when creating architecture diagrams, system pipelines, flowcharts, sequence diagrams, UI schematics, wireframes-as-SVG, or technical figures.

If the figure belongs in a LaTeX academic paper (TikZ or matplotlib), also load `andrew-research-writing/references/figures.md` and follow its paper-specific font, sizing, and caption rules.

## 1. Choose the right rendering medium

| Artifact | Best medium | Why |
| :--- | :--- | :--- |
| Architecture, pipeline, state machine, conceptual graphic, spot icon | **Hand-crafted SVG** | Exact geometry, crisp vector strokes at any zoom, clean orthogonal arrows, zero layout surprises |
| Rich diagram with multi-line wrapped copy, tables, code snippets, or hover states | **HTML + CSS Grid + SVG connector layer** | Real text wrapping and typography from the browser layout engine, with crisp SVG arrows |
| Academic paper pipeline or math diagram | **Standalone TikZ** (or SVG exported cleanly to PDF) | Matches LaTeX document fonts and exact column width |
| Quick throwaway draft inside a markdown note | **Mermaid** | Fast inline sketch only; upgrade to custom SVG when visual polish matters |

## 2. Geometry, grid, and routing rules

1. **Design to the real display width.** Pick a concrete `viewBox` that matches how the diagram will be viewed, usually `viewBox="0 0 840 H"` or `viewBox="0 0 960 H"` for full-width web/doc visuals, or `viewBox="0 0 720 H"` for inline chat cards. Never draw in a giant `2400px` viewBox with `12px` text that turns unreadable when scaled down.
2. **Generous outer margins.** Leave at least `24px` to `36px` padding inside the `viewBox` on every side so outer strokes, arrowheads, and labels never clip against the canvas edge.
3. **Snap to an 8px grid.** Place box origins (`x`, `y`), widths, heights, and gaps on multiples of `8` (or `4` for fine offsets). Align sibling boxes along shared tops, centers, or baselines.
4. **One primary reading direction.** Flow strictly left-to-right (pipelines, data flows, timelines) or top-to-bottom (request stacks, hierarchies, layered architectures). Route feedback or retry loops cleanly outside the main lane (above or below) rather than snaking back across the middle.
5. **Orthogonal routing over diagonals.** Use horizontal and vertical segments (`M ... H ... V ...`) with small `6px` rounded bends (`Q`) rather than diagonal lines at arbitrary angles. Reorder nodes to eliminate edge crossings before drawing connectors.
6. **Clean arrow termination.** Stop arrows `2px` to `4px` before the target box border (or cleanly touching the border with `refX` calibrated to the arrowhead tip) so the stroke never pokes past the arrowhead tip or collides with box text.

## 3. Typography and label craft inside diagrams

- **Legible sizes at display scale:** For a `720px` to `960px` wide `viewBox`, use:
  - Diagram title (optional, often better as HTML/markdown above): `16px` to `18px`, weight `600`.
  - Group frame label: `11px` to `12px`, muted ink, placed cleanly in the top-left corner inside or seated on the dashed frame.
  - Node title: `13px` to `14px`, weight `600`.
  - Node body / mechanism line: `11.5px` to `12.5px`, muted ink, at most 1 to 2 short lines.
  - Edge label: `11px` to `12px`, placed on a tiny background pill (`fill` matching canvas, `rx="2"`) so the connector never cuts through letters.
- **Short plain labels in sentence case:**
  - State what happens in a box with 1 to 4 words for the title and one short clause with a verb if needed (for example `Cache lookup` / `Hashes (tool, args)`).
  - Never stuff bulleted paragraphs inside a box.
  - Never chain qualifiers with middots or slashes (`Offline · Shared · Once`). Let a dashed enclosing group frame carry the shared property (`Offline preparation`, `Varies per arm`).
- **Prevent text clipping mathematically:** SVG `<text>` does not auto-wrap. Estimate rendered width conservatively (`~0.62 * fontSize * charCount` for sans, `~0.64 * fontSize * charCount` for monospace), add at least `28px` total horizontal padding inside each box, and break multi-line text explicitly with `<tspan x="..." dy="1.35em">`. Always verify visually after rasterizing.

## 4. Visual style and color restraint

- **Monochrome first:** Build the entire diagram so it reads clearly in pure black, white, and gray before adding any color:
  - Canvas: `#FFFFFF` (or `#0C0D0F` for dark mode)
  - Primary node fill: `#FFFFFF` (dark: `#141619`), stroke: `#18181B` `1.5px` (dark: `#E4E4E7`)
  - Secondary / subtle fill: `#F6F6F5` (dark: `#1B1D21`)
  - Group enclosure: dashed `1px` stroke (`stroke-dasharray="4 4"`), `#A1A1AA` (dark: `#52525B`), fill `#FAFAFA` or `none`
  - Connectors: `#3F3F46` `1.5px` (dark: `#A1A1AA`)
- **Semantic color only:** Add color ONLY when it distinguishes something real (for example 1 muted accent for the active/new path, or 2 to 3 restrained tints for distinct trust boundaries such as client, server, storage). Use subtle tinted fills (`8%` to `12%` opacity or high-lightness pastel tint like `#EEF4FF`) with darker matching borders (`#2563EB`) and dark readable ink (`#111111`), never neon fills with white text.
- **Stroke weight hierarchy:**
  - `1px`: group frames, subtle dividers, secondary/optional edges.
  - `1.5px`: standard nodes and connectors.
  - `2px`: primary highlighted path or focal component only.
- **No decoration:** Zero drop shadows, zero glossy gradients, zero thick `3px` colored borders, zero generic clip-art icons inside boxes. Keep corner radius crisp (`4px` to `6px` for system nodes, `0px` to `2px` for archival/wireframe schematics).

## 5. Reusable SVG building blocks

Clean sharp arrowhead marker (does not poke past tip):
```xml
<defs>
  <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5"
          markerWidth="7" markerHeight="7" orient="auto-start-reverse">
    <path d="M 1 1.5 L 9 5 L 1 8.5 z" fill="currentColor" />
  </marker>
</defs>
```

Use `style="color: #3F3F46"` on `<path stroke="currentColor" marker-end="url(#arrow)" />` (or separate named markers per color in renderers that do not support `context-stroke`) so arrowheads always match line color cleanly across Safari, Chrome, and `rsvg-convert`.

## 6. Mandatory diagram inspection checklist

Render the SVG to a PNG at target display width (`rsvg-convert -w 960 file.svg -o /tmp/check.png`, `qlmanage`, or `html_preview`) and open it via `read_file`. Check every item:

1. No text touches or overflows its box border.
2. No connector crosses through text, another box, or an unrelated edge unnecessarily.
3. Every arrowhead aligns squarely with its line and target edge, with matching color.
4. Outer margins have clean breathing room on all 4 sides (zero clipped strokes).
5. Group frames contain their children with even inner padding and legible corner labels.
6. The diagram communicates the main flow within 3 seconds at actual viewing size.
