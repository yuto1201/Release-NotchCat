<div align="center">

<img src="icon.png" alt="NotchCat, the black cat" width="128" height="128">

# NotchCat

**Your AI agents, at the top of your screen.**<br>
Every Claude Code, Codex, Gemini, Grok Build (formerly Cursor) and Grok session
you run, in one small island: what each one is doing, your usage limits, and approvals with one click.

[Website](https://yutodev.com/apps/notch-cat/) · [Download for macOS and Windows](https://github.com/yuto1201/Release-NotchCat/releases/latest)

</div>

> [!NOTE]
> NotchCat is in public beta (0.11). This repository holds its releases only;
> the source code is not published.

## Download

| | |
|---|---|
| **macOS** | [`NotchCat-macOS-<version>-universal.dmg`](https://github.com/yuto1201/Release-NotchCat/releases/latest): macOS 12 or later, Apple silicon and Intel. Signed with a Developer ID and notarized by Apple. |
| **Windows** | [`NotchCat-Windows-<version>-setup.exe`](https://github.com/yuto1201/Release-NotchCat/releases/latest): 64-bit Windows 10 and 11. Installs for your user, with no admin rights. Not code-signed yet. |

`SHA256SUMS.txt` beside them lets you check the file:
`shasum -a 256 NotchCat-macOS-*.dmg` on a Mac,
`Get-FileHash .\NotchCat-Windows-*-setup.exe` on Windows.

**On a Mac:** open the DMG, drag **NotchCat** onto **Applications**, and open
it from there. It lives at the top of the screen and in the menu bar, never in
the Dock.

**On Windows:** run the installer. SmartScreen may say "Windows protected your
PC" because the installer is not code-signed yet: choose **More info**, then
**Run anyway**.

Then, in NotchCat's settings, **Agents** connects Claude Code, Codex, Gemini,
Grok Build (formerly Cursor) and Grok. Each tool's switch saves a dated backup of that tool's hook
file and adds NotchCat's entries to it; turning it off takes them out again.

NotchCat checks for a newer version once a day; Settings → About turns that off.

## What it does

- **Every session at a glance**: waiting for you, errors, at work, done; the
  project, the last message, subagents and background tasks.
- **Approve from the island**: permission requests and questions from Claude
  Code and Codex are answered there, with a real diff for edits. Nothing is
  approved without your click.
- **Usage limits**: a ring round each AI's logo shows what is left of its
  limits, with a one-line notice when one is near or reached.
- **The AI CLIs kept up to date**: once a day NotchCat runs each connected
  CLI's own update command, and tells you when a version changes.
- **How your Mac is doing**: on macOS, a click on the cat in the menu bar shows
  the disk, the memory, the CPU, the network and the external drives.
- **Around a MacBook's notch**: nothing is drawn where the camera is.
- **Stays out of the way**: hides in full-screen apps, folds on its own, uses
  almost no CPU while hidden.

## Privacy

No account, no telemetry, no analytics. Your sessions reach NotchCat on your
own computer only, and are kept in memory. NotchCat goes online only for the
update check, the usage limits of each connected tool (Claude's, Codex's and
Grok Build's with their own sign-ins; Grok's and Gemini's through their own
programs) and the connected AI CLIs' own updates. Each is on by default and
has a switch to turn it off.

## Licence

NotchCat is free to use; it is not open source. See [LICENSE](LICENSE). It is
based on Nook and Coucou, whose code it keeps stays under the MIT licence; their
notices and those of the other projects it uses are in [NOTICE](NOTICE).

Claude, Claude Code and the Claude logo are trademarks of Anthropic, PBC; Codex
and the OpenAI logo, of OpenAI; Cursor and its logo, of Anysphere, Inc.; Grok,
Grok Build and the Grok logo, of SpaceXSI; Gemini, Antigravity and the Antigravity logo, of
Google LLC. NotchCat uses them only to show which tool a session belongs to. It
is an independent app, not affiliated with, endorsed or sponsored by any of
these companies.
