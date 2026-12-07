<a href="https://davdleet.com"><img src="assets/banner.svg" width="100%" alt="Sung Won (David) Lee, software developer in Seoul. I like bringing ideas to life. How an idea becomes a thing: idea, prototype, test, ship, live."></a>

### I like bringing ideas to life, whatever field they turn up in.

I'm a software developer in Seoul. When something makes me curious, I usually end up building it: a Rust service that wraps a stubborn Windows DLL, a server that reads receipts with OCR and a language model, a blog platform, a 2D game, an Arduino sketch, a few experiments in Prolog and Verilog.

By day I write C++ on a large production codebase at NH Investment & Securities. That work taught me to care about the unglamorous parts: tests, logs, and what happens after a restart. I bring the same habits to side projects.

[![Email](https://img.shields.io/badge/Email-davdleet1%40gmail.com-cf3434?style=flat-square)](mailto:davdleet1@gmail.com)
[![Website](https://img.shields.io/badge/Website-davdleet.com-152033?style=flat-square)](https://davdleet.com)
[![CV](https://img.shields.io/badge/CV-read%20or%20print-152033?style=flat-square)](https://davdleet.com/cv.html)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-David%20Lee-1f4fbf?style=flat-square)](https://www.linkedin.com/in/david-lee-831174220/)
[![LeetCode](https://img.shields.io/badge/LeetCode-346%20solved-1f4fbf?style=flat-square)](https://leetcode.com/u/davdleet/)

## Things I've built

**Systems**
- [wmca-bridge](https://github.com/davdleet/wmca-bridge): a Rust service that loads a 32-bit, message-driven vendor DLL and turns it into a clean HTTP and WebSocket API, so any language on any machine can use it.
- [socket-chatting](https://github.com/davdleet/socket-chatting): a chat program written directly on sockets in Python.
- [Simple-ATM](https://github.com/davdleet/Simple-ATM): an ATM simulation in C++ with CMake and a test suite.

**AI and back end**
- [ReceiptServer](https://github.com/davdleet/ReceiptServerPortfolio): a Spring Boot service that pulls line items out of receipt photos with OCR and a language model, behind a documented REST API.

**Web**
- [fireblog](https://github.com/davdleet/fireblog): a blog app on Next.js and Firebase. [Live demo](https://fireblog-eight.vercel.app/).
- [Crowdsourcing-Website](https://github.com/davdleet/Crowdsourcing-Website): an open-source site for collecting customizable crowd-sourced data, on Node and EJS.
- [portfolio-site](https://github.com/davdleet/portfolio-site): the source for [davdleet.com](https://davdleet.com). Three files, no build step.

**Data and automation** (private for now, running on my own server)
- **Trading journal (매매일지):** a self-hosted journal for Korean stocks, US stocks and crypto that installs on a phone as a web app. Next.js 15, TypeScript and SQLite, with 109 unit tests and Playwright end-to-end tests. Its order ticket checks each trade against my own written rules before it is sent.
- **Market data recorder:** captures exchange trades and order books around the clock, with reconnects and health logging.
- **Filing alerts:** watches public company filings and sends me a Telegram message when something notable shows up.
- **Strategy lab:** backtests an idea four different ways before it is allowed to run.

Write-ups are on [my site](https://davdleet.com/#projects), and I'm glad to walk through any of them.

**Games, hardware and odd corners**
- [rubys_adventure](https://github.com/davdleet/rubys_adventure): a 2D game in Unity and C#.
- [husky_volume](https://github.com/davdleet/husky_volume): an Arduino sketch.
- [verilog_applications](https://github.com/davdleet/verilog_applications) and [prolog_applications](https://github.com/davdleet/prolog_applications): small programs in a hardware description language and a logic language, because both make you think differently.

**Problem solving**
- [algorithms-practice](https://github.com/davdleet/algorithms-practice): several years of solutions, about 200 from Baekjoon Online Judge here plus 346 on LeetCode.

## How I work

- **Start small, then make it real.** The first version is the smallest thing that runs. The one I keep has tests and survives a restart.
- **Pick the tool for the job.** Rust where memory layout matters, Python for glue and data, TypeScript for anything with a screen, C++ and Java at work.
- **Write it down.** Plain READMEs, and notes on what broke and why.

## Toolbox

- **Languages:** C++, Rust, Python, TypeScript/JavaScript, Java, C#
- **Back end and data:** Spring Boot, FastAPI, Node, PostgreSQL, SQLite, Redis
- **Front end:** React, Next.js
- **Systems:** Win32, MFC, DLLs, sockets, Linux, systemd
- **Testing and delivery:** Google Test, pytest, Jest, Playwright, Jenkins, Docker, Kubernetes
- **Spoken:** Korean and English (fluent), Indonesian (intermediate)

## Say hello

I'm open to new roles, and to conversations about anything above. I'm most at home in systems and performance-sensitive work, and happy wherever I get to build something end to end.

Email is the fastest way to reach me: [davdleet1@gmail.com](mailto:davdleet1@gmail.com)
