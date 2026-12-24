<div align="center">

<img src="images/hero.webp" width="100%" alt="NotchTray: a shelf opens from the MacBook notch, holding two screenshots, a PDF and two notes. Your notch, now a shelf.">

<h1>NotchTray</h1>

A macOS app that turns the MacBook notch into a drop shelf.<br>
Collect screenshots, files and notes while you work, then paste them into Claude, ChatGPT or Cursor in order.

[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-2b2622?logo=apple&logoColor=white)](#install)
[![Apple silicon and Intel](https://img.shields.io/badge/Apple%20silicon%20%7C%20Intel-universal-2b2622)](#install)
[![Free](https://img.shields.io/badge/price-free-5883eb)](#install)

**[Download free](https://github.com/NorthEX3/NotchExtension-releases/releases?q=reseller&expanded=true)** · **[Support on Gumroad](https://zhanghengyi.gumroad.com/l/notchtray)** · **English** · **[简体中文](README.zh-CN.md)**

</div>

## Why

Asking an AI agent to fix two things on a page usually means a lot of window switching.

| Before | With NotchTray |
|---|---|
| 1. Take a screenshot<br>2. Switch to the agent, paste, explain<br>3. Switch back, take another screenshot<br>4. Switch to the agent, paste, explain | 1. Take a screenshot <kbd>⌃⌥S</kbd>, write a note <kbd>⌃⌥N</kbd><br>2. Take another <kbd>⌃⌥S</kbd>, write a note <kbd>⌃⌥N</kbd><br>3. Switch to the agent once<br>4. Paste everything in order <kbd>⌃⌥P</kbd> |

## Features

### A shelf in the notch

<p><img src="images/shelf.gif" width="900" alt="Moving the pointer to the notch opens the shelf, which holds screenshots, a PDF and two notes, then closes again."></p>

- **Drop anything in.** Drag files, images or text onto the notch, take a screenshot, or add the clipboard.
- **Write notes without leaving the page.** Every item keeps its number, so instructions stay next to the right screenshot.
- **Take it all out at once.** Paste everything in order, drag the whole batch into another app, or copy it as text and file paths for terminal agents like Claude Code.
- **It stays put.** Pin the shelf open if you like. Its contents survive a restart.

### Clipboard history

<p><img src="images/clipboard.gif" width="900" alt="The clipboard history list. Clicking a row copies it again and shows a check mark."></p>

- The last 20 things you copied: text, images and files.
- Click a row to copy it again, drag it out, or swipe right to delete it or add it to the shelf.
- Skips anything a password manager marks as concealed.

### Now Playing and lyrics

<p><img src="images/now-playing.gif" width="900" alt="The collapsed notch shows album art, a waveform and the new track title when the song changes."></p>

<p><img src="images/player.webp" width="900" alt="The expanded player with album art, a progress bar and playback controls."></p>

- Album art and a waveform sit on either side of the notch while Spotify or Apple Music is playing.
- Open the shelf for a full player: scrub, skip, play and pause.
- In full screen, synced lyrics appear on both sides of the notch, with the current line highlighted.

### And also

- **Focus status:** the notch briefly expands when a Focus mode turns on or off.
- **No notch needed:** on other Macs and external displays, NotchTray lives in a slim line at the top of the screen.
- **Three languages:** English, 日本語 and 简体中文. (The recordings above use the Chinese interface.)

## Shortcuts

| Shortcut | Action |
|---|---|
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>Space</kbd> | Open or close the shelf |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>S</kbd> | Take a screenshot |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>N</kbd> | Write a note |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>V</kbd> | Add the clipboard |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>P</kbd> | Paste all into the front app |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>C</kbd> | Copy all as text and file paths |

## Install

Requires macOS 14 or later. Runs on Apple silicon and Intel Macs.

1. Open the [free downloads](https://github.com/NorthEX3/NotchExtension-releases/releases?q=reseller&expanded=true) and get the `.dmg` from the release at the top. Free builds have `reseller` in the title: every feature, no license key, automatic updates.
2. Drag NotchTray into your Applications folder and open it.
3. If macOS says it can't verify the developer, go to **System Settings › Privacy & Security** and click **Open Anyway**. You only need to do this once.

If NotchTray earns a place in your workflow, you can pay for it on [Gumroad](https://zhanghengyi.gumroad.com/l/notchtray). It is the same app, activated with a license key. Releases without `reseller` in the title are that version.

## Permissions

| Permission | What it is for |
|---|---|
| Screen Recording | Taking screenshots |
| Accessibility (optional) | Pasting items one by one. Without it, Paste All copies everything and you press <kbd>⌘V</kbd> yourself. Called "Device Control and Data Access" in macOS 27 |
| Automation (optional) | Album art and playback controls for Spotify and Apple Music |

## Privacy

Your shelf and clipboard history stay on your Mac, in `~/Library/Application Support/NotchExtension/`. There is no account and no cloud sync. NotchTray goes online only for:

- **Lyrics:** when full-screen lyrics are needed, the track title, artist, album and duration go to [LRCLIB](https://lrclib.net). If nothing is found, the title and artist go to Apple's iTunes Search. You can turn lyrics off in the menu bar.
- **Spotify album art:** downloaded from the link Spotify provides.
- **Updates:** a check at launch and once a day.
- **License key:** the Gumroad version verifies its key with Gumroad.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/NorthEX3/NotchExtension-releases/issues). This repository hosts the downloads and update feed; the source code is not published.

## Acknowledgements

- [capcap](https://github.com/realskyrin/capcap) (MIT): notch panel positioning
- [top-notch](https://github.com/techuila/top-notch) (MIT): player controls, waveform, proximity detection and animation parameters
- [Sparkle](https://github.com/sparkle-project/Sparkle): automatic updates
- [LRCLIB](https://lrclib.net): synced lyrics
- The interface is inspired by Smartisan OS. NotchTray is not affiliated with Smartisan.
