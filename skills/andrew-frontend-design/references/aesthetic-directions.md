# Aesthetic directions

Load this file when starting from a blank slate (no existing design system). Pick **one** direction that fits the subject matter and requested fidelity. Never blend two incompatible directions into one screen.

## Quick selection matrix

| Need or domain | Direction | Accent budget |
| :--- | :--- | :--- |
| Early layout, page structure, IA, review before visual styling | 1. Wireframe draft | 0 |
| App shell, responsive grid, loading/empty/populated flows | 2. Skeleton prototype | 0 |
| Pure B&W site, minimalist portfolio, distraction-free tool, monochrome diagram | 3. Minimal monochrome (B&W) | 0 |
| Essays, portfolios, research showcases, clean product launches, docs | 4. Swiss / typographic editorial | 0 or 1 |
| Web apps, developer tools, workspaces, dense operational dashboards | 5. Utilitarian tool craft | 1 (+ semantic status only) |
| Writing apps, cultural/creative sites, consumer products, personal homepages | 6. Warm studio / editorial paper | 1 muted mineral tone |
| Infrastructure, CLI tools, benchmarks, system architecture explorers | 7. Technical archival | 1 signal accent |

---

## 1. Wireframe draft

**Best for:** Fast structural exploration, client/team layout alignment, diagramming a screen before committing to polish.

- **Tokens:**
  - `--bg: #FFFFFF`
  - `--surface: #F5F5F5` (media placeholders, secondary blocks)
  - `--ink: #111111`
  - `--ink-muted: #666666`
  - `--border: #111111` (structural outline) and `--border-subtle: #CCCCCC` (internal guides)
- **Typography:** System sans or clean monospace (`ui-monospace, "IBM Plex Mono", monospace`) for structural honesty. Size differences carry hierarchy (`28px` title, `16px` section, `13px` body/meta).
- **Surface rules:** `1px` crisp borders, `0px` to `4px` radius, zero shadows, zero color. Media slots use a framed box with subtle diagonal cross lines (`svg` or CSS linear-gradient) and a plain dimension label (`16:9 hero media`).
- **Annotations:** If explaining layout intent, add compact numbered markers (`1`, `2`, `3` in small inverted black squares) paired with a side or bottom legend. Keep annotations easy to strip.
- **Avoid:** Realistic stock photos, subtle colored buttons, drop shadows, or polished brand logos that distract reviewers from structure.

## 2. Skeleton / layout prototype

**Best for:** Testing responsive grids, navigation ergonomics, split-pane ratios, and loading/empty states in real HTML/CSS.

- **Tokens (light / dark):**
  - Light: `--bg: #FFFFFF`, `--surface: #F7F7F7`, `--skeleton: #E8E8E8`, `--ink: #111111`, `--ink-muted: #6E6E6E`, `--border: #E5E5E5`
  - Dark: `--bg: #0E0E0F`, `--surface: #161618`, `--skeleton: #262629`, `--ink: #F2F2F2`, `--ink-muted: #8E8E93`, `--border: #262629`
- **Typography:** Real target font scale and line heights on navigation, headings, and controls; flat rounded bars (`height: 12px` to `20px`, `border-radius: 3px`) with realistic varying widths (`72%`, `94%`, `58%`) for loading rows.
- **Surface rules:** Real layout geometry (`sticky` headers, scroll containers, responsive columns). Optional gentle opacity pulse (`0.55` to `1`, `1.8s ease-in-out`) only when demonstrating a loading state.
- **Avoid:** Uniform 100%-width placeholder bars, flashy rainbow shimmer gradients, or hardcoded fake marketing copy when structural slots are requested.

## 3. Minimal monochrome (B&W)

**Best for:** High-taste minimalist pages, portfolios, technical writing, architecture diagrams, and tools where content carries the visual weight.

- **Tokens (Crisp Light B&W):**
  - `--bg: #FFFFFF`
  - `--surface: #F7F7F7`
  - `--ink: #0A0A0A`
  - `--ink-muted: #595959`
  - `--border: #E5E5E5`
  - `--border-strong: #0A0A0A`
