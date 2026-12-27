<p align="center">
  <img src="images/rustle.png" width="112" alt="Rustle logo">
</p>

<h1 align="center">Rustle</h1>

<p align="center">A web browser for Windows with its own engine, written in Rust.</p>

**Rustle is a work in progress.** The goal is to be as good as the main browsers first, and then better than them. It isn't there yet. Many sites work and some don't, and it is a good deal slower than Chrome. If you try it, keep another browser installed.

![Rustle 1.0.0-rc.46 showing a GitHub page](images/screenshot.png)

Rustle has its own HTML parser, CSS engine, layout and page painting. It isn't based on Chromium, Firefox or WebKit. JavaScript runs on V8, the script engine that Chrome uses too.

## Download

[Get the latest version](https://github.com/arnoac/rustle/releases/latest) for Windows 10 or 11, 64-bit. The installer is about 60 MB. There is no macOS or Linux version yet.

The installer has no code signing certificate yet, so Windows may warn about an unknown publisher.

Rustle looks for updates by itself and installs one when you click "Relaunch to update". It refuses updates that don't carry Rustle's own signature.

**If you have rc.45**, that button doesn't work. Download the current installer, close Rustle and run it once. Your tabs, bookmarks, passwords and settings stay.

## What it does

The usual things are there: tabs, several windows, private windows, bookmarks, history, saved passwords, downloads you can pause and resume, printing, a PDF viewer, picture-in-picture, passkeys through Windows Hello and developer tools.

Ads and trackers are blocked by default, using EasyList and EasyPrivacy. You can turn that off for one site or everywhere. Third-party cookies are always blocked.

On the new tab page you can keep live clips, which are parts of other web pages that stay up to date.

Web pages run in separate processes that can't open your files or start programs. Rustle sends no telemetry.

## Where it stands

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/scores-dark.svg">
  <img src="images/scores-light.svg" alt="Rustle rc.45 and rc.39 compared with Chrome, Edge, Firefox and Safari. The numbers are in the table below.">
</picture>

The web test results of the other browsers are public ones from [wpt.fyi](https://wpt.fyi/). Everything else was measured on one Windows 11 PC. Chrome's web tests ran there too and came out 2 points lower than on wpt.fyi, so small differences mean little.

| | Rustle rc.45 | Rustle rc.39 | Chrome | Edge | Firefox | Safari |
|---|---|---|---|---|---|---|
| Official web tests | 47% | 25% | 95% | 94% | 91% | 86% |
| Speedometer 3.1 | 4.8 |  | 27.2 | not measured yet | not measured yet |  |
| JetStream 3 | 189 |  | 257 | not measured yet | not measured yet |  |
| Memory with 24 tabs | 8.2 GB |  | 4.0 GB | not measured yet | not measured yet |  |

rc.39 was the first public version, six days before rc.46. It passed 25% of the web tests and rc.45 passes 47%. Its speed and memory have not been measured.

Rustle is behind the other browsers in all four. The chart is redrawn with every release, so you can see whether the gap is closing.

The numbers are from December 2026 and rc.45. rc.46 is a small security release on top of it and hasn't been measured again.

- The [web tests](https://web-platform-tests.org/) are the suite that browser makers share. The chart counts 3,743 files from it, a selection and not the whole suite. The public results are for Chrome 159, Edge 159, Firefox 162 and Safari 27.3. Some files ran in real tabs in rc.45, which rc.39 can't do in this test. That accounts for less than one point.
- Speedometer, JetStream and memory were measured with Chrome 159. Safari is missing there because it doesn't run on Windows.

## Milestones

Reached:

- rc.39, 21 December 2026: the first public version.
- rc.45: 47% of the web tests above, up from 25% in rc.39.
- rc.45: web pages run in separate processes that can't open your files or start programs.
- rc.45: 24 tabs of real websites fit in 8.2 GB of memory. A build from a few days earlier needed 14 GB.

Next:

- Pass 60% of the web tests above. It is 47% now.
- Score 10 in Speedometer. It is 4.8 now.
- Need no more memory than Chrome for the same 24 tabs, which is about half of what Rustle needs now.
- Run embedded pages from other sites in a process of their own.

Later:

- Pass as many of the web tests as Safari, then as many as Chrome.
- Match Chrome in Speedometer and JetStream.
- Beat Chrome on pages with live data, such as stock charts: new prices on screen sooner, with less memory.
- Version 1.0, after a security check by people outside the project.

These are goals and not promises, and they have no dates.

## Known problems

- YouTube stops after about 45 seconds, or when you skip to another point in the video.
- Twitch streams start slowly and can stutter at first.
- Video calls and screen sharing don't work yet.
- Netflix and other services with copy-protected video don't play.
- There are no browser extensions.
- Busy pages keep the processor working harder than in Chrome, even when you only leave them open.
- An embedded page from another site still shares a process with the page around it.

Speed, memory and the failing web platform tests are what is being worked on now. Each [release](https://github.com/arnoac/rustle/releases) lists what changed.

## Reporting a problem

[Open an issue](https://github.com/arnoac/rustle/issues) with the address of the page, what you expected, what happened, and the version from the About page. Please leave out passwords and anything private in screenshots.

## Parts by others

Besides V8, Rustle uses rustls for secure connections, ANGLE for WebGL, resvg for SVG images, hayro for PDF files and Brave's adblock library for matching the block lists, along with smaller libraries. They stay under their own licenses.

## License

Copyright (c) 2026 Arno Agten. All rights reserved.

You may install and use the copies published here. Rustle isn't open source. This repository holds the installers and updates, not the source code.
