# Mohamed Ali Lamkadmi

Solo systems engineer in Morocco. I build agent harnesses, terminal UIs and small languages, mostly in C and C++, and I run everything I use on my own bare-metal Arch machines. No cloud.

Long game: a game studio in Morocco.

## Main work

**[LEVIATHAN](https://github.com/Trafexofive/leviathan)** · C++17 · active
Agent harness for long-running coding work. The model speaks a structured XML action protocol and the runtime owns every tool result, so the model can't forge one. Agents, tools and workflows are YAML manifests. Exec runs under a bubblewrap sandbox, sessions resume and fork with a sub-agent tree, and `leviathan serve` exposes REST, SSE, WebSocket and an OpenAI-compatible endpoint. Terminal UI on inkcell. My entry for the SubQ Contextmaxxing competition (Dec 2026).

**[CORTEX MK3](https://github.com/Trafexofive/agent-lib-cpp)** · C++17 · superseded by LEVIATHAN
The agent runtime LEVIATHAN grew out of: streaming XML protocol parser, multi-provider backends (DeepSeek, OpenRouter, xAI, Groq, llama.cpp, Ollama, …), sandboxed tools, sub-agents, session dumps for post-mortems.

**[Smelt](https://github.com/Trafexofive/smelt)** · C++98 · MVP
Statically typed, GC-managed language that transpiles to readable C. Type inference, instances with methods and constructors, operator overloading, modules, and a stdlib with threads and channels. One CLI: `check`, `emit`, `build`, `run`, `new`, `bind` (extern stubs from C headers).

**[Satori](https://github.com/Trafexofive/satori)** · C99 · alpha
Statically typed scripting language: lexer, parser, typechecker, bytecode VM. The core runs; a good part of the language is still on paper.

**[DeepSearchStack](https://github.com/Trafexofive/DeepSearchStack)** · Python, Go · last commit Nov 2026
Self-hosted search and synthesis. Federates 13 search providers with reciprocal rank fusion, renders pages with Playwright, stores them in a SQLite FTS5 warehouse with SimHash near-dedup, and writes cited answers through a provider-agnostic LLM gateway. Go CLI and TUI on top.

## Also on the bench

| | |
|---|---|
| [GhostLib](https://github.com/Trafexofive/GhostLib) + [FactoryCore](https://github.com/Trafexofive/FactoryCore) | NeoForge 1.21.1 mods. Factorio-style construction drones that physically build and tear down blueprints, plus multiblock machines. Work in progress. |
| [aart](https://github.com/Trafexofive/aart) | ASCII animation editor for the terminal, Go + Bubbletea, vim-style modes, GIF import. |
| [atelier](https://github.com/Trafexofive/open-design-infra) | Infinite-canvas design board with an agent in the loop, stdlib Python and vanilla JS, every change an event in SQLite. |
| [nvim.config](https://github.com/Trafexofive/nvim.config) | My Neovim, in Lua, kept up since 2024. |

Roots: the 42 curriculum, in C. A bash-like [shell](https://github.com/Trafexofive/minishell), a [raycaster](https://github.com/Trafexofive/cub3d), a containerised [stack from scratch](https://github.com/Trafexofive/inception-42).

## How I work

C and C++ first (C++11 unless something newer pays for itself), Python and Bash for glue, Go, Lua or Java where they fit. GNU Make, GCC and Clang, Neovim, git on the CLI. Deploys are bare metal and systemd units. At home I self-host git (Gitea), mail (Postfix, Dovecot, rspamd), DNS (AdGuard), VPN (WireGuard) and Nginx in front of all of it.

If I can't explain it at the system level, I don't run it.

---

[lamkadmi.misc@gmail.com](mailto:lamkadmi.misc@gmail.com) · open to systems-level projects and interesting hackathons.

GODSPEED.
