---
name: andrew-code-style
description: Apply Andrew's coding style across languages when writing, editing, or reviewing code. Keep the diff focused, the logic direct, and inline comments short and casual.
---

# Andrew's code style

Match the surrounding code's naming, layout, and idioms. Follow the project's formatter, lint rules, and public contracts. Use these defaults where the project leaves room.

## Keep the change small

- Make the requested behavior work through its normal entry points. Leave unrelated code and formatting alone.
- Use existing code and ordinary language features first. Keep one-off logic at the call site. Extract a helper when it removes meaningful duplication or gives a distinct operation a clear name.
- Keep checks that enforce a real input boundary, caller contract, or failure case. Trust guarantees already established upstream.
- Run the project's existing checks. Add tests when requested, required by the project, or needed to catch a specific regression that existing coverage would miss.

## Make the logic easy to follow

- Keep control flow flat and visible. Prefer a plain loop or branch when it makes the order of work easier to see. Use a short library idiom when it reads more clearly.
- Use the language's standard collections and types directly. Introduce a wrapper or abstraction when it owns a real responsibility.
- Declare values close to their use and keep each local focused on one job. Use short, concrete names that fit the file. Common loop and counting names are fine when their meaning is clear nearby.

## Comment like Andrew

- Write implementation comments in lowercase, in plain, casual language, with no trailing period. Preserve spelling and case that carry meaning, such as identifiers and acronyms.
- Keep each comment short and next to the code it describes. Use it to explain a constraint, a non-obvious choice, or a step that helps the reader follow a longer flow.
- For standalone step comments, omit the space after the comment marker when the project allows it. Follow the language and project conventions for API docs and tooling directives.
- Skip comments that repeat the next line, decorative dividers, and long walkthroughs inside functions.
