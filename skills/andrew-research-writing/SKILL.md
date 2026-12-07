---
name: andrew-research-writing
description: >-
  Improve academic paper writing quality for ML/CV/NLP-style papers with clear
  section structure, paragraph flow, and reviewer-facing presentation, in
  Andrew's preferred plain, student-like voice. Use when drafting or revising
  Abstract, Introduction, Related Work, Method, Experiments, or Conclusion;
  editing figures, figure wording, captions, or tables; trimming a paper to a
  page limit; checking claim-support alignment, references, or an assignment
  rubric; performing adversarial self-review before submission; or when the
  user invokes andrew-research-writing.
---

# Research Paper Writing

## Overview

Use this skill to rewrite a research paper into a reviewer-friendly, high-clarity draft.
Prioritize first-impression quality (figures/tables/layout), logical flow, and evidence-backed claims.

## Andrew's Hard Rules (always apply)

Always load `references/andrew-preferences.md` first. It has the full rules and real before/after examples. In short:

1. Plain, student-like voice. No AI tells, no em dashes, no jargon like "immutable manifest". Run `pstack:unslop` on prose you touch.
2. "We" for design choices only in the method / proposed-approach section. Never "It also says…" or "the backend hashes…". Leave the other sections' neutral phrasing alone.
3. Method and setup text in teach style: plain definition, then mechanism, then reason. Define every term before reuse.
4. The abstract reads like an abstract: about four headline numbers, no CIs or p-values, conditions spelled out in words.
5. Limitations cover scope only, not bookkeeping gaps like unsaved transcripts.
6. Before trimming to a page limit, load the section guides and follow the trimming protocol. Cut repeats of table and figure numbers. Never cut topic sentences, transitions, or roadmap sentences. Pay for every addition with a cut.
7. Figures follow `references/figures.md`. Use short plain labels in the paper's exact terms, keep discussion out of captions, and render and check every change.
8. Verify before done:
   - numbers against the tables and metrics file;
   - implementation claims against the code;
   - every reference is real and says what we claim;
   - assignment rubric coverage;
   - the page limit, after recompiling.
9. Report Before / After per changed paragraph.

## Core Workflow

1. Load `references/andrew-preferences.md`.
2. Clarify the paper story before sentence-level edits.
3. Use section-specific guidance in `references/`, plus `references/figures.md` for figures, captions, and tables.
4. Rewrite paragraph-by-paragraph with one message per paragraph.
5. Run reverse outlining after writing each section.
6. Check every major claim in Abstract/Introduction against experimental evidence.
7. Run final-paper adversarial review with `references/paper-review.md`.
8. Recompile, check the page limit and LaTeX log, then run the verification list in `references/andrew-preferences.md` (Section 7).

## Global Principles

1. Keep one paragraph for one message only.
2. State the paragraph message in the first sentence.
3. Make nouns self-contained; define new terms before reusing them.
4. Maintain sentence-to-sentence flow (cause, contrast, consequence, or refinement).
5. Iterate with adversarial self-review: read as a skeptical reviewer.
6. Treat visual quality as core content, not decoration.
7. Use a clean teaser and pipeline figure.
8. Use readable, minimal-ink tables.
9. Keep formatting consistent and tidy.

## Paragraph Clarity Check (Important)

Use this quick test whenever the user asks whether a paragraph "flows" or is clear.

1. Read as an external reader:
   - Does this paragraph have one explicit message?
   - Does the first sentence state what this paragraph will do?
   - Are all key nouns/terms readable without hidden context?
   - Does each sentence connect to the previous one with a clear relation (cause, contrast, consequence, refinement, example)?
2. Run reverse outlining for the current section:
   - Write down thesis/main claim.
   - Write down each paragraph topic sentence.
   - Write down the evidence/explanation points under each paragraph.
   - Check mapping: topic sentence -> thesis, and evidence -> topic sentence.
   - Revise or remove any paragraph that cannot be mapped cleanly.
3. If flow is still weak, add temporary section headers and explicit transition phrases during revision, then remove unnecessary headers before finalizing.

Source reference for this check:

- `references/does-my-writing-flow-source.md`

## Section Guides

Always load:

- Andrew's preferences: `references/andrew-preferences.md`

Load only the needed section file:

- Figures, captions, and tables: `references/figures.md`
- Introduction: `references/introduction.md`
- Abstract: `references/abstract.md`
- Related Work: `references/related-work.md`
- Method: `references/method.md`
- Experiments: `references/experiments.md`
- Conclusion: `references/conclusion.md`
- Paper review (Paper Review): `references/paper-review.md`
- Paragraph clarity source: `references/does-my-writing-flow-source.md`
- Example bank index: `references/examples/index.md`

## Paper Review Core Points

Use `references/paper-review.md` for the full checklist and workflow.

1. Add an end-of-draft self-review question list in five dimensions:
   - contribution,
   - writing clarity,
   - experimental strength,
   - evaluation completeness,
   - method design soundness.
2. Treat claim-evidence alignment as a hard constraint, especially for Abstract and Introduction.
3. Perform adversarial writing: review as a skeptical reviewer and resolve every high-risk question.
4. Revise until major rejection risks are explicitly addressed.

## Execution Rules

1. Build a mini-outline before drafting prose.
2. For each subsection, explicitly include motivation, design, and technical advantage when applicable.
3. Avoid writing style that looks like incremental patching of a naive baseline.
4. Keep terminology stable across the full paper.
5. If a claim cannot be supported by results, weaken or remove the claim.
6. Before finalizing, append and answer a five-dimension self-review question list, then revise the paper based on unresolved items.
7. Do not load all section references (Introduction/Abstract/Related Work/Method/Experiments/Conclusion) at once; load only the specific section guide needed for the current edit target. `references/andrew-preferences.md` is the exception and is always loaded.
8. Respect the page limit as a hard constraint. Name the cut that pays for each addition, and recompile after each batch of edits.

## Output Contract

When asked to rewrite or draft sections, return:

1. A compact section outline (3-7 bullets).
2. Revised paragraphs with explicit paragraph roles (opening/challenge/method/advantage/evidence/limitation).
3. A short self-review checklist covering clarity, flow, terminology consistency, unsupported claims, and missing evidence.
4. A claim-evidence map for each major claim in the revised text using `Claim: ... | Evidence: ... | Status: supported/needs evidence`.
5. **Before / After** for every changed paragraph, grouped by section, with a one-line reason. For large passes, write the full set to a file and show the most substantial changes in chat.
6. Compile and page-limit result, plus any conflict between these rules and the page limit and how it was resolved.