- **Tokens (High-Contrast Dark B&W):**
  - `--bg: #0A0A0A`
  - `--surface: #141414`
  - `--ink: #F5F5F5`
  - `--ink-muted: #8E8E8E`
  - `--border: #262626`
  - `--border-strong: #F5F5F5`
- **Typography:** Crisp neo-grotesk (`Inter`, `Helvetica Neue`, `Geist`, `IBM Plex Sans`) or editorial serif (`Newsreader`, `Instrument Serif`, `Times` for print feel) paired with monospace for indices and dates. Strong scale contrast (for example `44px` display vs `15px` body vs `12px` mono meta).
- **Surface rules:** Hairline `1px` horizontal rules between sections, zero drop shadows, zero color accents. Primary CTA uses full ink inversion (`background: var(--ink); color: var(--bg)`). Secondary actions use `1px solid var(--border-strong)` or plain `1px` underlined text links with `text-underline-offset: 3px`.
- **Visual contrast:** Rely on whitespace ratios, crisp black-and-white photography or technical ink line art, and razor-sharp alignment.
- **Avoid:** Slipping in colored pills, tinted backgrounds, or weak gray-on-gray text that fails contrast.

## 4. Swiss / typographic editorial

**Best for:** Research showcases, design/engineering portfolios, long-form explainers, product launches that rely on clarity and authority.

- **Tokens:**
  - `--bg: #FAFAFA` or `#FFFFFF`
  - `--surface: #F2F2F0`
  - `--ink: #111111`
  - `--ink-muted: #5C5C5C`
  - `--border: #DCDCD8`
  - `--accent`: Pick one disciplined ink accent (`#D9381E` vermilion, `#1D4ED8` cobalt, or `#166534` deep green), used on at most 5% of pixels (primary action, active indicator, or key chart series).
- **Typography:** Neo-grotesk display + body (`IBM Plex Sans`, `Instrument Sans`, `Plus Jakarta Sans`, or `Inter` with tight `-0.03em` display tracking) + monospace section numbers (`01`, `02`, `03`).
- **Layout:** Explicit 12-column grid with asymmetric splits (such as 4-column sticky label/index rail + 8-column content flow). Strong horizontal rule separators. Generous top/bottom section rhythm (`64px` to `96px`).
- **Avoid:** Centered boilerplate heroes, rounded bubbly cards, or soft pastel gradients.

## 5. Utilitarian tool craft

**Best for:** SaaS workspaces, developer tools, admin panels, data explorers, Linear/Stripe/Apple HIG-grade interfaces.

- **Tokens (Light):**
  - `--bg: #FFFFFF`, `--surface: #F8F8F9`, `--surface-raised: #FFFFFF`
  - `--ink: #111113`, `--ink-muted: #60646C`
  - `--border: rgba(0, 0, 0, 0.09)`, `--border-strong: rgba(0, 0, 0, 0.16)`
  - `--accent: #2563EB` (or domain-appropriate single brand hue)
- **Tokens (Dark):**
  - `--bg: #0C0D0F`, `--surface: #131518`, `--surface-raised: #1A1D21`
  - `--ink: #ECEEF0`, `--ink-muted: #8B9098`
  - `--border: rgba(255, 255, 255, 0.08)`, `--border-strong: rgba(255, 255, 255, 0.16)`
  - `--accent: #4C8BF5` (slightly lifted lightness, moderated saturation)
- **Semantic status tokens (use only for real state, never decoration):** Success `#15803D` / `#34D399`, Warning `#B45309` / `#FBBF24`, Danger `#B91C1C` / `#F87171`.
- **Typography:** Clean UI sans (`Inter`, `Geist`, `IBM Plex Sans`, or `-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`) at `13px` to `14px` body, `tabular-nums` on every counter/table/timestamp, monospace (`JetBrains Mono`, `Geist Mono`, `ui-monospace`) for IDs, paths, shortcuts, and code.
- **Controls & density:** Compact `28px` to `36px` control heights, `6px` border radius, crisp `1px` borders, subtle `0 1px 2px rgba(0,0,0,0.05)` shadow on light raised controls only. Keyboard shortcut hints (`⌘K`) muted and unobtrusive.
- **Avoid:** Marketing fluff inside app chrome, giant empty padding that wastes workspace area, or neon glow borders.

