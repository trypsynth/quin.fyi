---
layout: default.liquid
title: Software
permalink: /software
description: Free software by Quin Gillespie.
---
# Software

Programs I've made, mostly for my own use. They're all free, and each one links to its source code on GitHub.

## Android

### Appstats

See what each app on your Android phone is built with, such as Flutter, React Native, Jetpack Compose, or Unity, and how sure Appstats is about it. Each app also shows its SDK versions, size, install and update dates, signing certificate, and every permission it asks for, in Android's own words. Appstats is made for TalkBack first.

Android 8.0 or later. Download the APK on your phone and open it to install it. You might need to allow your browser or file manager to install apps first.

<ul data-download-repo="appstats">
<li><a href="https://github.com/trypsynth/appstats/releases/download/v0.1.0/appstats-0.1.0.apk">Appstats for Android (APK)</a></li>
</ul>

[Source code](https://github.com/trypsynth/appstats)

## Command-line tools

These run on Windows, macOS, and Linux. Download the file for your system, rename it to the tool's name (with `.exe` on the end on Windows), and put it in a folder on your PATH. On macOS and Linux, make it executable first with `chmod +x`.

### Codestats

Count the code, comment, and blank lines in a project, by language. Codestats follows `.gitignore` files, skips generated files such as lockfiles, and counts code inside other files by that code's own language, such as scripts in HTML pages or code blocks in Markdown. It can print its report as text, JSON, CSV, TSV, Markdown, or HTML.

The command is `cs`. Run it in a folder to count everything in it, or follow it with the files and folders to count.

<ul data-download-repo="codestats">
<li><a href="https://github.com/trypsynth/codestats/releases/latest/download/cs-x86_64-pc-windows-gnu.exe">Codestats for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/codestats/releases/latest/download/cs-aarch64-pc-windows-gnullvm.exe">Codestats for Windows (ARM64)</a></li>
<li><a href="https://github.com/trypsynth/codestats/releases/latest/download/cs-aarch64-apple-darwin">Codestats for macOS (Apple Silicon)</a></li>
<li><a href="https://github.com/trypsynth/codestats/releases/latest/download/cs-x86_64-apple-darwin">Codestats for macOS (Intel)</a></li>
<li><a href="https://github.com/trypsynth/codestats/releases/latest/download/cs-x86_64-unknown-linux-gnu">Codestats for Linux (x64)</a></li>
<li><a href="https://github.com/trypsynth/codestats/releases/latest/download/cs-aarch64-unknown-linux-gnu">Codestats for Linux (ARM64)</a></li>
<li><a href="https://github.com/trypsynth/codestats/releases/latest/download/cs-x86_64-unknown-linux-musl">Codestats for Linux (x64, static)</a></li>
<li><a href="https://github.com/trypsynth/codestats/releases/latest/download/cs-aarch64-unknown-linux-musl">Codestats for Linux (ARM64, static)</a></li>
</ul>

[Source code](https://github.com/trypsynth/codestats)

### Gitkeep

Keep a local archive of accounts on GitHub, GitLab, Forgejo, and Gitea. Give Gitkeep the users or organizations to keep, and it clones every one of their repositories, then brings them all up to date each time you sync.

Run `gitkeep init` to choose where the archive goes, and `gitkeep login` to add a GitHub access token. Then run `gitkeep add` followed by a user or organization name, and `gitkeep sync` whenever you want to update everything.

<ul data-download-repo="gitkeep">
<li><a href="https://github.com/trypsynth/gitkeep/releases/latest/download/gitkeep-x86_64-pc-windows-gnu.exe">Gitkeep for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/gitkeep/releases/latest/download/gitkeep-aarch64-pc-windows-gnullvm.exe">Gitkeep for Windows (ARM64)</a></li>
<li><a href="https://github.com/trypsynth/gitkeep/releases/latest/download/gitkeep-aarch64-apple-darwin">Gitkeep for macOS (Apple Silicon)</a></li>
<li><a href="https://github.com/trypsynth/gitkeep/releases/latest/download/gitkeep-x86_64-apple-darwin">Gitkeep for macOS (Intel)</a></li>
<li><a href="https://github.com/trypsynth/gitkeep/releases/latest/download/gitkeep-x86_64-unknown-linux-musl">Gitkeep for Linux (x64)</a></li>
<li><a href="https://github.com/trypsynth/gitkeep/releases/latest/download/gitkeep-aarch64-unknown-linux-musl">Gitkeep for Linux (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/gitkeep)

### Podfeed

Get the RSS feed URL of a podcast from its Apple Podcasts link, so you can follow it in any podcast app.

Run `podfeed` followed by one or more Apple Podcasts links, and it prints the feed URL for each one.

<ul data-download-repo="podfeed">
<li><a href="https://github.com/trypsynth/podfeed/releases/latest/download/podfeed-x86_64-windows-gnu.exe">Podfeed for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/podfeed/releases/latest/download/podfeed-aarch64-windows-gnu.exe">Podfeed for Windows (ARM64)</a></li>
<li><a href="https://github.com/trypsynth/podfeed/releases/latest/download/podfeed-aarch64-macos">Podfeed for macOS (Apple Silicon)</a></li>
<li><a href="https://github.com/trypsynth/podfeed/releases/latest/download/podfeed-x86_64-macos">Podfeed for macOS (Intel)</a></li>
<li><a href="https://github.com/trypsynth/podfeed/releases/latest/download/podfeed-x86_64-linux-musl">Podfeed for Linux (x64)</a></li>
<li><a href="https://github.com/trypsynth/podfeed/releases/latest/download/podfeed-aarch64-linux-musl">Podfeed for Linux (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/podfeed)

### Scriptview

Read the source code of compiled AppleScript files (`.scpt`) on Windows, macOS, or Linux, without needing a Mac. Scriptview prints the same thing that Apple's `osadecompile` prints. It also reads run-only scripts, JavaScript for Automation scripts, and classic Mac OS scripts back to 1993.

Run `scriptview` followed by the script's file name. You can also give it a script bundle (`.scptd`) or an applet (`.app`). Scriptview comes in an archive: extract it, and the program inside is already called `scriptview`.

<ul data-download-repo="scriptview">
<li><a href="https://github.com/trypsynth/scriptview/releases/download/v0.4.0/scriptview-v0.4.0-windows-amd64.zip">Scriptview for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/scriptview/releases/download/v0.4.0/scriptview-v0.4.0-windows-arm64.zip">Scriptview for Windows (ARM64)</a></li>
<li><a href="https://github.com/trypsynth/scriptview/releases/download/v0.4.0/scriptview-v0.4.0-darwin-arm64.tar.gz">Scriptview for macOS (Apple Silicon)</a></li>
<li><a href="https://github.com/trypsynth/scriptview/releases/download/v0.4.0/scriptview-v0.4.0-darwin-amd64.tar.gz">Scriptview for macOS (Intel)</a></li>
<li><a href="https://github.com/trypsynth/scriptview/releases/download/v0.4.0/scriptview-v0.4.0-linux-amd64.tar.gz">Scriptview for Linux (x64)</a></li>
<li><a href="https://github.com/trypsynth/scriptview/releases/download/v0.4.0/scriptview-v0.4.0-linux-arm64.tar.gz">Scriptview for Linux (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/scriptview)

### Txt2img

Draw text onto an image from the command line, without AI. You can set the image size and colors, place and align the text, use your own BDF or PCF bitmap font, add a drop shadow, or have the image sized to fit the text.

Run `txt2img` followed by the text in quotes. It saves `image.png` unless you give another name with `-o`, and `txt2img --help` lists every option.

<ul data-download-repo="txt2img">
<li><a href="https://github.com/trypsynth/txt2img/releases/latest/download/txt2img-x86_64-windows-gnu.exe">Txt2img for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/txt2img/releases/latest/download/txt2img-aarch64-windows-gnu.exe">Txt2img for Windows (ARM64)</a></li>
<li><a href="https://github.com/trypsynth/txt2img/releases/latest/download/txt2img-aarch64-macos">Txt2img for macOS (Apple Silicon)</a></li>
<li><a href="https://github.com/trypsynth/txt2img/releases/latest/download/txt2img-x86_64-macos">Txt2img for macOS (Intel)</a></li>
<li><a href="https://github.com/trypsynth/txt2img/releases/latest/download/txt2img-x86_64-linux-musl">Txt2img for Linux (x64)</a></li>
<li><a href="https://github.com/trypsynth/txt2img/releases/latest/download/txt2img-aarch64-linux-musl">Txt2img for Linux (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/txt2img)

## macOS

These run on Apple Silicon and Intel Macs, and work well with VoiceOver.

### EqualPhoto

Give sighted people the same protection from sensitive content that Apple gives blind people. Open, drop, or paste an image, and EqualPhoto puts a black bar over every face, person, animal, barcode, and line of text it finds, then tells you it can't display the image because it may contain sensitive content. There are four sensitivity levels, from Lenient up to Cupertino, which blacks out the whole image. [Why I made it](/posts/equalphoto.html).

macOS 14 or later. Unzip the download and open EqualPhoto.

<ul data-download-repo="equalphoto">
<li><a href="https://github.com/trypsynth/EqualPhoto/releases/latest/download/EqualPhoto.zip">EqualPhoto for macOS</a></li>
</ul>

[Source code](https://github.com/trypsynth/EqualPhoto)

### MacDirStat

See what's taking up space on your Mac, in the spirit of WinDirStat on Windows. Pick a drive, press Go, and MacDirStat shows a tree of everything on it, sorted by size.

macOS 15 or later. Unzip the download and move MacDirStat to your Applications folder. To scan everything, give it Full Disk Access in System Settings, under Privacy & Security. Without it, protected folders show as empty.

<ul data-download-repo="macdirstat">
<li><a href="https://github.com/trypsynth/MacDirStat/releases/latest/download/MacDirStat.zip">MacDirStat for macOS</a></li>
</ul>

[Source code](https://github.com/trypsynth/MacDirStat)

## Hammerspoon spoons

Small add-ons for [Hammerspoon 2](https://www.hammerspoon.org/2/) that put tools for the Mac on global hotkeys. Most of them speak through VoiceOver, or the system voice if VoiceOver isn't running.

To set them up, install Hammerspoon 2 from its [releases page](https://github.com/Hammerspoon/Hammerspoon2/releases/latest), or with Homebrew by running `brew install --cask hammerspoon/tap/hammerspoon2`. Open it and give it Accessibility permission. If you use VoiceOver, also open VoiceOver Utility with VO-F8, go to General, and check "Allow VoiceOver to be controlled with AppleScript." Then add a spoon's line to your `init.js`, reload your configuration, and allow Hammerspoon to control VoiceOver when macOS asks. Each spoon's readme explains how to change its hotkeys.

### App Info

Press Control+Shift+V to hear the frontmost app's name, bundle ID, version, and the path it's running from.

```js
hs.spoons.use("AppInfo", { source: "trypsynth/App-Info", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/App-Info)

### Audioswitch

Switch audio devices from anywhere. Control+Shift+[ and Control+Shift+] cycle through your output devices, and adding Command cycles through your input devices. Control+Shift+M mutes or unmutes your microphone, and Control+Shift+L speaks the current output device and its volume, then lists the others. Add Command to hear about input devices instead.

```js
hs.spoons.use("Audioswitch", { source: "trypsynth/audioswitch", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/audioswitch)

### Basespoon

Encode text as Base64 with Control+Command+B, and decode it with Control+Command+Shift+B.

```js
hs.spoons.use("Basespoon", { source: "trypsynth/Basespoon", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/Basespoon)

### Linguist

Translate text fully offline, with macOS's own on-device translation. Nothing you translate leaves your Mac, and there's no API key to set up. Control+Shift+T translates the last thing VoiceOver said, Control+Shift+Y translates the clipboard, and Control+Option+Shift+T translates the selected text. Control+Shift+D sets the language to translate into, and Control+Option+Shift+D sets the language to translate from.

First download the languages you need in System Settings, under General, Language & Region, and Translation Languages.

```js
hs.spoons.use("Linguist", { source: "trypsynth/linguist", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/linguist)

### MenuExt

Hear your menu bar extras without hunting for them. Option+Shift+1 through 0 speaks the extra in that slot, counted from the left, with its current value where macOS gives one, such as "Battery, 76%."

```js
hs.spoons.use("MenuExt", { source: "trypsynth/menuext", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/menuext)

### Obj Info

Press Control+Shift+F1 to see every accessibility attribute of the focused element, in a text field you can read through.

```js
hs.spoons.use("ObjInfo", { source: "trypsynth/Obj-Info", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/Obj-Info)

### Position Info

Press Control+Shift+P to hear your position in a text field, table, or list. Hammerspoon also needs permission to control System Events for this one.

```js
hs.spoons.use("PositionInfo", { source: "trypsynth/Position-Info", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/Position-Info)

### Recmon

Hear system info by pressing Control+Shift and a number: 1 for CPU load, 2 for RAM and swap, 3 for drive space, 4 for the macOS version, 5 for uptime, 6 for battery (including AirPods and other Bluetooth devices), 7 and 8 for your output and input devices, 9 for the clipboard, and 0 for the five processes using the most CPU.

```js
hs.spoons.use("recmon", { source: "trypsynth/recmon", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/recmon)

### Speechrec

Record everything VoiceOver says. Press Control+Shift+F11 to start, and Control+Shift+F12 to stop and copy it all to the clipboard, one phrase per line.

```js
hs.spoons.use("speechrec", { source: "trypsynth/speechrec", hotkeys: "default" })
```

[Source code](https://github.com/trypsynth/speechrec)

## Windows utilities

### Fastwin

Turn off Windows annoyances from one small menu. Disable telemetry, ads and suggested apps, OneDrive, and Bing results in Start search. Control when Windows Update installs and restarts, and fix File Explorer defaults such as hidden file extensions. Each option says whether it's on or off, and choosing it switches it.

Windows 10 or later. Run the file and accept the administrator prompt. Press a number to open a category, then press an option's number to switch it. Fastwin works well with screen readers.

<ul data-download-repo="fastwin">
<li><a href="https://github.com/trypsynth/fastwin/releases/latest/download/fastwin-x64.exe">Fastwin for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/fastwin/releases/latest/download/fastwin-arm64.exe">Fastwin for Windows (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/fastwin)

### Micstate

Press Control+Alt+Shift+M to hear if your microphone is muted. Micstate uses your screen reader or a speech voice. You can set the audio level used to detect mute in `config.ini`.

Windows 10 or later. Download and run the file. To close Micstate, right-click its tray icon and select Exit.

<ul id="micstate-downloads" data-download-repo="micstate">
<li><a href="https://github.com/trypsynth/micstate/releases/latest/download/micstate-x64.exe">Micstate for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/micstate/releases/latest/download/micstate-arm64.exe">Micstate for Windows (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/micstate)

### Taskmon

A small task manager for Windows. View running programs and system resource use, end processes, and control services.

<ul data-download-repo="taskmon">
<li><a href="https://github.com/trypsynth/taskmon/releases/latest/download/taskmon-setup-x64.exe">Taskmon installer (x64)</a></li>
<li><a href="https://github.com/trypsynth/taskmon/releases/latest/download/taskmon-setup-arm64.exe">Taskmon installer (ARM64)</a></li>
<li><a href="https://github.com/trypsynth/taskmon/releases/latest/download/taskmon-x64.zip">Taskmon portable (x64)</a></li>
<li><a href="https://github.com/trypsynth/taskmon/releases/latest/download/taskmon-arm64.zip">Taskmon portable (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/taskmon)

### TDSR Server

Hear [tdsr](https://github.com/tspivey/tdsr), the console screen reader for macOS and Linux, through your Windows screen reader. Run tdsr on another computer, such as a Linux server you connect to over SSH, and TDSR Server speaks it through NVDA, JAWS, or another screen reader, or a Windows voice if no screen reader is running.

Run the file on your Windows PC. It listens on port 64111, or on a port you give it on the command line. Then point tdsr at it, as the [readme](https://github.com/trypsynth/tdsr-server#usage) explains. To close TDSR Server, right-click its tray icon and select Quit.

<ul data-download-repo="tdsr-server">
<li><a href="https://github.com/trypsynth/tdsr-server/releases/latest/download/tdsr-server-x64.exe">TDSR Server for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/tdsr-server/releases/latest/download/tdsr-server-arm64.exe">TDSR Server for Windows (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/tdsr-server)

### Uphide

Hide a Windows update that causes problems, such as a driver update. You can also restore hidden updates so Windows offers them again.

Run the file, accept the administrator prompt, and choose which updates to hide or restore.

<ul data-download-repo="uphide">
<li><a href="https://github.com/trypsynth/uphide/releases/latest/download/uphide-x64.exe">Uphide for Windows (x64)</a></li>
<li><a href="https://github.com/trypsynth/uphide/releases/latest/download/uphide-arm64.exe">Uphide for Windows (ARM64)</a></li>
</ul>

[Source code](https://github.com/trypsynth/uphide)

<script src="/js/downloads.js" defer></script>
