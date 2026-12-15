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

{% include "downloads.liquid" app: "appstats" %}

## Command-line tools

These run on Windows, macOS, and Linux. Download the file for your system, rename it to the tool's name (with `.exe` on the end on Windows), and put it in a folder on your PATH. On macOS and Linux, make it executable first with `chmod +x`.

### Codestats

Count the code, comment, and blank lines in a project, by language. Codestats follows `.gitignore` files, skips generated files such as lockfiles, and counts code inside other files by that code's own language, such as scripts in HTML pages or code blocks in Markdown. It can print its report as text, JSON, CSV, TSV, Markdown, or HTML.

The command is `cs`. Run it in a folder to count everything in it, or follow it with the files and folders to count.

{% include "downloads.liquid" app: "codestats" %}

### Gitkeep

Keep a local archive of accounts on GitHub, GitLab, Forgejo, and Gitea. Give Gitkeep the users or organizations to keep, and it clones every one of their repositories, then brings them all up to date each time you sync.

Run `gitkeep init` to choose where the archive goes, and `gitkeep login` to add a GitHub access token. Then run `gitkeep add` followed by a user or organization name, and `gitkeep sync` whenever you want to update everything.

{% include "downloads.liquid" app: "gitkeep" %}

### Podfeed

Get the RSS feed URL of a podcast from its Apple Podcasts link, so you can follow it in any podcast app.

Run `podfeed` followed by one or more Apple Podcasts links, and it prints the feed URL for each one.

{% include "downloads.liquid" app: "podfeed" %}

### Scriptview

Read the source code of compiled AppleScript files (`.scpt`) on Windows, macOS, or Linux, without needing a Mac. Scriptview prints the same thing that Apple's `osadecompile` prints. It also reads run-only scripts, JavaScript for Automation scripts, and classic Mac OS scripts back to 1993.

Run `scriptview` followed by the script's file name. You can also give it a script bundle (`.scptd`) or an applet (`.app`). Scriptview comes in an archive: extract it, and the program inside is already called `scriptview`.

{% include "downloads.liquid" app: "scriptview" %}

### Txt2img

Draw text onto an image from the command line, without AI. You can set the image size and colors, place and align the text, use your own BDF or PCF bitmap font, add a drop shadow, or have the image sized to fit the text.

Run `txt2img` followed by the text in quotes. It saves `image.png` unless you give another name with `-o`, and `txt2img --help` lists every option.

{% include "downloads.liquid" app: "txt2img" %}

## macOS

These run on Apple Silicon and Intel Macs, and work well with VoiceOver.

### EqualPhoto

Give sighted people the same protection from sensitive content that Apple gives blind people. Open, drop, or paste an image, and EqualPhoto puts a black bar over every face, person, animal, barcode, and line of text it finds, then tells you it can't display the image because it may contain sensitive content. There are four sensitivity levels, from Lenient up to Cupertino, which blacks out the whole image. [Why I made it](/posts/equalphoto.html).

macOS 14 or later. Unzip the download and open EqualPhoto.

{% include "downloads.liquid" app: "equalphoto" %}

### MacDirStat

See what's taking up space on your Mac, in the spirit of WinDirStat on Windows. Pick a drive, press Go, and MacDirStat shows a tree of everything on it, sorted by size.

macOS 15 or later. Unzip the download and move MacDirStat to your Applications folder. To scan everything, give it Full Disk Access in System Settings, under Privacy & Security. Without it, protected folders show as empty.

{% include "downloads.liquid" app: "macdirstat" %}

## Hammerspoon spoons