## 6. Warm studio / editorial paper

**Best for:** Writing tools, essays, independent consumer software, personal homepages, publishing and creative studios.

- **Tokens:**
  - `--bg: #FAF8F4` (warm paper)
  - `--surface: #F2EFE8`
  - `--ink: #1C1B19` (warm charcoal, never harsh `#000000`)
  - `--ink-muted: #66635C`
  - `--border: #E4DFD5`
  - `--accent`: One organic mineral tone (`#9A4A2E` terracotta, `#3D5A45` moss/olive, or `#2F4858` slate).
- **Typography:** Editorial serif display (`Newsreader`, `Source Serif 4`, `Instrument Serif`, `Lora`) paired with clean neutral sans body (`IBM Plex Sans`, `Inter`, `Plus Jakarta Sans`) or readable serif body (`Newsreader` at `17px` to `19px`, `line-height: 1.65`) for long-form reading.
- **Surface rules:** Quiet negative space, soft hairline dividers, natural photography or black-ink/risograph illustrations blended cleanly into the paper tone (`mix-blend-mode: multiply` for white-ground line art).
- **Avoid:** Cold `#0000FF` hyperlinks, sterile blue-gray Tailwind defaults (`slate-900`), or flashy spring animations.

## 7. Technical archival

**Best for:** Engineering documentation, benchmarks, research demos, CLI/systems sites, hardware/protocol specs.

- **Tokens (Light paper / Graphite dark):**
  - Light: `--bg: #F9F9F7`, `--surface: #F0F0EC`, `--ink: #141413`, `--ink-muted: #5E5E59`, `--border: #D9D9D2`, `--accent: #B45309` (signal amber) or `#1D4ED8` (technical blue).
  - Dark: `--bg: #111210`, `--surface: #181A17`, `--ink: #E8E8E3`, `--ink-muted: #8C8E86`, `--border: #2A2C27`, `--accent: #E5A035`.
- **Typography:** Crisp sans or monospace headings + readable sans body + heavy use of monospace for tables, indices, specs, and metadata (`IBM Plex Mono`, `JetBrains Mono`, `Berkeley Mono` fallback stack).
- **Surface rules:** Sharp `0px` to `3px` corners, structured hairline tables, numbered figures (`Fig. 1`), crisp monochrome SVG schematics.
- **Avoid:** Hacker-movie green-on-black Matrix clichés, fake terminal boot animations, or glowing CRT scanlines.

---

## Typography selection quick reference

Pick fonts intentionally rather than chasing novelty. Neutral fonts like `Inter` or system UI are **not** slop when tracked, sized, and spaced with discipline in a utilitarian tool; slop is unadjusted browser defaults with weak hierarchy.

| Role | Reliable picks | Tuning notes |
| :--- | :--- | :--- |
| Neutral UI / Swiss sans | `Inter`, `IBM Plex Sans`, `Geist`, `Instrument Sans`, system UI | Display (`>=32px`): `letter-spacing: -0.025em` to `-0.035em`, `line-height: 1.08` to `1.15`. Body: `line-height: 1.5` to `1.6`. |
| Editorial display serif | `Newsreader`, `Instrument Serif`, `Source Serif 4`, `Fraunces` (restrained optical size) | Pair with a quiet sans for UI controls and metadata. Keep italic use sparse. |
| Technical monospace | `IBM Plex Mono`, `JetBrains Mono`, `Geist Mono`, `ui-monospace` | Size 1px smaller than adjacent sans (`12px` to `13px`) so x-heights visually match. |
| Pure offline / standalone HTML | System stacks (`-apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif` / `Georgia, "Times New Roman", serif` / `ui-monospace, SFMono-Regular, Menlo, monospace`) | Always provide clean fallback stacks so local/offline renders never fall back to Times unintentionally. |
