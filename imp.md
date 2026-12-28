---
layout: default.liquid
title: Imp Support
permalink: /imp
description: Help with Imp, a Mac app that explains Objective-C type encodings.
---
# Imp Support

Imp explains Objective-C type encodings, the runtime metadata they come from, and the memory layouts they describe. It needs macOS 15 or later.

## Contact

Found a bug, or need help? Email me at [trypsynth@gmail.com](mailto:trypsynth@gmail.com). Please include your macOS version and your Imp version, which is in the Imp menu under About Imp. If an encoding gives a result you didn't expect, include the encoding too.

## Getting started

1. Open Imp and paste an encoding into Decode, or choose one of the examples.
2. Use Structure to see what each part means, Layout to see its size and padding, and Declarations to get it as Objective-C, C, Rust, or Swift.
3. Choose Runtime in the sidebar to find real methods, and press Return on one to decode it.

There's more in the app, in the Help menu under Imp Help.

## Keyboard shortcuts

- Command+1 through Command+4: Decode, Runtime, Compare, and Reference
- Option+Command+1 through Option+Command+3: Structure, Layout, and Declarations
- Command+L: edit the encoding
- Command+K: compare the encoding you're viewing with another one
- Command+F: search, or find in the encoding
- Command+Left Bracket and Command+Right Bracket: go back and forward in Runtime
- Shift+Command+O: open a framework
- Shift+Command+C: copy a report

## Common questions

### Can Imp look inside other apps?

No. Runtime only shows what's loaded in Imp itself, which includes a lot of Apple's own frameworks. To load another public framework that comes with macOS, choose Open Framework in the File menu.

### Why can't I choose Swift or Rust for some encodings?

The encoding doesn't have enough in it to write a safe declaration in that language. VoiceOver reads the reason on the button, and it also appears when you hold the pointer over it.

### Why does it say "Approximate" or "Undetermined"?

Encodings leave things out, such as typedef names, packing, and the original types of bitfields. When something is missing, Imp tells you instead of guessing.

### Does Imp run any of the methods it lists?

No. It only reads their names and encodings.

## Privacy

Imp doesn't collect anything. Read the [privacy policy](/imp/privacy).
