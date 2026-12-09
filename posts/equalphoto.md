---
title: Making Apple's image descriptions equally useless for everyone
description: Apple keeps refusing to describe images to blind people because they may contain sensitive content. EqualPhoto is a Mac app that extends the same courtesy to the sighted.
published_date: 2026-12-09 15:56:43 -0700
layout: post.liquid
---
A couple of weeks ago, a sighted friend sent a meme in a Discord server I'm in. I was on my Mac, so I hit VO-Shift-L on it, and got this:

> Intelligent Image Description can't describe this image because it may contain sensitive content.

Oh...kay? Maybe it was something graphic? I asked ChatGPT instead, which told me it was a manga-style reaction image of a smirking man in a suit, with a speech bubble reading "BITCHES AND WHORES."

That's it. That's the sensitive content. Apple looked at two swear words and decided a grown adult couldn't be trusted to hear them.

Blind people get this constantly. Sighted people, meanwhile, look at whatever they want, completely unsupervised, and nobody at Apple loses any sleep over it.

I've said for a while that the fair thing would be to give the sighted folks the same protection. Someone pointed out that'd make a great April 1st Mac app. I can't sit on a joke for five months, so here's [EqualPhoto](https://github.com/trypsynth/EqualPhoto).

## What it does

Open an image, and Apple's own Vision framework finds every face, person, animal, barcode, and line of text in it, and puts a black bar over each one. Then it tells you it can not display the image because it may contain sensitive content.

You can ask what the sensitive content is. The answer is about as useful as the real one.

You can also press Show Original. Go ahead.

There are four sensitivity levels, from Lenient, which only covers faces and barcodes, up to Cupertino, which blacks out the entire image, because it is an image, and someone might look at it.

And it's fully accessible. VoiceOver reads you the same refusal everyone else is staring at, which makes this the only image app where blind and sighted people get an identical experience. You're welcome.

## Get it

Grab `EqualPhoto.zip` from the [releases page](https://github.com/trypsynth/EqualPhoto/releases/latest). It needs macOS 14 or later, and nothing you open ever leaves your Mac, which is for the best, since it may contain sensitive content.
