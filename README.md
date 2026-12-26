# CleverLord

**Systems programmer and infra builder. I write the layer underneath: languages, terminal engines, agent runtimes, and the stacks they run on.**

Mohamed Ali Lamkadmi, solo indie dev. Mostly C, C++ and Python, on Arch and bare metal.

## What I've built

**LEVIATHAN**: an AI agent runtime in C++17, close to 1,000 commits since June 2026.<br>
It has its own tool protocol, streaming, sub-agents, resumable sessions, an HTTP and WebSocket server, and sandboxed command execution with bubblewrap. It can hold a whole repository in context instead of summarising it away. No agent framework underneath.

**inkcell**: the terminal UI engine LEVIATHAN runs on, also C++17.<br>
Built like a small 2D game engine: scenes, surfaces, a tick loop and a diff renderer. No ncurses.

**Smelt**: a statically typed language that compiles to C.<br>
Lexer, parser, resolver, intermediate representation, C code generator and a garbage-collected runtime, written in C++.

**Satori**: a statically typed scripting language in plain C.<br>
Lexer, parser, type checker and a virtual machine. You just have to write your own language at some point. I went for two.

**DeepSearchStack**: self-hosted search in Python and Go.<br>
It asks many sources at once, fuses the rankings, reads the pages and answers with citations, all as separate services on one machine.

**[atelier](https://github.com/Trafexofive/open-design-infra)**: a self-hosted infinite canvas for design work, with an agent that can use it.<br>
Python standard library and plain JavaScript, no framework and no build step. Every change is an event in SQLite, so the UI, the agent and curl all speak the same API.

I'm polishing the rest for release one by one. Each gets a link here when a fresh clone builds and runs.

## Infrastructure

I build my own stacks and automate them until they're boring.

- **One Makefile to run it all.** Mine finds every compose stack in the repository, then builds, starts, checks and backs them up with the same few commands.
- **Small services, plain HTTP.** My core platform is 16 containers. Each one builds and runs alone, and can be swapped without touching the rest.
- **Config is data.** Agents, tools and workflows are YAML files, not code.
- **Bare metal first.** Docker and Compose where isolation helps, systemd where it doesn't.
- **A new machine is one command.** My desktop and shell setup is a repository with its own tests.

## In production

Five data tools on [Apify](https://apify.com/cleverlord), designed, built and run by me, with more than 450 automated tests behind them. If a row fails, you see why and you don't pay for it.

| Tool | What you get |
|---|---|
| [Website Contact Extractor](https://apify.com/cleverlord/website-contact-extractor) | Emails, phones and social links, each with the page it came from |
| [Website Tech Stack Detector](https://apify.com/cleverlord/website-tech-stack-detector) | What a site is built with |
| [Domain Checker](https://apify.com/cleverlord/domain-whois-checker) | Registration, expiry and availability for a list of domains |
| [Website Screenshot](https://apify.com/cleverlord/website-screenshot) | Full-page pictures without cookie banners |
| [Image to Text OCR](https://apify.com/cleverlord/image-to-text) | Text from scans, photos and PDFs |

Want to script them? **[apify-recipes](https://github.com/Trafexofive/apify-recipes)**: CSV in, results out.

## How I work

- **From scratch when it teaches me something**, off the shelf when it doesn't.
- **One layer below.** I want to know what the thing under my code is doing.
- **Measured.** I publish the numbers, including the bad ones.

The long-term plan is a game studio.

## Contact

lamkadmi.misc@gmail.com. Open to systems programming roles, hard problems and good hackathons.
