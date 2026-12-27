<p align="center">
  <img src="images/rustle.png" width="112" alt="Rustle logo">
</p>

<h1 align="center">Rustle</h1>

<p align="center">A web browser for Windows with its own engine, written in Rust.</p>

![Rustle 1.0.0-rc.46 showing a GitHub page](images/screenshot.png)

Rustle has its own HTML parser, CSS engine, layout and page painting. It isn't based on Chromium, Firefox or WebKit. JavaScript runs on V8, the script engine that Chrome uses too.

It is a release candidate. Many sites work and some don't, and it is a good deal slower than Chrome. If you try it, keep another browser installed.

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

These numbers are from the last week of December 2026, on one Windows 11 PC, with rc.45 next to Chrome 159. rc.46 is a small security release on top of rc.45 and hasn't been measured again.

| | Rustle rc.45 | Chrome 159 |
|---|---|---|
| Web platform tests, files passed completely (of 3,749) | 1,755 | 3,469 |
| Speedometer 3.1, higher is better | 4.75 | 24 to 27 |
| Memory with 24 tabs of real websites | 8.2 GB | 4.0 GB |

The [web platform tests](https://web-platform-tests.org/) are the shared test suite of the browser makers. This was a first run over a selection of them, not the whole suite. Counting single checks instead of whole files, Rustle passes about 55% of what Chrome passes.

The memory test took 14 GB in rc.43, an unpublished build from a few days earlier.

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
