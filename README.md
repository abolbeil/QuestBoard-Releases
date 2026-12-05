# QuestBoard

**A live keyboard, mouse and shortcut overlay for Windows.** It's built for tutorials, screen recordings, live demos and streaming.

Made by **eng. Bilal Safsouf**.

## ⬇️ Download

Get the latest version from the **[Releases page](https://github.com/abolbeil/QuestBoard-Releases/releases/latest)**.

| File | Choose this if… |
| --- | --- |
| `QuestBoardSetup-x.y.z.exe` | You want a normal install, with a Start menu entry and an uninstaller. |
| `QuestBoard-x.y.z.exe` | You want the portable version: no install, runs from any folder or USB stick. |

Both are the same fully self-contained app. You don't need to install .NET, and you don't need admin rights.

**Requires:** Windows 10 or 11 (64-bit)

> **Windows SmartScreen warning?** The app isn't code-signed yet, so Windows may show "Windows protected your PC" the first time you run it. Click **More info → Run anyway**.

## Features

- **On-screen keyboard**, with an optional numpad, that lights up as you type
- **Mouse widget** that shows clicks and scrolling
- **Current-shortcut banner** that displays the key combination you just pressed
- **Shortcut history** listing recent combinations
- **Dark or light glass** theme with adjustable opacity
- **Dock** on the left, right, top or bottom of the screen
- **Always on top**, with a **click-through mode** so it never blocks your work
- Optional **launch at Windows startup**
- System tray icon

### Hotkeys

| Key | Action |
| --- | --- |
| `F12` | Toggle click-through / edit mode |
| `F9`  | Toggle the diagnostics panel |

## Privacy

- QuestBoard has **no network code**, so nothing is ever sent anywhere.
- Keys are shown on screen and **never recorded**.
- The only files it writes are in `%AppData%\QuestBoard\`:
  - `settings.json`: your display preferences
  - `crash.log`: plain error text, written only if something goes wrong

## Uninstalling

- **Installer version:** use **Settings → Apps → QuestBoard → Uninstall**.
- **Portable version:** delete the exe. If you turned on **Launch at Windows startup**, turn it off in QuestBoard's settings first.

To remove your saved settings too, delete `%AppData%\QuestBoard\`.

## Bugs and feedback

Open an [issue](https://github.com/abolbeil/QuestBoard-Releases/issues) or email **k1k@outlook.com**.
