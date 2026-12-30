<div align="center">

# Merp

**An AI assistant for Windows that you can type or talk to, and that does the work on your PC for you.**

### [⬇ Download Merp 2.0.1](https://github.com/abdullahhiba/Merp/releases/latest/download/Merp.2.0.1.zip)

Free · Windows 10 and 11 (64-bit) · about 139 MB · 25 languages · [GPL v3](LICENSE)

[Installation](#installation) · [Features](#features) · [Privacy](#privacy) · [Troubleshooting](#troubleshooting)

</div>

---

## Overview

Merp opens apps and games, finds files, writes documents, sends messages, sets reminders and answers questions. Type in the chat, or say **"Hey Merp"** from anywhere. It uses Google Gemini with your own free key, so there is no account to create and nothing to pay. If you have a Claude or Groq key, you can add it too.

## Installation

1. **Download** [Merp 2.0.1](https://github.com/abdullahhiba/Merp/releases/latest/download/Merp.2.0.1.zip).
2. **Extract it:** right-click the downloaded file, choose **Extract All**, then **Extract**.
3. **Install it:** open **Merp 2.0.1** in the new folder and follow the steps.
4. **Add your free key:** click **Get a free key** in Merp, create a key on Google's page, paste it into Merp and click **Save key**.

> [!NOTE]
> Windows may show a blue "Windows protected your PC" message, because Merp isn't signed by a known company. If you downloaded Merp from this page, click **More info**, then **Run anyway**.

**Hearing and voice** are separate files, so the installer stays small. Merp downloads them once, when you first turn on Merp Voice or record a voice message (about 510 MB, or 260 MB for Arabic).

### Requirements

| | |
|---|---|
| **System** | Windows 10 or 11, 64-bit |
| **Free space** | About 1 GB, plus 1.2 GB while the hearing and voice files are being added |
| **Internet** | Needed for answers |
| **Microphone** | Only for talking to Merp |

## Features

- **Voice control.** Say "Hey Merp", or choose your own wake word. Merp answers out loud, and you can talk over it to interrupt.
- **Controls your PC.** It opens apps, games and files, arranges windows, takes screenshots, changes Windows settings, and uses the mouse and keyboard when it has to.
- **Finishes bigger tasks.** It makes a plan, works through it and checks the result. It can make Word, Excel and PDF files, or talk with a friend on Discord and wait for the replies.
- **Understands your files.** Paste or drop in up to 10 pictures, videos or other files, 100 MB each.
- **Changes itself when you ask.** "Change my theme to the green one", "turn on emojis", "what are your settings?"
- **Writes programs.** Merp codes in any language, builds a whole app from nothing, tests it and fixes its mistakes.
- **Bolt.** A little robot that lives on your taskbar, with moods, feelings and a friendship that grows. Dress it up with 24 hats, 22 tops, 16 bottoms, shoes, 18 auras and 19 trails, save your looks in its closet, and share them with friends.
- **Gaming mode.** Your games in one place, live meters, and one button that silences notifications, closes background programs and gives your game more power. It can also turn on by itself when you start a game.
- **Game overlay.** FPS, ping and more on top of your game. You choose its size, its place and what it shows. It works in windowed and borderless games.
- **Tidies messy folders.** Say "tidy up my downloads folder" and every kind of file gets its own folder. Undo puts everything back.
- **Searches websites.** Merp opens the site and types into its search bar for you.
- **PC health and screen time.** A health score, clean-up tools, a daily limit, and a look at the apps you use.
- **Yours to style.** 26 themes, fonts, sizes, corners and glow, a menu you can resize or close, and 25 languages.

## Good to know

- Merp controls your PC and can make mistakes. Check anything important yourself.
- Messages Merp sends in your apps really go to that person, so say clearly who they're for.
- Deleted files go to the Recycle Bin. "Delete it completely" asks first and can't be undone.
- Closing the window keeps Merp running. To quit, right-click its icon near the clock.
- Merp's file scan doesn't replace your antivirus.

## Updating

Open the **Version** tab and click **Check for updates**. You can also install the new version over the old one. Your chats, settings and key stay.

## Privacy

Merp has no account and no server of its own.

**What goes to Google Gemini**

- What you ask, and what Merp needs to answer it: its memory about you, Merp's own settings, the names and places of your apps, the names of people you chat with, and any files, web pages, copied text or screen pictures it looks at.
- The titles of your open windows, your games and app use, and the names and places of your files. You can turn this off in **Settings > Privacy**.
- Files you attach. Videos and big files are uploaded first, and Google deletes them after about two days.
- Your friend's messages while Merp talks with them for you, and pictures of a game while Merp plays it.
- With **Bot interaction** on, the name of the app you're using, and sometimes a picture of its window.
- Your voice, if **Better hearing** is on or you use a language other than English. Otherwise your speech is turned into text on your PC.

**Only if you add their keys**

- **Claude (Anthropic):** gets what would go to Gemini to answer you. Gemini still helps when Claude can't answer. Anthropic charges for its key.
- **Groq:** gets your voice, to turn it into text.

**Other services**

- GitHub: to look for a new version when Merp opens, and to download the hearing and voice files.
- Roblox: the game's name, when you ask Merp to join one.
- Cloudflare and OVH for speed tests, and open.er-api.com for exchange rates. None of them get your messages.

**What stays on your PC:** your keys (encrypted), settings, memory, chats, screen time, and Bolt's closet and friendship are saved in `%LOCALAPPDATA%\Merp`.

## Troubleshooting

| Problem | What to do |
|---|---|
| The download is tiny or won't open | Use the download link on this page, not the green **Code** button |
| Merp asks you to wait | Google's free plan has a limit. Wait a little and try again |
| "Hey Merp" does nothing | Check that **Merp Voice** is on, the hearing files have finished downloading, and the right microphone is chosen in Settings |
| The hearing and voice download stopped | Click **Try again** in **Settings > Voice**. It goes on where it stopped |

## Uninstalling

Open **Windows Settings > Apps > Installed apps**, find Merp and uninstall it. Your chats and settings stay in `%LOCALAPPDATA%\Merp`. Delete that folder too if you want everything gone.

## License

Merp is free software under the [GNU General Public License, version 3](LICENSE), with no warranty. Its source code is installed with it, in the `source` folder.

Merp isn't made by or connected to Google, Discord or Roblox.