Small add-ons for [Hammerspoon 2](https://www.hammerspoon.org/2/) that put tools for the Mac on global hotkeys. Most of them speak through VoiceOver, or the system voice if VoiceOver isn't running.

To set them up, install Hammerspoon 2 from its [releases page](https://github.com/Hammerspoon/Hammerspoon2/releases/latest), or with Homebrew by running `brew install --cask hammerspoon/tap/hammerspoon2`. Open it and give it Accessibility permission. If you use VoiceOver, also open VoiceOver Utility with VO-F8, go to General, and check "Allow VoiceOver to be controlled with AppleScript." Then add a spoon's line to your `init.js`, reload your configuration, and allow Hammerspoon to control VoiceOver when macOS asks. Each spoon's readme explains how to change its hotkeys.

### App Info

Press Control+Shift+V to hear the frontmost app's name, bundle ID, version, and the path it's running from.

{% include "spoon.liquid" name: "AppInfo", repo: "App-Info" %}

### Audioswitch

Switch audio devices from anywhere. Control+Shift+[ and Control+Shift+] cycle through your output devices, and adding Command cycles through your input devices. Control+Shift+M mutes or unmutes your microphone, and Control+Shift+L speaks the current output device and its volume, then lists the others. Add Command to hear about input devices instead.

{% include "spoon.liquid" name: "Audioswitch", repo: "audioswitch" %}

### Basespoon

Encode text as Base64 with Control+Command+B, and decode it with Control+Command+Shift+B.

{% include "spoon.liquid" name: "Basespoon", repo: "Basespoon" %}

### Linguist

Translate text fully offline, with macOS's own on-device translation. Nothing you translate leaves your Mac, and there's no API key to set up. Control+Shift+T translates the last thing VoiceOver said, Control+Shift+Y translates the clipboard, and Control+Option+Shift+T translates the selected text. Control+Shift+D sets the language to translate into, and Control+Option+Shift+D sets the language to translate from.

First download the languages you need in System Settings, under General, Language & Region, and Translation Languages.

{% include "spoon.liquid" name: "Linguist", repo: "linguist" %}

### MenuExt

Hear your menu bar extras without hunting for them. Option+Shift+1 through 0 speaks the extra in that slot, counted from the left, with its current value where macOS gives one, such as "Battery, 76%."

{% include "spoon.liquid" name: "MenuExt", repo: "menuext" %}

### Obj Info

Press Control+Shift+F1 to see every accessibility attribute of the focused element, in a text field you can read through.

{% include "spoon.liquid" name: "ObjInfo", repo: "Obj-Info" %}

### Position Info

Press Control+Shift+P to hear your position in a text field, table, or list. Hammerspoon also needs permission to control System Events for this one.

{% include "spoon.liquid" name: "PositionInfo", repo: "Position-Info" %}

### Recmon

Hear system info by pressing Control+Shift and a number: 1 for CPU load, 2 for RAM and swap, 3 for drive space, 4 for the macOS version, 5 for uptime, 6 for battery (including AirPods and other Bluetooth devices), 7 and 8 for your output and input devices, 9 for the clipboard, and 0 for the five processes using the most CPU.

{% include "spoon.liquid" name: "recmon", repo: "recmon" %}

### Speechrec

Record everything VoiceOver says. Press Control+Shift+F11 to start, and Control+Shift+F12 to stop and copy it all to the clipboard, one phrase per line.

{% include "spoon.liquid" name: "speechrec", repo: "speechrec" %}

## Windows utilities

### Fastwin

Turn off Windows annoyances from one small menu. Disable telemetry, ads and suggested apps, OneDrive, and Bing results in Start search. Control when Windows Update installs and restarts, and fix File Explorer defaults such as hidden file extensions. Each option says whether it's on or off, and choosing it switches it.

Windows 10 or later. Run the file and accept the administrator prompt. Press a number to open a category, then press an option's number to switch it. Fastwin works well with screen readers.

{% include "downloads.liquid" app: "fastwin" %}

### Micstate

Press Control+Alt+Shift+M to hear if your microphone is muted. Micstate uses your screen reader or a speech voice. You can set the audio level used to detect mute in `config.ini`.

Windows 10 or later. Download and run the file. To close Micstate, right-click its tray icon and select Exit.

{% include "downloads.liquid" app: "micstate" %}

### Taskmon

A small task manager for Windows. View running programs and system resource use, end processes, and control services.

{% include "downloads.liquid" app: "taskmon" %}

### TDSR Server

Hear [tdsr](https://github.com/tspivey/tdsr), the console screen reader for macOS and Linux, through your Windows screen reader. Run tdsr on another computer, such as a Linux server you connect to over SSH, and TDSR Server speaks it through NVDA, JAWS, or another screen reader, or a Windows voice if no screen reader is running.

Run the file on your Windows PC. It listens on port 64111, or on a port you give it on the command line. Then point tdsr at it, as the [readme](https://github.com/trypsynth/tdsr-server#usage) explains. To close TDSR Server, right-click its tray icon and select Quit.

{% include "downloads.liquid" app: "tdsr-server" %}

### Uphide

Hide a Windows update that causes problems, such as a driver update. You can also restore hidden updates so Windows offers them again.

Run the file, accept the administrator prompt, and choose which updates to hide or restore.

{% include "downloads.liquid" app: "uphide" %}

<script src="/js/downloads.js" defer></script>
