---
name: andrew-formal-pr
description: >-
  Prepare and open structured, non-verbose formal pull requests in Andrew's
  style using a separate local git worktree and branch, explaining changes and
  end-to-end verification with teach ($pstack:teach), captioned images when
  needed, concise Not verified notes, and zero AI marks or attribution. Use
  when opening or updating a formal PR, or when the user invokes
  andrew-formal-pr.
---

# Andrew's formal PR

Prepare and open a structured, non-verbose formal pull request from an isolated local worktree and branch. Explain what changed, why, and how it was verified using `teach` clarity, with zero marks of AI involvement.

## 1. Separate local worktree and branch

Every PR must live in its own local `git worktree` on a dedicated branch. Never commit or push PR work directly on `main`/`master`, and never reuse an unrelated dirty branch.

1. Check the current workspace and branch with `git worktree list` and `git branch --show-current`.
2. If you are already in a dedicated worktree on a clean, human-named branch for this PR, stay in it.
3. Otherwise, create a separate local worktree and branch from the target base:
   ```bash
   git worktree add ../<repo>-<slug> -b <type>/<slug> <base>
   ```
   Move any uncommitted edits for the PR cleanly into that worktree, then verify `git status` and `git diff` in both checkouts so nothing is lost or duplicated.
4. Use a normal, human-readable branch name such as `feat/session-retry`, `fix/empty-state-crash`, `docs/setup-notes`, or `refactor/token-parser`. Never include AI or tool identifiers (`codex`, `claude`, `cursor`, `copilot`, `gemini`, `antigravity`, `ai`, `agent`, `bot`, `llm`, `gpt`). If the current branch has an AI-branded name, create a clean branch from it and do not push the old branch name.
5. Keep commit history clean. If history needs squashing or reordering on a branch already pushed to a remote, confirm the plan first and verify `git rev-parse HEAD^{tree}` matches the pre-rewrite tree before pushing.

## 2. PR title

Use the convention `<type>: <short human-readable description>`:

- Pick a matching lowercase type (`feat`, `fix`, `bug`, `docs`, `refactor`, `test`, `perf`, `chore`, or the repository's established prefix).
- Keep the description short, natural, sentence-case after the colon, and free of trailing periods or robotic jargon (for example, `bug: avoid stale token after refresh`, `feat: stream build logs in panel`, `docs: add local worktree steps`).

## 3. Writing standard (teach + unslop, non-verbose)

Apply the `teach` skill (`$pstack:teach` in Codex, `pstack:teach` in Claude Code, `teach` in Antigravity) together with `unslop` (`$pstack:unslop` / `unslop`) across the PR body, adapted for a one-shot written artifact:

- Ground every explanation in the real diff, runtime flow, and history. Use `how` and a scoped `why` check when the diff alone leaves intent or mechanics unclear.
- Write in plain spoken English, as a senior engineer explaining the change to a teammate. State the concrete mechanism instead of listing function names or writing abstract filler.
- Stay **non-verbose**. Keep paragraphs to 1 to 3 short sentences, prefer periods over stacked commas, and use active voice. Never write walls of text.
- Omit interactive chat prompts ("want to go deeper?"), framing labels ("at its core", "the key insight", "TL;DR"), em dashes, AI buzzwords, and decorative emojis.

## 4. Required PR structure

Use these exact five top-level sections in this order:

```markdown
## What this changes

## Why

## Changes

## How it was checked

## Reviewer Notes
```

### What this changes

- Explain what changed and how the new behavior works using `teach` style: lead with the concrete mechanism in 1 to 3 tight sentences.
- Place captioned screenshots or recordings here (or beside the matching item in `Changes` or `How it was checked`) when visual evidence clarifies UI changes or user-facing features.

### Why

- Explain the problem, constraint, or bug that forced the change using `teach` style.
- Note why this approach was chosen over an obvious alternative when that decision matters to a reviewer. Keep it brief and concrete.

### Changes

- Walk through specific files (or tightly coupled file groups) in the diff using `teach` style.
- For each entry, explain **what changed and why** in 1 to 2 plain sentences focused on behavior and design intent rather than restating the diff line by line.
- Group mechanical or generated updates (lockfiles, snapshots, renames) into one short line so core logic stays easy to spot.

### How it was checked

- Explain the end-to-end workflow and verification loop that was actually tested using `teach` style: what inputs or state start the loop, what path runs through the system, and what outcome proves it works.
- Include a compact **Mermaid diagram** (` ```mermaid `) when the verification flow crosses multiple steps, layers, or components (such as `flowchart LR` or `sequenceDiagram`) so a reviewer can trace the tested loop quickly. Keep labels short and concrete.
- List the key test commands or checks concisely alongside what they verified without dumping raw logs.
- Include a short **`Not verified`** subsection (`### Not verified`) summarizing what was not verified in plain, non-verbose, human-readable language framed directly in relation to the tests that were run (for example: "Live OAuth redirect against production was not run; the end-to-end suite stubs the token exchange locally."). Keep it tight and skip generic disclaimers.

### Reviewer Notes

- Give the reviewer a fast starting point or reading order for the diff.
- Flag subtle edge cases, risky transitions, rollout or migration constraints, and intentional non-goals.
- Keep it brief; omit filler if there are no special risks.

## 5. Captioned images (when necessary)

Include screenshots, GIFs, or short recordings when the PR touches UI changes or user-facing feature implementations where visuals land faster than prose.

- **Caption every image.** Put a brief, plain caption directly beneath each image (for example, an italic line) stating what state or behavior the reviewer is seeing (such as before/after layout or the active error state).
- Skip images for purely internal changes where visuals add no clarity.

## 6. Zero AI marks (hard gate)

Before pushing or creating/updating the PR, confirm there are no traces of AI generation anywhere in git metadata, PR text, captions, diagrams, or the diff:

- **Branch name**: no AI or tool names (`codex`, `claude`, `cursor`, `copilot`, `gemini`, `antigravity`, `openai`, `anthropic`, `ai`, `agent`, `bot`, `llm`, `gpt`).
- **Commits and trailers**: no `Co-Authored-By:` trailers mentioning an AI, model, or tool; no "Generated with ..." or "Generated by ..." lines; no robot emojis. Rewrite local commits before pushing if any appear.
- **PR title, body, captions, and Mermaid labels**: no tool signatures, no attribution footers, no meta-commentary about an assistant running checks, and no `unslop` AI tells.
- **Diff**: check that no stray scratch comments, generated tool artifacts, or attribution headers entered tracked files.

Run a quick pre-push audit against the base branch:

```bash
git branch --show-current
git log <base>..HEAD --format="%H %an <%ae>%n%B"
git log <base>..HEAD --format="%B" | grep -iE "co-authored-by|generated with|generated by|claude|codex|anthropic|openai|cursor|copilot|gemini|antigravity|🤖" || true
```

Fix any match before pushing.

## 7. Push and open

1. Push the clean branch from the dedicated worktree without bypassing git hooks (unless the user explicitly asks).
2. Open or update the PR targeting the right base branch with the cleaned title and structured body.
