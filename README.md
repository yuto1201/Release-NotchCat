<div align="center">

<img src="icon.png" alt="NotchCat, the black cat" width="128" height="128">

# NotchCat

**Your AI agents, at the top of your screen.**<br>
Every Claude Code, Codex, Cursor, Grok and Gemini session you run, in one small
island: what each one is doing, your usage limits, and approvals with one click.

[Website](https://yutodev.com/apps/notch-cat/) · [Download for macOS](https://github.com/yuto1201/Release-NotchCat/releases/latest)

</div>

> [!NOTE]
> NotchCat is in public beta (0.9). This repository holds its releases only;
> the source code is not published.

## Download

| | |
|---|---|
| **macOS** | [`NotchCat-macOS-<version>-universal.dmg`](https://github.com/yuto1201/Release-NotchCat/releases/latest): macOS 12 or later, Apple silicon and Intel. Signed with a Developer ID and notarized by Apple. |
| **Windows** | Coming soon. |

1. Download the DMG from the [latest release](https://github.com/yuto1201/Release-NotchCat/releases/latest).
   `SHA256SUMS.txt` beside it lets you check the file:
   `shasum -a 256 NotchCat-macOS-*.dmg`.
2. Open it and drag **NotchCat** onto **Applications**.
3. Open NotchCat from Applications. It lives at the top of the screen and in
   the menu bar, never in the Dock.
4. In its settings, **Agents** connects Claude Code, Codex, Cursor, Grok and
   Gemini. Nothing on your computer is changed until you have seen the change
   and said yes.

NotchCat checks for a newer version only if you switch that on.

## What it does

- **Every session at a glance**: waiting for you, errors, at work, done; the
  project, the last message, subagents and background tasks.
- **Approve from the island**: permission requests and questions from Claude
  Code and Codex are answered there, with a real diff for edits. Nothing is
  approved without your click.
- **Usage limits**: a ring round each AI's logo shows what is left of its
  limits, with a one-line notice when one is near or reached.
- **Around a MacBook's notch**: nothing is drawn where the camera is.
- **Stays out of the way**: hides in full-screen apps, folds on its own, uses
  almost no CPU while hidden.

## Privacy

No account, no telemetry, no analytics. Your sessions reach NotchCat on your
own computer only, and are kept in memory. NotchCat goes online only for what
you switch on yourself: the update check, and reading the usage limits of
Claude, Codex or Cursor with their own sign-ins.

## Licence

NotchCat is free to use; it is not open source. See [LICENSE](LICENSE). It is
based on Nook and Coucou, whose code it keeps stays under the MIT licence; their
notices and those of the other projects it uses are in [NOTICE](NOTICE).

Claude, Claude Code and the Claude logo are trademarks of Anthropic, PBC; Codex
and the OpenAI logo, of OpenAI; Cursor and its logo, of Anysphere, Inc.; Grok
and its logo, of SpaceXSI; Gemini, Antigravity and the Antigravity logo, of
Google LLC. NotchCat uses them only to show which tool a session belongs to. It
is an independent app, not affiliated with, endorsed or sponsored by any of
these companies.
