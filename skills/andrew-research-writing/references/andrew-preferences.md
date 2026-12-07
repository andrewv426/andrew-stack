# Andrew's Writing Preferences

Always load this file. These rules come from Andrew's direct feedback on a finished course paper (StableToolBench memory-format benchmark, ACL template, 7-page limit). When they conflict with generic advice in the other guides, these win.

## 1. Voice and tone

1. **Student-like, not inflated.** Write like a strong student explaining real work: plain words, short sentences, no hype. Prefer periods over commas, and keep each sentence to one or two commas.
2. **No AI tells.** No em dashes in prose. No stock phrases ("cache misses are not the whole story", "at its core", "the key insight"). No mirror sentences, tidy closers, or mannered verbs. Run `pstack:unslop` on any prose you touch when it is available.
3. **Plain words over jargon.**
   - Before: "Each run writes an immutable manifest (configuration, splits, donors, seed), so resumed runs reuse traces, extractions, and judgments."
   - After: "We save each run's configuration, splits, donors, and seed once and never overwrite them, so resumed runs reuse traces, extractions, and judgments."
4. **One name per concept**, everywhere: body, title, figure labels, captions. Pick it once (e.g. "memory format", "trace", "donor", "arm") and keep it.

## 2. "We" in the method section only

We designed the system, so the method or proposed-approach section says "we" for every design choice. Never credit our choices to the system or to "it".

- Before: "An advisory prefix tells the student to check memory against the query, schemas, and live observations. It also says to copy a donor ID only if this episode produced it."
- After: "Second, we prepend an advisory that tells the student to check memory against the query, schemas, and live observations, and to copy a donor ID only if this episode produced it."
- Before: "Donor selection runs offline, before any model call. It assigns each target one donor."
- After: "We select donors offline, before any model call, and assign each target one donor."
- Before: "On a miss, the backend hashes (category, tool, api, args, settings)…"
- After: "On a miss, we hash (category, tool, api, args, settings)…"

Scope rules:
- Apply this only to the method / proposed-approach section. Leave the existing neutral phrasing in Introduction, Related Work, Experimental Settings, Results, and Limitations. ("we should only do this for proposed approach ofc")
- "It" is fine for behavior we do not control, e.g. "Its answers can vary" about an LLM simulator.
- After a voice pass, grep for subject-verb agreement slips ("we hash … and uses").

## 3. Explaining how things work (teach style)

In the Introduction setup, the method section, and the metrics paragraph:
1. Define the thing in plain words first, then the concrete mechanism, then why it is done that way.
2. Define every term before its first reuse (trace, arm, confounder, SoPR, pp, G1).
3. Say what happens, not how it feels.
   - Example: "Live RapidAPI endpoints were unavailable, so we use an LLM simulator for calls the cache cannot answer. Its answers can vary, so two arms could see different outputs for the same call. To prevent this backend drift, we first look up each call in the released cache…"
4. Explain statistics plainly. For example: "The 95% tool-clustered bootstrap CI is the middle 95% of gains over 10,000 such resamples."

## 4. Abstract

The abstract must read like an abstract, not a results table.

- Structure: task → gap in prior work → what we built → why it isolates the question → a few headline results in words.
- Keep it to about four numbers. No CIs, p-values, token counts, per-arm score lists, or code-style arm names (`NM`, `RAW`); spell the conditions out in plain words.
- One message per sentence. Do not join two unrelated results with "and".
- Before (rejected): "…RAW gives the largest gain, raising SoPR from 9.17% under NM to 13.92% (+4.75 pp, 95% tool-clustered CI [+1.20, +8.54], p=0.015). SKILL reaches 12.50% (+3.33 pp, p=0.082) with 72% fewer tokens than RAW (194.6 vs. 685.2), and SUM reaches 11.50%…"
- After (kept): "Across 200 tool-use tasks, raw traces give the largest and most consistent gain, raising the solvable pass rate from 9.2% to 13.9%. Structured skills recover about 70% of that gain with roughly a quarter of the tokens, although this smaller gain is not statistically significant. In contrast, a single refinement pass adds tokens without improving results."

## 5. Limitations

- Keep limitations about scope: task split, offline/simulated setup, fixed model pairing, step budget, single rollout.
- Cut bookkeeping gaps that read as excuses. Andrew removed this one: "Finally, we did not save full transcripts, so we cannot report teacher solve rates on source tasks, qualitative error coding, invalid-call diagnostics, latency, or cost."
- Each paragraph still needs a topic sentence. If paragraph 2 starts with "Our design also…", paragraph 1 must have a parallel opener.

## 6. Page-limit trimming protocol

Andrew asked to run this skill *before* trimming so the style survives.

1. Load the section guide for each section you will cut, and reverse-outline it before cutting.
2. Cut in this order:
   - numbers the prose repeats from a table or figure;
   - statements repeated across sections (e.g. a "practical guidance" paragraph that duplicates the Conclusion);
   - details readers do not need (repo folder names, CLI flags, raw call counts);
   - discussion inside captions;
   - related-work numbers nothing else uses.
3. Never cut:
   - topic sentences;
   - transitions;
   - the section roadmap sentence;
   - the evidence behind a caveat;
   - the consequence sentence that closes a paragraph.
4. Every addition must name an equal-length cut.
5. Recompile after each batch. The body must end on the limit page (`pdftotext -f N -l N+1 -layout main.pdf - | grep -nE "Conclusion|References"`). The log must have 0 errors, undefined refs, and overfull boxes (`grep -cE "^! |undefined|Overfull" main.log`). Copy the PDF to the submitted path.
6. A merged paragraph must not carry two messages. Split it instead. For example, the Conclusion became one evidence paragraph and one lessons + future-work paragraph.

## 7. Verify before calling it done

1. **Numbers.** Every number in prose matches the tables and the metrics file (e.g. `metrics.json`). Check orderings too: "followed by X" must really be the next-largest value.
2. **Implementation claims.** Wording about the system matches the code. For example, the retry-on-token-limit and lock-striping sentences were checked against `engine.py`.
3. **References are real.** Verify every bib entry with live lookups: title, authors in order, year, venue. Update arXiv entries that have since been published. Check that each in-text claim matches what the cited paper actually says.
4. **Assignment rubric.** When the paper answers an assignment or call for papers, map every required item to a clearly labeled place. Novelty must be stated explicitly. The dataset must be described as a dataset. Baselines and metrics must be named and defined.
5. **Links.** Any repo the paper says "we release" must be public.

## 8. Reporting and delegation

- When rewriting, report **Before / After** for each changed paragraph, grouped by section, with a one-line reason. For large passes, write the full set to a file and show the most substantial ones in chat.
- Flag any conflict between these rules, the section guides, and the page limit, and say how you resolved it.
- When delegating sections to subagents, put the rules from this file into each brief. Tell subagents editing the same `.tex` not to compile it at the same time as another agent.
