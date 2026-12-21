<div align="center">

<img src="icon.png" width="104" alt="NotchCat's icon, a black cat">

# NotchCat

**Every AI agent in plain sight.**

See what Claude Code, Codex, Gemini and Grok Build are doing while you get on with something else.<br>
When Claude Code or Codex needs your permission, answer right there.<br>
Free, for Mac and Windows.

<a href="https://github.com/yuto1201/Release-NotchCat/releases/latest/download/NotchCat-macOS-universal.dmg"><kbd>&nbsp;&nbsp;<br>&nbsp;&nbsp;<b>Download for Mac</b>&nbsp;&nbsp;<br>&nbsp;&nbsp;</kbd></a>
&nbsp;
<a href="https://github.com/yuto1201/Release-NotchCat/releases/latest/download/NotchCat-Windows-setup.exe"><kbd>&nbsp;&nbsp;<br>&nbsp;&nbsp;<b>Download for Windows</b>&nbsp;&nbsp;<br>&nbsp;&nbsp;</kbd></a>

[Website](https://notchcat.yutodev.com/en/) · [What's new](https://notchcat.yutodev.com/en/changelog/) · [日本語](README.ja.md)

<img src="docs/media/demo-en.gif" alt="Someone is writing a to-do list. NotchCat opens because Claude Code wants to run a build. They click Allow, go back to the list, and NotchCat says when the work is finished.">

<sub>Recorded from the app's own demo. The sessions are made up, and the terminal and the notes are drawn for the picture.</sub>

</div>

## What it does

### See every session at once

<img src="docs/media/sessions-en.webp" alt="NotchCat open on three sessions: Claude Code needs permission, Codex is working, Grok Build has finished.">

Sessions waiting for you come first, then errors, then the ones at work, then the finished ones. Click ↗ on a session to go back to the app it runs in.

### Answer without switching windows

<img src="docs/media/approval-en.webp" alt="Claude Code asks to edit a file. NotchCat shows the lines to be removed and added, with Deny and Allow.">

When Claude Code or Codex needs a decision, NotchCat opens by itself and shows the command or the exact changes. Nothing is allowed until you click. A request too long to show in full goes back to the tool's own window.

### Know how much you have left

<img src="docs/media/limits-en.webp" alt="Claude Code's usage limits: 82% of the 5-hour limit and 91% of the 7-day limit are left, with the time until each resets.">

The ring around each tool's logo is what remains of its usage limit. Point at it for the numbers and the reset time. For Claude Code, Codex and Grok Build, you also get a short notice when a limit is close.

### And also

- **A face for each session.** Its little companion thinks while the session works, and looks at you while it waits.
- **AI tools kept up to date.** Once a day, NotchCat runs the update command of each AI CLI you have connected.
- **How your Mac is doing.** Click the cat in the menu bar for the disk, memory, CPU, network and external drives. This one is for macOS only.
- **Out of your way.** NotchCat folds up on its own, and uses almost no CPU while hidden. On Windows, it hides while a full-screen app is in front.

## Install

### Mac

macOS 12 or later, Apple silicon or Intel.

1. Download [NotchCat for Mac](https://github.com/yuto1201/Release-NotchCat/releases/latest/download/NotchCat-macOS-universal.dmg), open it, and drag **NotchCat** onto **Applications**.
2. Open NotchCat from Applications. You will find it along the top edge of the screen and in the menu bar, not in the Dock.
3. In NotchCat's settings, open **Agents** and turn on the tools you use.

It is signed with a Developer ID and notarized by Apple.

### Windows

64-bit Windows 10 or 11.

1. Download [NotchCat for Windows](https://github.com/yuto1201/Release-NotchCat/releases/latest/download/NotchCat-Windows-setup.exe) and run it. It needs no admin rights.
2. If you see "Windows protected your PC", choose **More info**, then **Run anyway**. Windows says this because the installer is not code-signed yet.
3. In NotchCat's settings, open **Agents** and turn on the tools you use.

<details>
<summary>What turning on a tool changes, and how to check your download</summary>

<br>

Turning on a tool saves a dated backup of its hook file, then adds NotchCat's entries to it. Turning it off takes them out again.

To check a download, compare its SHA-256 with the one in [`SHA256SUMS.txt`](https://github.com/yuto1201/Release-NotchCat/releases/latest/download/SHA256SUMS.txt).

```sh
# Mac
shasum -a 256 NotchCat-macOS-universal.dmg
```

```powershell
# Windows
Get-FileHash .\NotchCat-Windows-setup.exe
```

</details>

## Supported tools

| Tool | Mac | Windows | Answer |
|---|:---:|:---:|:---:|
| Claude Code | ✓ | ✓ | ✓ |
| Codex | ✓ | ✓ | ✓ |
| Grok Build (formerly Cursor) | ✓ | ✓ | – |
| Gemini (Antigravity) | ✓ | Not yet | – |

NotchCat shows the sessions of all four. Grok Build and Gemini ask for permission in their own windows, so you answer them there.

## Privacy

No account and no telemetry. Your sessions reach NotchCat on your own computer only, and are kept in memory.

NotchCat goes online for three things: to check for a new version, to read the usage limits of the tools you connect, and to update their CLIs. Each is on at first and has a switch in Settings. The [privacy policy](https://notchcat.yutodev.com/en/privacy/) has the details.

## Feedback

Found a bug, or missing something? Tell us on the [feedback page](https://notchcat.yutodev.com/en/feedback/).

## Credits

NotchCat is based on [Nook](https://github.com/zubairbinshaukat/nook) by Zubair Bin Shaukat, which is a fork of [Coucou](https://github.com/Louis-CFM/coucou) by Louis Raillé, and on [Edurique's Windows work](https://github.com/Edurique/coucou_edu_windows_implementation). Thank you. The code NotchCat keeps from them stays under the MIT licence. Their notices, and those of the other projects NotchCat uses, are in [NOTICE](NOTICE). NotchCat is not affiliated with or endorsed by their authors.

## Licence

NotchCat is free to use, for personal or commercial work. It is not open source: this repository holds its releases only, and the source code is not published. See [LICENSE](LICENSE).

<sub>Claude, Claude Code and the Claude logo are trademarks of Anthropic, PBC; Codex and the OpenAI logo, of OpenAI; Cursor and its logo, of Anysphere, Inc.; Grok, Grok Build and the Grok logo, of SpaceXSI; Gemini, Antigravity and the Antigravity logo, of Google LLC. NotchCat uses them only to show which tool a session belongs to. It is an independent app, not affiliated with, endorsed or sponsored by any of these companies.</sub>
