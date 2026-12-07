# Maintaining Andrew's skills

When creating, importing, or updating a personal skill, put its complete directory in `skills/<name>/`. Keep its `SKILL.md`, references, scripts, metadata, and any upstream license together.

In the same task, follow the [setup instructions](README.md#install-a-skill) to install or refresh the skill across Andrew's configured harnesses. Keep the shared install in `~/.agents/skills/<name>/`, symlink it into Codex, Claude Code, and Cursor where those directory loaders are used, and refresh the real-directory copies used by Antigravity and its T3 Code profiles. Verify that each destination resolves to the updated skill or matches the shared copy.

Keep machine-specific configuration and credentials in the local installation. Preserve local customizations when refreshing an existing skill. Commit the portable skill files in this repository.
