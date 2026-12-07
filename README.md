# Andrew Stack

Personal agent skills for app development and testing, research writing, tutoring, and job tracking. Each directory in [skills](skills/) contains its own `SKILL.md` and supporting files.

## Install a skill

Run the following in a POSIX shell such as `sh` from the repository root after setting `skill` to the directory name. Repeat for each skill you want to install.

```sh
skill=andrew-rebuild-app
shared="$HOME/.agents/skills/$skill"

mkdir -p "$HOME/.agents/skills"
if [ ! -e "$shared" ] && [ ! -L "$shared" ]; then
  cp -R "skills/$skill" "$shared"
fi

for root in "${CODEX_HOME:-$HOME/.codex}/skills" "$HOME/.claude/skills" "$HOME/.cursor/skills"; do
  mkdir -p "$root"
  if [ ! -e "$root/$skill" ] && [ ! -L "$root/$skill" ]; then
    ln -s "$shared" "$root/$skill"
  fi
done
```

If a destination already exists, verify that it points to the shared directory before reusing it. To update an installed skill, compare the repo and shared copies with `diff -ru "skills/$skill" "$shared"`, then merge the changes into the shared copy while preserving any local settings. The symlinked harnesses pick up the shared files.

### Antigravity and T3 Code

Copy the shared skill into `~/.gemini/config/skills/<name>/` and into `~/.t3/userdata/providers/antigravity/<profile>/config/skills/<name>/` for every configured Antigravity profile. Use real directories for these installs to match the existing loader and sync setup.

```sh
refresh_antigravity_skill() {
  mkdir -p "$1/$skill"
  rsync -a "$shared/" "$1/$skill/"
}

refresh_antigravity_skill "$HOME/.gemini/config/skills"
for profile in "$HOME/.t3/userdata/providers/antigravity/"*/; do
  [ -d "$profile/config" ] || continue
  refresh_antigravity_skill "$profile/config/skills"
done
```

Check that `SKILL.md` and its supporting files are readable through each link and match the shared copy at each Antigravity destination. Refresh the harness's skill list or start a new session to pick up new entries.

### Skill-specific setup

- **Rebuild app.** To route the literal `/andrew-rebuild-app` message in Codex, add this line to your user-level `AGENTS.md`: “When a message starts with `/andrew-rebuild-app` as a standalone command, read and follow `~/.agents/skills/andrew-rebuild-app/SKILL.md`. Use any text after the command as context for the app or build to test.”
- **Job tracker.** Connect Gmail and Notion and set the Notion data-source ID in your installed local copy of `sync-job-tracker`, or supply it at invocation.
