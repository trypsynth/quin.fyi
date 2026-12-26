---
title: I opened Siri, and it opened Siri
description: There are three Siri apps on my Mac, and two of them are sitting in the Applications folder, both named Siri. One is 20 instructions long, and all it does is open another Siri, which hands everything to the third.
published_date: 2026-12-26 13:50:13.366582 +0000
layout: post.liquid
is_draft: false
---
When I was [figuring out why Siri needs a gig of RAM to do nothing](/posts/siri-doing-nothing.html), I noticed there are three separate Siri apps on my Mac:

- `/System/Applications/Siri.app`
- `/System/Library/CoreServices/Siri.app`
- `/System/Applications/Siri AI.app`

Two of those are in the Applications folder, and VoiceOver reads both of them as Siri. I wanted to know what all three of them were for.

## /System/Applications/Siri.app

This is the first Siri in your Applications folder. It's 1.8 MB, and almost all of that is icons. Running `strings` on the executable gets you a version string that says it's from a project called Docklets, this path, and not much else:

```
/System/Library/CoreServices/Siri.app
```

The code that launches Siri is 20 instructions long. Here's all of it:

```
pacibsp
stp x20, x19, [sp, #-0x20]!
stp x29, x30, [sp, #0x10]
add x29, sp, #0x10
adrp x1, 4
add x1, x1, #0x0
mov x0, #0x0
mov x2, #0x0
mov w3, #0x0
bl _CFURLCreateWithFileSystemPath
cbz x0, done
mov x19, x0
mov x1, #0x0
bl _LSOpenCFURLRef
mov x0, x19
bl _CFRelease
done:
mov w0, #0x0
ldp x29, x30, [sp, #0x10]
ldp x20, x19, [sp], #0x20
retab
```

The first four instructions sign the return address and set up the stack frame, and the last three tear it down, authenticate the return address, and return. The `adrp` and `add` pair loads a constant string containing the CoreServices path. The three `mov` instructions after that pass the default allocator, the POSIX path style, and false for whether the path is a directory, and `CFURLCreateWithFileSystemPath` turns all of that into a URL.

If that fails, it skips straight to the end. Otherwise, it hands the URL to `LSOpenCFURLRef` with no output parameter, releases the URL, and returns 0. It never checks what `LSOpenCFURLRef` returned, so the launcher reports success whether or not anything actually opened. It also saves `x20` on the stack and never uses it.

So the Siri app in your Applications folder is a launcher for another app called Siri.

## /System/Library/CoreServices/Siri.app

This looks like the original Siri. It launches when I log in, and it's been running for 23 days. It uses about 26 MB of RAM, which is pretty reasonable next to its successor.

In the six hours before I checked, it logged 1,933 lines, and not one of them was about Siri. My Mac spent most of that time asleep with the lid closed, and every time it woke up for a few seconds to check on things, Siri logged about 61 lines of CoreAudio and Bluetooth housekeeping. From when I opened the lid until I checked, over half an hour later, it logged nothing at all.

## /System/Applications/Siri AI.app

This is the one from the RAM post. Apple calls it Campo internally. It's the same process I was poking at then, PID 24501, and it's also been running for 23 days. It's up to 990 MB now, and its peak is 1.3 GB. As I found out last time, it's also Spotlight.

It's also the second Siri in the Applications folder. The bundle is called `Siri AI.app`, and its `Info.plist` gives its display name as Siri AI, but the English localization changes that to just Siri. So Finder lists two apps called Siri, one after the other.

What I wanted to know was why the original Siri was still running, since Campo seems to have taken over its job.

## Launching Siri

I opened `/System/Applications/Siri.app` and then pulled up the unified log. I've trimmed this down a lot:

```
06:31:04.007 launchd: Successfully spawned Siri[69443]
06:31:04.020 Siri[69443]: LSOpenCFURLRef
06:31:04.045 Siri[1470]: application became active
06:31:04.053 Siri[1470]: SiriNCActionHotkeyActivate
06:31:04.053 launchd: exited due to exit(0), ran for 53ms
06:31:04.054 Siri[1470]: [Campo] Routing invocation through Campo
06:31:04.069 Siri AI[24501]: Received request
06:31:04.236 Siri AI[24501]: From SRUIFSiriSessionStateIdle; To SRUIFSiriSessionStateListening
```

The launcher ran for 53 milliseconds. The original Siri treats it as a hotkey press, even though I opened it from the Applications folder, and passes the request along to Campo, which starts listening.

