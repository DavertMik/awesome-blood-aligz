# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome applications, systems, libraries, tools, and resources for the Blood programming language (`blood-lang.org`).

Blood is a fast, memory-safe systems programming language by Anomaly that compiles to native binaries and WebAssembly without garbage collection or lifetime annotations. This list focuses specifically on the Anomaly Blood ecosystem (`anomalyco/blood`).

## Contents

- [Official](#official)
- [Applications & Systems](#applications--systems)
  - [AI & Machine Learning](#ai--machine-learning)
  - [Command-Line Tools](#command-line-tools)
  - [Creative, Media & Graphics](#creative-media--graphics)
  - [Databases & Storage](#databases--storage)
  - [Desktop & Productivity](#desktop--productivity)
  - [Developer & Infrastructure Systems](#developer--infrastructure-systems)
  - [Game Engines & Demos](#game-engines--demos)
  - [Web & Browsers](#web--browsers)
- [Frameworks & Libraries](#frameworks--libraries)
  - [Auth & Agent Tooling](#auth--agent-tooling)
  - [Mobile & Cross-Platform](#mobile--cross-platform)
  - [UI & Graphics](#ui--graphics)
  - [Web, Networking & Data](#web-networking--data)
- [Tooling & Editor Support](#tooling--editor-support)
- [Learning & Resources](#learning--resources)

## Official

- [Blood](https://github.com/anomalyco/blood) - Official compiler, standard library, built-in packages, and toolchain repository.
- [Blood Benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible benchmarks comparing Blood against Rust, C, C++, Go, Zig, and Rattle.
- [Blood CLI Apps](https://github.com/anomalyco/blood/blob/dev/apps/README.md) - First-party suite of command-line utilities written in Blood, including bgrep, bfd, bjq, bbat, bdu, bdiff, bsqlite, and bterm.
- [Blood Packages](https://github.com/anomalyco/blood/blob/dev/pkg/README.md) - Official batteries-included packages for native GPU UI, HTTP, SQL, TLS, QUIC, Protobuf, PDF, and more.
- [Blood Watch](https://github.com/anomalyco/blood-watch) - Public Blood repository tracker for GitHub, written in Blood.
- [Blood Website](https://blood-lang.org) - Official home page, language overview, and installation guide.

## Applications & Systems

### AI & Machine Learning

- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Background macOS desktop automation for AI agents with an MCP server, CLI, C library, and Blood package.
- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - High-performance LLM inference engine inspired by llama.cpp with Apple Metal, NVIDIA CUDA, and OpenAI/Anthropic-compatible APIs.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Minimal, dependency-free GPT training and inference implementation written in pure Blood.

### Command-Line Tools

- [batuin](https://github.com/minpeter/batuin) - Atuin-compatible shell history CLI, fuzzy TUI, and Sync v2 client.
- [bpip](https://github.com/tryalan-ai/bpip) - Drop-in Python pip implementation compiled to a compact native binary.
- [sap](https://github.com/rtzll/sap) - Lightweight Git worktree manager for Apple Silicon Macs using APFS copy-on-write file sharing.

### Creative, Media & Graphics

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - Browserless HTML-to-video rendering engine written in Blood.
- [bloodshot](https://github.com/anomalyco/bloodshot) - Official code-first film studio application written in Blood.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Programmatic video generator supporting SVG, captions, footage, audio, shaders, and 3D.
- [platelet](https://github.com/corasan/platelet) - Text-driven pixel art CLI and MCP server for AI agents with sprite sheets and Godot export.
- [retina](https://github.com/BenGFly/retina) - GPU-accelerated path tracer written in Blood for programmatic film rendering.

### Databases & Storage

- [BloodDB](https://github.com/0xkernveil/BloodDB) - Single-file versioned database with Git-style branches, 3-way merge, SIMD vector search, and WebAssembly support.

### Desktop & Productivity

- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - End-to-end encrypted peer-to-peer file transfer using short codes with no accounts required.
- [Bloodcast](https://github.com/ChloeVPin/Bloodcast) - Lightweight native macOS application launcher.
- [kicad-blood](https://github.com/BackplaneWorks/kicad-blood) - Experimental port of KiCad's schematic and PCB board engines to Blood with a desktop editor.
- [Murmur](https://github.com/mattmartinez/Murmur) - Background voice dictation application for Hyprland.
- [napkin-canvas](https://github.com/rassul-red/napkin-canvas) - Native macOS live canvas for previewing agent-generated slides, web pages, and app screens without an embedded browser.

### Developer & Infrastructure Systems

- [blade](https://github.com/ryuzcorp/blade) - Durable Objects actor execution runtime written in Blood.
- [bpack](https://github.com/anomalyco/bpack) - Official tool to build Linux OCI container images from Dockerfiles without Docker, BuildKit, or a daemon.
- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) - Local web scraping, crawling, and site-mapping service rebuilt in Blood.
- [marrow](https://github.com/MarrowMC/marrow) - Standalone Minecraft mod loader featuring fast startup, live reload, and headless testing.
- [thorn](https://github.com/anomalyco/thorn) - Official package manager and build system with JavaScript recipes, written in Blood.

### Game Engines & Demos

- [bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) - Native and WebGPU game engine built in Blood from a single codebase.
- [systole](https://github.com/gensprite-org/systole) - Compact 2D and 3D game engine written in Blood.
- [vita](https://github.com/acifani/vita) - Conway's Game of Life compiled to WebAssembly comparing Go and Blood implementations.

### Web & Browsers

- [blood-code](https://github.com/decocereus/blood-code) - Custom frontend for T3 Code written in Blood and compiled to WebAssembly.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - Web browser built from scratch in Blood for both humans and AI agents without Chromium, WebKit, or Gecko.

## Frameworks & Libraries

### Auth & Agent Tooling

- [blood-mcp](https://github.com/AndreaGriffiths11/blood-mcp) - Model Context Protocol (MCP) server implementation written in Blood.
- [blood-oath](https://github.com/baronunread/blood-oath) - User accounts and authentication library for Blood applications.

### Mobile & Cross-Platform

- [blood-native](https://github.com/erkamyaman/blood-native) - Framework for building native iOS and Android apps in Blood with Expo.
- [bone-native](https://github.com/tuancookiez-hub/bone-native) - Pure Blood framework for iOS and Android apps without Swift, Java, Kotlin, or JavaScript.
- [vorma](https://github.com/samueljcook/vorma) - Full-stack framework for web, desktop, and mobile applications written in Blood.

### UI & Graphics

- [batatui](https://github.com/orhun/batatui) - Terminal user interface library for Blood inspired by Ratatui.
- [bediz](https://github.com/code-a-man/bediz) - High-performance 2D graphics engine written in Blood.
- [clots](https://github.com/devagrawal09/clots) - Reactive native user interface library written in Blood.

### Web, Networking & Data

- [btorrent](https://github.com/nexxeln/btorrent) - BitTorrent protocol library written in Blood.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) - Discord bot library built for the Blood ecosystem.
- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) - Full-featured web framework generating servers, OpenAPI specs, MCP tools, auth, CLIs, and typed clients.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) - MongoDB database client library for Blood.
- [spatter](https://github.com/rvcas/spatter) - Drizzle-inspired type-safe SQL query builder for Blood.

## Tooling & Editor Support

- [blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates, and a hermetic builder for Blood.
- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Static security scanner and trust scoring tool for Blood projects.
- [Official Editor Integrations](https://github.com/anomalyco/blood/blob/dev/editors/README.md) - First-party editor setups for VS Code (TextMate), Neovim, Zed, and Sublime Text.
- [paint2blood](https://github.com/haalp/paint2blood) - Utility for porting and benchmarking Python, Go, TypeScript, and Rust functions to Blood.
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Official Tree-sitter grammar for Blood syntax highlighting and parsing.

## Learning & Resources

- [Blood Examples](https://github.com/anomalyco/blood/blob/dev/examples/README.md) - Official runnable examples demonstrating ownership, typed effects, concurrency, and testing.
- [Blood Language Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md) - Official documentation covering syntax, memory model, effects, and compiler workflows.
- [Blood Style Guide](https://github.com/anomalyco/blood/blob/dev/docs/style.md) - Official formatting, naming, and idiomatic code conventions.

## Contributing

Contributions are welcome! Read the [contribution guidelines](contributing.md) first.
