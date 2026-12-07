# Web interfaces and pages

Load this file when designing or building HTML/CSS/React pages, web applications, landing pages, wireframes, or skeleton prototypes.

## 1. Layout and spatial geometry

- **Spacing scale:** Stick to `4px` and `8px` multiples (`4, 8, 12, 16, 24, 32, 48, 64, 96`). Never pick arbitrary gaps like `19px` or `37px`.
- **Proximity law:** Space inside a group must be strictly smaller than space between sibling groups, which must be smaller than space between page sections (for example `8px` inside a label+value pair, `24px` between items, `64px` to `96px` between sections).
- **Line measure:** Cap readable prose at `55ch` to `70ch` (`~620px` to `720px` at `16px`). Keep marketing/editorial containers around `1080px` to `1280px`; use full-width fluid shells (`100vw`) only for real workspaces (IDEs, split editors, tables, maps).
- **Structure without card soup:** Default to open canvas layouts separated by whitespace and `1px solid var(--border)` hairline rules. Put a bordered surface around a block only when it represents a distinct interactive unit, a raised overlay, or a compact summary strip. Never nest a bordered card inside another bordered card.
- **Rhythm variation across a page:** Do not stack four centered-text sections in a row. Alternate structural patterns so the reader scans quickly:
  - Hero: left-aligned headline + short concrete value statement + primary action paired with a real product visual, live demo, or crisp diagram (not a generic decorative orb).
  - Details: 2-column asymmetric split (sticky label column on left, structured content on right) or clean border-divided feature index.
  - Proof / specs: structured table, real code/CLI block, or minimal-ink benchmark chart.
  - Footer: compact single-row or clean 3-column index, no giant newsletter bloat unless requested.

## 2. Typography mechanics

Use at most **4 to 5 distinct font sizes** across a screen. Too many near-identical sizes (`13px`, `14px`, `15px`, `16px`) destroy hierarchy.

- **Web / editorial page scale:**
  - Display hero: `clamp(2rem, 4.5vw, 3.5rem)`, `line-height: 1.06`, `letter-spacing: -0.03em`, `text-wrap: balance`.
  - Section H2: `clamp(1.375rem, 2.2vw, 1.875rem)`, `line-height: 1.18`, `letter-spacing: -0.02em`.
  - Group H3: `1.0625rem` to `1.125rem`, `line-height: 1.3`, weight `600`.
  - Body: `1rem` (`16px`) or `0.9375rem` (`15px`), `line-height: 1.6`, `text-wrap: pretty`.
  - Meta / caption / micro-label: `0.75rem` to `0.8125rem` (`12px` to `13px`), `color: var(--ink-muted)`. If uppercase, add `letter-spacing: 0.06em`.
- **Dense app UI scale:**
  - Page title: `1.25rem` (`20px`), `line-height: 1.25`, weight `600`, `letter-spacing: -0.015em`.
  - Section header: `0.875rem` (`14px`), weight `600`.
  - Body / controls / table cells: `0.8125rem` to `0.875rem` (`13px` to `14px`), `line-height: 1.45`.
  - Metadata / timestamps / shortcuts: `0.75rem` (`12px`).
- **Numeric alignment:** Apply `font-variant-numeric: tabular-nums` to all tables, metrics, counters, prices, timestamps, and progress indicators.
- **Weight discipline:** Reserve `font-weight: 700` for small dense labels or high-contrast B&W editorial. Large display text looks sharper at `500` or `600` (`400` for display serifs).

## 3. Color, elevation, and dark mode

- **CSS custom properties first:** Always define a compact token block in `:root` (`--bg`, `--surface`, `--ink`, `--ink-muted`, `--border`, `--accent`, `--accent-ink`) so switching between light, dark, minimal B&W, or wireframe requires changing only one token block.
- **Neutral majority:** Keep 90% or more of pixels in neutral canvas and ink. Use the single accent only for primary buttons, active nav/tab indicators, focus rings, or key data callouts.
- **Elevation hierarchy:** Prefer `1px` crisp borders and subtle surface tint steps (`2%` to `4%` lightness shift) over drop shadows. Reserve shadows for floating popovers, dropdowns, and modals (`0 8px 24px rgba(0, 0, 0, 0.08)` in light mode).
- **Dark mode rules:**
  - Use `#0B0B0D` to `#121316` base canvas for apps (`#0A0A0A` only for intentional high-contrast B&W editorial).
  - Step raised surfaces *lighter* (`#141518`, `#1C1E22`) instead of relying on invisible dark shadows.
  - Use `#E9EAEB` for primary ink rather than pure `#FFFFFF` on long reading surfaces to prevent halation.
  - Use low-opacity white borders (`rgba(255, 255, 255, 0.09)`) for hairline separation.
  - Slightly reduce accent saturation and lift lightness so interactive text stays at or above `4.5:1` contrast.

