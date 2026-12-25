# Project Q

A labor of love for the Alesis QS series and QuadraSynth keyboards and racks.

## The Beginning

This started years ago actually, when I bought a QS 6 at auction. I flipped it quickly but realized that I missed it terribly. I found a QS 8.1 locally with a broken key pivot for cheap and picked it up. I just happened to have a spare pivot from fixing another controller and it worked great. Then my curiosity got the better of me. Card slots? Hmm... So I dug. I bought a RAM card from a friend, then I found a decently priced 8 meg AMD card on eBay. And... I should have known it would be a rabbit hole I'd never get fully out of.

## Trying to use the old tools

After finding as many free patches for the QS as I could online, I looked at card burning. I had no old computers, so I ended up learning I could burn IN the 8.1, but I needed the old apps. Okay, emulation it is. I ran every vintage Mac emulator I could find. I ran CrossOver, I ran UTM, I ran Parallels, I even ran Boot Camp on an older MacBook Air with Windows 7. I found copies of all the old apps. And I worked and worked until I did finally make an instrument, and I did finally burn a card. And it was... terrible. I tried to make a serial adapter; that never worked. MIDI to the 8.1 would sometimes fail. I finally just gave up and put it in storage.

## Enter Claude Code

I know, I know. People hate AI. But seriously, the day I realized I could just ask it to make something, or read something, or make two things work together, that was when I knew I could finally do something cool and then give it to other people. And that's how this was born. I wanted to not only make a software emulator for the QS series, I wanted to make MODERN tools anyone could use to create instruments and burn cards. So yes, these apps have been coded with Claude Code. All the research and digging into file formats and firmware has been done by Claude Code... but the apps came from my mind. I honed the workflows, I rearranged the layouts if they just weren't right. If you hate them, that's on me. I pushed and pushed until the workflow made sense to me and the interface felt right. This wasn't a one-day "Hey Claude, make me an app," and this also isn't an "I built this." I give credit where it is due.

## The Apps

QEngine Beta is out, but it's only the Mac version for now. QForge is coming soon, along with a windows versions. They were developed on the Mac, so I'm not positive the windows versions will be signed, but the Mac versions are and will be. 

- **QEngine**
  This is the player, editor and librarian all in one. It emulates the hardware of a QuadraSynth or QS model, and it works pretty well. The goal is to emulate everything, though instead of forcing you to program from a copy of the actual front panel of your hardware, it has a well-organized edit screen and a full library and patch manager. It can be used as a software instrument, as an editor and patch manager for your hardware, or both. The feature list is pretty extensive, and the plan is to run it on Mac, Windows, possibly Linux, and iPad. The macOS is out in beta.