So opening Siri opens Siri, which opens Siri AI.

From launchd starting the launcher to Siri AI listening took 229 milliseconds, so it's not like it's slow. I did it a second time and got 237. My guess is that most of this is there so the old ways of invoking Siri keep working.

The other Siri in the Applications folder, the one that's really Siri AI, skips all of this. Opening it sends a reopen event to the Siri AI that's already running, which puts up a window of its own. The original Siri doesn't log a thing.

## It's checking whether Siri is available

If you turn on debug logging and open Siri again, you get a lot more to read. Siri AI was on screen for about five seconds, and in that time it logged this 39,323 times:

```
[com.apple.GenerativeModels:availability] Returning cached enhanced Siri availability.
```

It also logged `Returning cached enhancedSiriWasEverAvailable.` 39,325 times. That's Siri asking whether Siri is available nearly 8,000 times a second, while it's on my screen listening to me.

With debug logging on, it also took about 1.3 seconds to start listening instead of 229 milliseconds, both times I tried it.

## Everything else

I counted 17 processes on my Mac that belong to Siri one way or another. Ten of them have Siri in their names. Three still use the older Assistant naming, two are `corespeechd`, and the other two are `CampoRemoteService` and `media-indexer`. They handle things like speech synthesis, speech recognition, Shortcuts, knowledge services, and settings.

There are also 143 frameworks with Siri in their names, including `SiriRemembers`, `SiriLiminal`, and `PostSiriEngagement`.

## What do the weird ones do?

Like most system frameworks, these don't have a binary on disk. Their code lives in the dyld shared cache, but `dyld_info -exports` will still list everything they export, and you can get a fair way on class names. Most of what follows is me guessing from those.

`SiriLiminal` exports classes like `SLBertClassifier`, `SLODLDProcessor`, `SLUresMitigator`, and `SLProgressiveCheckerAnalyzer`, along with constants for a speaker ID threshold, trailing silence duration, voice trigger event info, and three invocation tokens: `HS`, `JS`, and `Magus`. It logs under the CoreSpeech facility. Liminal means at or near a threshold, and that seems to be what this framework is for. As far as I can tell, it decides whether something that sounded a bit like a request was actually meant for Siri. `HS` and `JS` are presumably "Hey Siri" and "Just Siri". I have no idea what `Magus` is.

`SiriCam` isn't a camera. It has a `CamRequest`, a `RankedAction` that comes with a list of alternatives, and an `AutoConfirmAction` that's either `confirmWithUser` or `skipConfirmation`. I think it ranks the things Siri could do with what you said and decides whether it needs to ask you first. I couldn't work out what CAM stands for. There's also a `Caar`, and I couldn't work that out either.

`SiriVOX` is the HomePod's Siri. It has an `SVXHomePodUIBridgeClientDelegate`, a device setup flow, and an `SVXStoreDemo`, which I assume is for the HomePods on display at the Apple Store. It's on my Mac anyway.

`SiriRaiseToSpeakExclave` is for Raise to Speak, the Apple Watch feature where you lift your wrist and start talking without saying "Hey Siri" first. It exports functions to start it, stop it, and fetch data from the IMU, which is a motion sensor. I have yet to try raising my Mac to bring Siri up.

`SiriTurnRestatement` has a `SiriTurnRestatementCalculator` that produces `restatementScores`. I'm fairly sure it's working out how often you had to repeat yourself.

`PostSiriEngagement` is mostly signal factories, for alarms, calls, calendar events, app launches, HomeKit accessories, and deleting, editing, and sharing photos. Going by the name, it's looking at what you did after you used Siri.

`SiriRemembers` has an `InteractionStore`, `HistoryStats`, and an `AppMatcher`, so it's keeping track of what you've asked for before and which app you wanted it done in.

`SiriSocialConversation` has a `StoryDataModel` with a property called `storyTexts`, and something called `PlayWithMeData`.

`SiriPhoneCATs` has 5,551 exports and no cats. The types have names like `HangUpCallCATsSimple` and `AnnounceVoicemailCATsSimple`, and they're full of dialog IDs, so I think a CAT is something Siri says.

This was all on macOS 27.2.1. I didn't check whether a keyboard shortcut or "Hey Siri" goes the same way.

I went back through three days of the unified log. Every Siri invocation in it was one I did this morning for this post.

I don't use Siri.
