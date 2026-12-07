---
name: andrew-vm-testing
description: Test Andrew’s macOS apps, installers, and browser sign-in flows in a headless Tart VM. Use for UI, keyboard, screenshot, launch and end-to-end verification when the host desktop must stay available.
---

# Andrew’s macOS VM tests

Treat the host desktop as Andrew’s active session. A request to test an app authorizes testing in the guest. Obtain Andrew’s explicit permission for the particular action before driving his desktop, launching or quitting a host app for testing, opening his browser, taking a host screenshot, sending input, or displaying a Tart or Screen Sharing window. Apply this boundary to every delegated tester. Prior permission to install an app or use a file is scoped to that task.

1. Look for the project’s VM runner. In yt-rust use `Scripts/vm-selftest.sh` for the full suite. Its foreground mode takes focus **inside the guest**. Ordinary host shell work such as building, transferring selected inputs, and reading returned logs can continue without opening a window.
2. When starting Tart yourself, select the project’s prepared test guest (Flotion and yt-rust use `flotion-test`). Boot it with `tart run "$vm" --no-graphics --no-audio --no-usb-accessories --no-clipboard`. On Andrew’s Mac, Tart is installed at `~/.local/bin/tart`. Use `tart exec "$vm" true` to check readiness. For UI checks, verify that the guest console belongs to the logged-in guest test user. Coordinate use of a shared guest. Leave an existing session running; stop a guest you started when your test finishes.
3. Transfer the revision under test, including relevant local edits, or the specific release artifact through `tart exec -i`. Use a fresh guest work directory. Keep host directory shares, browser profiles, credentials and Keychain data out of test inputs. Use synthetic data or an explicitly authorized guest test account.
4. Run the app, input driver, browser, and screenshot command **in the guest** through its agent or SSH. For browser handoff, exercise the native Connect action and observe the destination or a loopback callback from the guest browser. Use the in-app driver or guest Accessibility automation for focus-sensitive checks. Collect the guest’s reports, screenshots and exit status, labeling real services and fixtures.
5. If the guest is unavailable, diagnose boot, guest-agent or guest-login failures, or use another prepared headless guest. If a check genuinely requires host interaction (for example, the physical audio output), explain what remains unverified and request permission for that check before touching the desktop.
