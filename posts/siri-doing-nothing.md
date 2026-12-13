---
title: Siri needs a gig of RAM to do nothing
description: Siri was sitting at 0% CPU with 915 MB of memory, so I went through its heap. Over half of it is fragmentation, and 270 MB of it is completely empty.
published_date: 2026-12-13 13:31:00.412928 +0000
layout: post.liquid
is_draft: false
---
My M5 Mac was having a morning. Rust was compiling, Java was sitting on 6 GB of RAM, and QEMU was pretending to be an Android phone. They were all using a lot of memory, but they were all doing something with it.

And then there was Siri. 0.0% CPU, 915 MB of RAM.

Nine hundred and fifteen megabytes. To sit there. So I had Claude help me figure out what it was keeping in there.

## It really is doing nothing

On macOS 27, the process is called Siri AI, and its bundle ID is `com.apple.campo`. First, `sample`, which grabs every thread's stack once a millisecond. Five seconds of that got us 4,449 samples of the main thread, and all 4,449 ended like this:

```
_DPSNextEvent  (in AppKit)
  ...
    __CFRunLoopServiceMachPort  (in CoreFoundation)
      mach_msg  (in libsystem_kernel.dylib)
        mach_msg2_trap  (in libsystem_kernel.dylib)
```

That's a run loop blocked in the kernel, waiting for a Mach message. The event thread was doing the same thing, and the other three threads were parked in `__workq_kernreturn`, which is where libdispatch workers go when there's no work. We then watched its CPU time for 45 seconds, and it didn't go up by even a hundredth of a second.

That part's fine. Blocking until somebody needs you is what a good app does. It just doesn't usually take a gig of RAM.

## ps doesn't tell you

If you check with `ps`, it says Siri AI is only using about 345 MB. That's its resident size, which only counts pages in physical RAM right now. What macOS actually holds against a process is its physical footprint, which also counts the dirty pages that have been compressed or swapped out. The `footprint` command gives you that one, and it says 915 MB.

So the kernel had already decided nobody was going to miss most of Siri's memory, and packed it away. `ps` just doesn't mention it.

`footprint` also breaks it down by category. I was expecting graphics, or maybe some piece of a language model. Nope, 821 MB of it is plain old `malloc`. Second place is CoreAnimation, with 21.

## Over half of it is holes

`vmmap -summary` breaks that down by malloc zone. Adding up all of them:

- 360 MB allocated, across 2,120,146 separate allocations. That's an average of 178 bytes each.
- 473 MB of fragmentation, or 57%.

Memory gets handed back to the kernel in whole pages, and a page on Apple silicon is 16 KB. If you fill one with small objects and then free all but one of them, that last 48-byte straggler keeps the other 16,336 bytes around with it. Do that for ten days and over half your heap is holes.

It gets dumber. `vmmap` also has a line for "Malloc Small (empty)", which is malloc regions with no live allocations in them at all. Siri AI had 305 of them, and they still added up to about 270 MB of dirty memory, nearly all of it compressed or swapped. So my Mac had spent actual CPU time saving a copy of nothing.

Oh, and its total virtual size is 400.4 GB. 389.8 GB of that is guard regions, which exist specifically so that nobody can use them. That costs basically nothing, and it's good security practice, but still. 389.8 GB of memory you're not allowed to touch.

## It's not even a leak

I assumed it was leaking, so we ran `leaks`:

```
Process 24501: 105 leaks for 5184 total leaked bytes.
```

So about 5 KB, out of 915 MB. Everything else is still reachable, which means Siri AI knows exactly where it all is and is keeping it on purpose.

I did look at what those five kilobytes were, though. `leaks` listed 21 root leaks, and 19 of them were `NSAccessibilityCustomAction`. Of course it's the accessibility stuff.

## What's it keeping?

`heap` lists everything that's still allocated, by class. Here's some of it:

- 211,778 `CFString`s.
- 6,941 `PRSRankingItem`s, which are ranked search results, at exactly 1 KB each. There was no search open.
- 6,078 `PRSL2FeatureVector`s, the numbers for ranking them with.
- 8,493 `SFCard`s, for presenting them.
- 5,275 `NSOperationQueue`s. An operation queue is a list of work to do. Siri has over five thousand to-do lists, and is doing nothing.

## Why does Siri have search results?

Because it's also Spotlight. Here's the start of `com.apple.Spotlight.plist`, Spotlight's own launch agent:

```
"Disabled" => {
  "#Else" => false
  "#IfFeatureFlagEnabled" => "IntelligenceFlow/Campo"
  "#Then" => true
}
```

Campo is the new Siri. If it's on, launchd doesn't run Spotlight at all. `com.apple.campo.plist` has the same check the other way around, and Siri AI links `SpotlightUIInternal.framework` and does the job itself.

So every time I open Spotlight, I'm opening Siri. I'd done it 12 times in the half hour before this, and it wrote 47,081 lines to the system log in that time, or about 3,900 each. 7,265 of them were this one:

```
[com.apple.spotlight.ui:fte] shouldShowFTE based on newFTECount
```

I'm fairly sure FTE is "first-time experience", as in the welcome screen. It's asking itself whether we've met about 600 times every time I open it. It's been running for ten days. We've met.

## Maybe it gives it back?

The charitable explanation is that it's a cache. It keeps old results around so the next search is fast, then lets go of them once things go quiet. And it does do a little of that. Two minutes after my last search, it logged that it was cooling down its query parser.

So I left it alone, and measured it again about nine minutes later. I hadn't opened it once in between.

- Footprint: 915 MB, up to 926 MB.
- Allocated: 360.3 MB, up to 360.5 MB.
- Fragmentation: 473.4 MB, up to 483.7 MB.

It grew by 11 MB, and 10 of those were holes. Siri did nothing for nine minutes and somehow ended up with more nothing than it started with.

To be completely fair, some of that could be from us poking at it. And my Mac has 32 GB of RAM and wasn't under any memory pressure, so this wasn't actually slowing anything down. It's also been worse: its peak is 1.2 GB.

## So, yeah

Siri is doing nothing because nobody asked it to do anything, which is fair. It just needs most of a gig to do it, and over half of that is holes.

My favorite part is still what it logs when I close it:

```
[com.apple.spotlight.ui:Invocation] Skipping, already dismissed.
```