Firmware images are fairly easy to find, and 6.1 or 8.1 is recommended. SROMS are out there but are likely hard to find. If you have QS .1 series keyboard or QSR (.2 hardware won't do it) and a spare RAM or ROM sound card, QEngine can use a little known trick to pull SROMS from your hardware so you don't have to hunt them down. This can take an hour per chip and there are two chips, so you'll want to keep that in mind.

<a href="https://github.com/peatlabs/project-q/releases"><img src="https://img.shields.io/badge/Download-QEngine%200.9.0%20beta%20for%20Mac-2e5281?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjQgNCA0MyAzNSI+PHBhdGggZD0iTTM0LjUxNDcsNi4wMTQ3bC0yMC42MDgxLDIuMTY2Yy01LjQyNjMuNTcwMy05LjM3NjgsNS40NDg4LTguODA2NCwxMC44NzUxbC43MDgxLDYuNzM3NmMuNTcwMyw1LjQyNjIsNS40NDg4LDkuMzc2NywxMC44NzUxLDguODA2NGwxNC4zNDgxLTEuNTA4Yy41ODY1LS4wNjE3LDEuMDgwNi0uNDQyNSwxLjI4OTItLjk5MzkuMjA5LS41NTExLjA5MTYtMS4xNjM3LS4zMDY1LTEuNTk4bC0xLjM3MDMtMS40OTY4Yy0uMzMwOS0uMzYxNy0uODE5NC0uNTQ2OS0xLjMwNzItLjQ5NTZsLTEzLjE0ODQsMS4zODJjLTIuODI5LjI5NzMtNS4zNzIzLTEuNzYyMi01LjY2OTYtNC41OTEybC0uNzA4My02LjczODVjLS4yOTczLTIuODI5MSwxLjc2MjItNS4zNzIzLDQuNTkxMi01LjY2OTdsMjAuNjA3NC0yLjE2NTljMi44Mjk0LS4yOTc0LDUuMzczLDEuNzYyNyw1LjY3MDQsNC41OTJsLjcwODEsNi43Mzc2Yy4yNTIyLDIuMzk5Mi0xLjIzMDQsNC42Njg5LTMuNDg5NSw1LjQzMDJsLTIuNDY5Ny0yLjY5ODRjLS4zMzA5LS4zNjE3LS44MTk4LS41NDcxLTEuMzA3My0uNDk1OWwtMi4wMTgzLjIxMjJjLS41ODYzLjA2MTYtMS4wODAzLjQ0MjQtMS4yODkzLjk5MzVzLS4wOTE2LDEuMTYzOC4zMDY1LDEuNTk4NGw3LjM4OTUsOC4wNzE0Yy4zMzA5LjM2MTcuODE5NC41NDY4LDEuMzA2OS40OTU2bDIuMDE3OC0uMjEyMWMuNTg2Mi0uMDYxNiwxLjA4MDMtLjQ0MjQsMS4yODkzLS45OTM1LjIwODktLjU1MTUuMDkxMi0xLjE2NC0uMzA2OS0xLjU5ODNsLTEuNTc1My0xLjcyMTRjMy4zMzM5LTEuOTUzLDUuMjY0MS01LjY5OTcsNC44NTY3LTkuNTc2N2wtLjcwODItNi43Mzc2QzQ0LjgxOTQsOS4zOTQ5LDM5Ljk0MDksNS40NDQ0LDM0LjUxNDcsNi4wMTQ3WiIgZmlsbD0iI2ZmZiIvPjwvc3ZnPg==" alt="Download QEngine 0.9.0 beta for Mac (DMG)"></a>

<a href="images/qengine-one-card.png"><img src="images/qengine-one-card.png" width="400" alt="QEngine playing the Sanctuary card"></a>
<a href="images/qengine-two-cards.png"><img src="images/qengine-two-cards.png" width="400" alt="QEngine with two cards stacked"></a>
<a href="images/qengine-editor.png"><img src="images/qengine-editor.png" width="400" alt="QEngine's program editor"></a>

*QEngine: one card, two cards stacked, and the program editor. Click an image to see it full size.*

- **QForge**
  This is the missing piece I have been wanting for years. It can open card images and burn them to your hardware. It can open
  sample files and let you build fully working instruments from them. It has a full sample and loop editor and a key map editor, and it even comes with tools that will shrink your files to make sure they fit on the card. It can save images for use in QEngine or let you burn them. It can even convert instruments from other sample formats and put them on a card. The goal is to make it as easy as possible for anyone to make their own cards from scratch.

<a href="images/qforge-start.png"><img src="images/qforge-start.png" width="400" alt="QForge's start page"></a>
<a href="images/qforge-main.png"><img src="images/qforge-main.png" width="400" alt="QForge's main window"></a>
<a href="images/qforge-key-map.png"><img src="images/qforge-key-map.png" width="400" alt="QForge's key map"></a>
<a href="images/qforge-sample-editor.png"><img src="images/qforge-sample-editor.png" width="400" alt="QForge's sample editor"></a>

*QForge: the start page, the main window, the key map with Fit to Card, and the sample editor.*

## How you can help us now: the MIDI test

If you have an Alesis QS or QuadraSynth, keyboard or rack, you can help Project Q work with more models. **[Run the QS MIDI Test](https://peatlabs.dev/qs-midi-test.html)** in Chrome or Edge with your unit connected over MIDI. Its tests only listen and read: nothing is written to your unit, and nothing on it is changed or erased. When you're done, send the results with one click, or save them to a file.

## Deep documentation is coming

Do you want to mess with this data and make your own projects? Go for it. Everything that can be documented will be, and it will be posted. This isn't a private thing I won't share; I want it all out there. And by all means, if you have data, share it with us!

Here are a few things that are coming:

- How a QS sound card is laid out, and how cards are burned over MIDI
- The keyboard's sysex: reading and writing programs, mixes, effects and global settings
- How the voice engine behaves, measured from the firmware: envelopes, detune, pitch, filters, levels
- How the effects chip works
- Loop finding for sampled instruments

## Not affiliated

Project Q is an independent project. Alesis, QS and QuadraSynth are trademarks of their owners, used here only to say what the tools work
with. Project Q does not include or distribute Alesis's sample ROMs, firmware or factory sounds.

Project Q is also not connected in any way to [ProjectQ](https://github.com/ProjectQ-Framework/ProjectQ), the open-source quantum
computing framework; the names are only similar.
