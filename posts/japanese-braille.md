---
title: I accidentally helped improve Japanese braille back-translation
description: A feature request for Japanese braille in Paperback turned into three weeks of chasing brackets through a language I don't speak.
published_date: 2026-12-14 17:55:24 -0700
layout: post.liquid
---
I don't speak a word of Japanese, and three weeks ago I didn't even know what a BES file was. Somehow, I've spent most of the time since then debugging Japanese braille back-translation.

A Japanese user [opened an issue on Paperback](https://github.com/trypsynth/paperback/issues/1343) asking for Japanese braille and BES files. Paperback already reads a bunch of braille formats, like BRF, PEF, eBraille, and the books you get from BARD, and it can back-translate them into print so you can read them with your screen reader or Paperback's own read aloud. All of that uses [liblouis](https://liblouis.io/) tables through [louis-rs](https://github.com/liblouis/louis-rs), and liblouis has no back-translation table for standard Japanese kana braille. Japanese braille's prefix cells and its number and foreign-word modes don't really fit how a liblouis table works anyway.

BES files are how Japanese braille books are usually distributed. They come from the Braille Editing System, a braille editor that's widely used in Japan, and the format has no published spec. Luckily, it's pretty simple: a `%BET4` header, then pages of cells stored as `0xA0` plus the dot pattern, with a few special bytes marking where lines and pages end.

The user who asked also pointed me at [MOMO](https://github.com/ji6czd/momo), a Japanese braille editor written in Rust. Its `momors-braille` crate had both a BES reader and a back-translator from Japanese braille to kana. Paperback is also written in Rust, so that was convenient, except the crate wasn't on crates.io.

So I [opened an issue on MOMO](https://github.com/ji6czd/momo/issues/3) asking whether they'd publish it. I wrote it in English, with an AI translation into Japanese underneath, and mentioned that being able to use the back-translator without pulling in their whole document formatter would be nice, but definitely not required.

A few days later, MOMO's author had split the project up and published two crates: `momors-braille` with the translators, and `momors-braille-format` with the file formats. The format crate's only dependency was `thiserror`. Hell yeah.

They did ask me to hold off on shipping it in Paperback for a bit, because there were known gaps in the back-translator they wanted to fix first, but they were happy for me to try it out in the meantime. So I did.

## A particularly fun HashMap bug

I found some BES files that are published online: two issues of the city of Tsukuba's braille newsletter, the Japan Braille Library's service guide and newsletters, a guide to writing medical terms in braille, and some novels.

The BES reader handled every one of them. My favorite part is that each line in a BES file records whether it ends a paragraph or wraps onto the next line. I've spent way too much of my life trying to guess paragraphs back out of formatted braille, so I love a format that just tells you.

The back-translator had some problems, though. This braille, `⠶⠼⠃⠚⠃⠉⠏⠴⠀⠼⠙⠐⠡⠝⠶`, should come back as （2023ネン 4ガツ）, which is April 2023, in kana. Instead, I got （2023ネン 4ガツ（, with two opening parentheses. Okay, that's a bug. Then I ran the same program again and got ）2023ネン 4ガツ）, with two closing ones.

I ran it eight times. Twice, both parentheses opened, and six times, they both closed.

In Japanese braille, the opening and closing parenthesis are the same cell, ⠶. MOMO built its back-translation table by looping over its forward table, which maps print characters to braille, and inserting each one under its braille. Both parentheses land on the same key, so whichever one gets inserted last wins. The forward table was a `HashMap`, which Rust seeds randomly in every process, so which way the parentheses in your book faced depended on the seed for that run.

I reported it, along with a few other cases. The author confirmed it, reworked how the back-translator handles brackets, and published 0.14.1, which also makes loading the table fail outright if two print characters ever map to the same braille again. By then I was testing on 19 BES files with 10,621 paragraphs between them. In 0.14.0, 8,564 of those had parentheses or Japanese quotation marks that didn't match up. In 0.14.1, it was down to 289.

## Quotation marks and T-shirts

A lot of the rest came down to ⠤, dots 3-6. Depending on what's around it, it can be:

- An opening Japanese quotation mark, 「
- A closing one, 」
- A hyphen, like in a phone number
- A connecting sign between English and the Japanese that follows it
- A connecting sign between a number and certain kana
- Half of a wave dash, which is ⠤⠤

The connecting sign is where it gets fun. Take Tシャツ, T-shirt. In braille, there's a ⠤ between the English T and the kana, and back-translation should swallow it without printing anything. That's fine until someone wears a T-shirt inside a quote. `⠤⠃⠃⠀⠰⠠⠞⠤⠈⠱⠝⠀⠣⠟⠤` came back from 0.14.5 as 「イイ T」シャツ キテ」. A quotation mark was open, it found a ⠤ after the T, and it pretty reasonably decided that must be the end of the quote. The real closing quotation mark was at the end of the sentence.

By then, I had 67 BES files. In them, there were 29 places where a closing quotation mark came right after English letters or a ○ and before kana. 15 of them really were closing quotation marks, and 14 were connecting signs, so guessing was basically a coin flip.

Earlier on, MOMO's author had explained that Japanese braille doesn't put a blank before a closing quotation mark, which gave me an idea. I tried looking ahead to the next ⠤ in the paragraph. If it has no blank before it, it's the one closing the quote, so this one is a connecting sign. If it comes after a blank, or there isn't one, this one closes the quote. On my files, that got 28 of the 29 right.

I suggested it in my last comment and closed the issue, since everything I'd originally asked for had been more than taken care of. The same day, the author [implemented it](https://github.com/ji6czd/momo/commit/87b03a3), with extra logic to skip over hyphens and ⠤ cells that are part of other symbols.

## Some of the bugs were mine

At one point, I reported that a phone number came out wrong when it wrapped across two lines. The author went and looked at the actual bytes in the BES file, and pointed out that there was no blank there, even though my example had one.

Sure enough, the script I'd been using to collect interesting cases joined lines with a space. Paperback itself didn't. Whoops.

Then the author checked again, and found the same number three times in that newsletter. Two had no blank, and the third actually did. While sorting all of that out, they decided Paperback's way of joining lines was the right one and changed MOMO to do the same.

Another time, one of MOMO's bracket fixes exposed a bug in Paperback. I was treating any run of three or more ⠂ cells as leaders, the dots between a title and its page number on a contents page, and blanking them out. Turns out that's also how Japanese braille writes an ellipsis. Fixing that brought back 311 of them.

## Better test files

Meanwhile, the user who opened the issue pointed me at the Braille Authority of Japan, the body that sets the rules for Japanese braille. It publishes its own newsletters and booklets as BES files with the print editions right next to them, so I could finally check the back-translation against what the text was actually supposed to say.

Those files found more problems. Contents pages end every line by hand and indent each entry's later lines, so Paperback was treating every line as its own paragraph, and a parenthesis closed on the next line got read as opening another one. Joining those lines took the unbalanced paragraphs in those files from 705 to 371.

They also found stray cells at the ends of some lines, which turned out to be indent marks that BES stores at the end of a line and the reader was treating as braille. And they suggested using BES's heading marks for navigation, since the editor lets you mark a line as a heading and records that in the file. Paperback reads headings from BES files now, instead of guessing them from the layout like it has to for BRF.

I mentioned those marks to MOMO's author, and within a few hours, `momors-braille-format` 0.15.0 read them itself, along with a page break mark I hadn't even noticed. That let me delete my own code for them, and the page break mark fixed 37 places where text ran across a page break.

## About the AI part

I used AI for pretty much all of this. It translated every comment I posted on MOMO, and it explained Japanese braille to me as I went. It also wrote most of Paperback's BES support and did the analysis on tens of thousands of back-translated paragraphs I couldn't read myself. A lot of MOMO's commits from these three weeks credit Claude as a co-author, too.

That said, I can't actually read any of the output, so I have no idea how natural the Japanese sounds. Balanced brackets are a decent thing to measure, but text can have perfectly balanced punctuation and still be completely wrong. And Japanese braille doesn't keep enough information to get the kanji back, so the output is always kana.

So if you read Japanese braille, please try it and tell me how it does. I still think it's pretty damn cool that I could make a real contribution to a Japanese braille translator without knowing Japanese.

## Where it ended up

I opened that MOMO issue to ask for one crate on crates.io. Three weeks later, there are two, `momors-braille` is up to 0.14.7, and `momors-braille-format` is on 0.15.2 and reads a bunch of stuff I'd been working around. Paperback's Japanese braille support is merged and will be in the release after 1.2.

All because someone wanted to read their books in Paperback. I fucking love open source.
