---
layout: default.liquid
title: MacDirStat Support
permalink: /macdirstat
description: Help with MacDirStat, a disk usage app for the Mac.
---
# MacDirStat Support

MacDirStat shows what's taking up space on your Mac. This page covers version 1.1 and later, which needs macOS 15 or later.

## Contact

Found a bug, or need help? Email me at [trypsynth@gmail.com](mailto:trypsynth@gmail.com). Please include your macOS version and your MacDirStat version, which is in the MacDirStat menu under About MacDirStat.

## Getting started

1. Open MacDirStat and select a drive, or press Command+O to choose any folder.
2. Press Scan. The Mac App Store version asks you to confirm a drive the first time you scan it.
3. Explore the results, which start with the largest items. Right Arrow opens a folder, and Left Arrow closes it.

There's more in the app, in the Help menu under MacDirStat Help.

## Keyboard shortcuts

- Command+O: open a folder
- Command+R: scan again
- Command+Period: stop a scan
- Command+F: search by name
- Command+Left Bracket: go back to your drives and folders
- Shift+Command+R: show the selected item in Finder
- Option+Command+C: copy the selected item's path
- Shift+Command+E: save everything to a CSV file

## Common questions

### Why do some folders say "No access"?

macOS keeps some folders private, such as the ones that hold your Mail and Messages. MacDirStat marks them instead of pretending they're empty, and leaves them out of its totals.

If you have the version from GitHub, you can include most of them by turning on MacDirStat in System Settings, under Privacy & Security, Full Disk Access. The Mac App Store version can only read what you choose, and Full Disk Access doesn't change that.

### Why is the total less than the used space macOS shows?

macOS also counts things a scan can't see, such as snapshots, other system volumes, and folders marked "No access."

### If I delete something, will I get back the size it shows?

Not always. Copies of a file on the same drive can share storage, but MacDirStat lists each one at its full size. Snapshots can also hold on to deleted files for a while.

### Can MacDirStat delete files?

No. It never changes or deletes what it scans. Use Show in Finder to go to an item, and delete it there.

### Will it download my iCloud files?

No. Files that are only in the cloud are listed as "In the cloud," and stay there.

## Privacy

MacDirStat doesn't collect anything. Read the [privacy policy](/macdirstat/privacy).
