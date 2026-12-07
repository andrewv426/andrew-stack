---
name: andrew-rebuild-app
description: Use /andrew-rebuild-app to rebuild the app Andrew is testing from the intended checkout and launch the fresh build for local testing.
metadata:
  short-description: Rebuild and relaunch the app under test
---

# /andrew-rebuild-app

Run `/andrew-rebuild-app` for the app under test in the current context. The command can also include an app, checkout, PR, or build target.

1. Identify the app and source from Andrew's request, the test session, and the current checkout. Check the branch, commit, and working-tree state. If Andrew names a PR or ref, use its matching worktree when available. Preserve local changes and ask only if more than one plausible target remains.
2. Read the project's instructions and build entry points. Use its documented local testing workflow, including the appropriate build configuration, signing, packaging, simulator, or VM when applicable. Build the artifact needed to run the app in the intended test environment.
3. Refresh the test installation or run target with that build and launch it. For an installed desktop app, verify the destination belongs to the intended app before replacing it, preserve its data, and restart only that app. When testing from Spotlight, use the project's documented install location or the confirmed location of the app Andrew is replacing. Run UI checks in the project's designated test environment.
4. Verify that the launched instance is using the fresh build. Check the running executable path, installed build version, or equivalent runtime evidence for the target. Run the applicable smoke or packaging checks and report their actual outcomes.

Report the app, source branch and commit or PR, any local changes included in the build, the artifact or install path, and the launch and verification results. If a prerequisite blocks a step, name it and say what remains.