## 4. Controls, states, and real-world edge cases

Every interactive UI must look complete in all states, not just the happy path:

- **Interactive states:** Style `:hover`, `:active`, `:disabled`, and `:focus-visible` (`outline: 2px solid var(--accent); outline-offset: 2px;` or `var(--ink)` in monochrome). Never strip focus outlines without replacing them.
- **Button hierarchy:** At most one primary solid button per viewport or dialog. Secondary actions use crisp `1px` outline buttons or plain text buttons. Destructive actions use muted danger styling until hovered or inside confirmation dialogs.
- **Empty, loading, and error states:**
  - Empty: plain 1-sentence statement + single direct action button. No cutesy mascot illustrations or exclamation marks.
  - Loading: flat monochrome skeleton blocks matching the exact height and width distribution of real rows, with zero layout shift when content loads.
  - Error: state what failed and what the user can do next in plain text.
- **Long text and overflow:** Test long usernames, 3-line titles, missing avatars, and large numbers. Apply `min-width: 0` on flex/grid children that wrap or truncate (`overflow: hidden; text-overflow: ellipsis; white-space: nowrap`).
- **Icons:** Use monochrome stroke icons (`1.5px` stroke, `14px` to `18px`) only when they speed up scanning (nav, button affordances, status). Never wrap icons in pastel circles next to headings.

## 5. Wireframe and skeleton CSS patterns

When the fidelity mode is `wireframe` or `skeleton`, use structural CSS directly rather than faking a wireframe with a bloated theme:

```css
/* Minimal wireframe tokens */
:root {
  --bg: #ffffff;
  --surface: #f5f5f5;
  --ink: #111111;
  --ink-muted: #666666;
  --border: #111111;
  --border-subtle: #cccccc;
}

/* Framed media placeholder with subtle diagonal cross */
.wf-media {
  position: relative;
  display: grid;
  place-items: center;
  border: 1px solid var(--border);
  background:
    linear-gradient(to top right, transparent calc(50% - 0.5px), #d4d4d4 50%, transparent calc(50% + 0.5px)),
    linear-gradient(to bottom right, transparent calc(50% - 0.5px), #d4d4d4 50%, transparent calc(50% + 0.5px)),
    var(--surface);
  color: var(--ink-muted);
  font: 12px/1 ui-monospace, monospace;
}

/* Flat skeleton block (no rainbow shimmer) */
.skel-line {
  height: 12px;
  border-radius: 3px;
  background: #e8e8e8;
}
```

Include a small header bar or toggle only when the user wants to switch between wireframe annotations or skeleton states (empty / loading / populated).

## 6. Motion restraint

- Keep transitions crisp and functional: `120ms` to `180ms ease-out` for hover/border/background changes; `200ms` to `260ms cubic-bezier(0.2, 0.8, 0.2, 1)` for drawers, modals, and tab indicators.
- Never animate paragraphs fading up one by one on page load or scroll unless building an explicit interactive narrative.
- Always include:
  ```css
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
      animation-duration: 0.01ms !important;
      transition-duration: 0.01ms !important;
    }
  }
  ```

## 7. Responsive and browser checks

- Check both desktop (`1280px` wide) and narrow/mobile (`390px` wide) layouts.
- Collapse multi-column grids cleanly (`grid-template-columns: repeat(auto-fit, minmax(min(260px, 100%), 1fr))` or explicit breakpoints) so there is zero horizontal overflow (`scrollWidth <= clientWidth`).
- For standalone HTML previews in chat (`html_preview` / `html_render`), make the file 100% self-contained (inline `<style>`, inline `<script>`, clean system font fallback stack, no broken external CDN assets) and verify no console errors or clipped heights.
