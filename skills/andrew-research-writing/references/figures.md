# Figures and Tables Guide

Load this file whenever you edit a figure, a figure's source code, a caption, or a table. Table formatting rules also live in `references/experiments.md` (Figure/Table Writing Rules). This file adds figure wording, captions, and the build-and-verify loop.

## 1. What each figure must do

1. **Pipeline figure (usually Figure 1).** Shows the whole method at a glance. Its stages map one-to-one onto method subsections, and the method section points to it in its first sentence.
2. **Result figures.** Each panel answers one question from the text. The text says what to look at ("In Figure 2(b), REF lies below the Pareto frontier"), and the figure shows it.
3. **Visual quality is content.** Reviewers judge the paper by its first figure. Check every figure rendered at paper size, not just the source.

## 2. Wording inside figures (Andrew's feedback)

1. **Short plain labels in sentence case.**
   - Before: "offline, once per source task · same for all arms" / "online, per target x · same for all arms"
   - After: "offline preparation" / "online evaluation"
2. **Let the layout carry shared-vs-varying.** Don't repeat qualifiers like "same for all arms" in every label. One dashed box labeled "varies by arm r" around the part that changes already says everything else is shared. Do not chain clauses with middots or slashes. It reads machine-written.
3. **Box bodies say what happens in that stage**, in one or two short clauses with a verb.
   - Before: "gpt-6-luna, 3 / ToolEval passes; memory stripped"
   - After: "gpt-6-luna runs three ToolEval passes and never sees m_r"
   - Before: "≤ 6 steps, 1 call/turn"
   - After: "≤ 6 single-call steps"
4. **Use the paper's exact terms.** Use the same names as the text for arms, models, "donor", "trace", "teacher", "student", "extractor", "cache-first simulator", "1,024-token cap", and "6-step". If the paper says "five non-empty string lists", the figure says "5 lists", not "5-field".
5. **Say the mechanism.**
   - Before: "caches JSON by (category, tool, …)"
   - After: "saves the JSON under a hash of (category, tool, …)"
6. **Compact notation is fine when the plain version won't fit**, e.g. "≤ 1,024 tok" or "Extract & cap". Spell things out only when the symbol makes the reader decode it.
7. **Unslop every string.** No em dashes, no title case, no AI vocabulary.

## 3. Building and sizing

1. **Draw diagrams from source** (standalone TikZ) at the exact final width: `\textwidth` for a two-column `figure*` (6.3in in ACL). Then `width=\textwidth` scales 1:1 and font sizes stay true.
2. **Match the paper's fonts.** Use Times, with about 7pt body and 8pt titles, the same as the matplotlib plots. Keep one color per condition (arm) across every figure.
3. **Build with a script** (e.g. `make_pipeline_fig.py`). It compiles in a temp dir and writes a vector PDF plus a 300-dpi PNG. A temp-dir build cannot collide with someone else compiling the paper.
4. **Figure code follows `andrew-code-style`:**
   - lowercase short comments, no docstring banners;
   - no unused packages and no options that repeat defaults;
   - reuse a TikZ style instead of copying its options by hand;
   - no guards for folders that always exist.

## 4. Verify loop (after every figure change)

1. Render the old version first, e.g. `pdftoppm -r 200 -png -singlefile figures/<fig>.pdf before`, and back up the source.
2. Rebuild. Render `after`, then look at both images.
   - No text runs past its box or overlaps another element.
   - Nothing is clipped at the page edge.
   - The page size is unchanged (`pdfinfo`).
   - The font sizes are unchanged.
3. Watch for this TikZ quirk: the last line of a text node gets slightly less width than the set width. Reword rather than widening boxes.
4. For code-only cleanups (deslop), prove the output is **pixel-identical** (PIL `ImageChops.difference(...).getbbox() is None`) at more than one dpi.
5. Recompile the paper. Confirm the body still ends on the limit page, then sync the submitted PDF.

## 5. Captions

1. **Captions give setting, protocol, and notation. Interpretation goes in the text.**
   - Cut: "Point estimates cross on truncated donors, but subgroup CIs are wide (≈±8 pp…)."
   - Cut: "Stratifying on NM, which memory cannot affect, avoids conditioning on memory-arm behavior."
2. **Give each panel one plain sentence:** "(a) … (b) …". Avoid lead-in labels like "Efficiency frontier plotting …:".
3. **No details readers don't need.** Andrew cut repository folder names (`luna_pilot`, …) from a table caption.
4. **Define every abbreviation the figure or table uses** (e.g. W/L/T, pp/100t, Neg. Tr.).
5. **Captions don't repeat the paragraph** that refers to them.

## 6. Tables

1. Follow `references/experiments.md`:
   - `booktabs` rules, no vertical lines, few horizontal rules;
   - consistent decimals within a column;
   - bold only the best or key cells;
   - one message per table.
2. When a rule conflicts with the venue template (e.g. caption placement), follow the template.
3. Prose cites the key number and points to the table. It does not re-list the whole row. During page-limit trims, these repeats are the first thing to cut.
