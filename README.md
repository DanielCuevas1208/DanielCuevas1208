# Daniel Cuevas

I build software to understand system behavior. I make complex ideas easier to inspect.

My projects cover developer tools, engineering software, systems, data, graphics, and language design.

I prefer clear interfaces, repeatable results, and small experiments that can grow into useful tools.

## Featured work

### [EngineerMCP](https://github.com/DanielCuevas1208/engineer-mcp)

An MCP server for mechanical-engineering calculations. It provides references, material data, unit checks, and result provenance.

### [Agent Trace Workbench](https://github.com/DanielCuevas1208/agent-trace-workbench)

A local Python workbench for recording, replaying, comparing, and inspecting agent runs. It does not require a hosted trace service.

### [Local-First Job Queue](https://github.com/DanielCuevas1208/local-first-job-queue)

A durable Go and SQLite queue. Follow a job through retries, worker crashes and recovery.

### [Signal Garden](https://github.com/DanielCuevas1208/signal-garden)

An Elixir simulator for distributed systems. It shows delay, partitions, retries, crashes, and eventual convergence with repeatable scenarios.

### [Dot Matrix Deck](https://github.com/DanielCuevas1208/dot-matrix-deck)

A Zig Game Boy emulator workbench. It models the SM83 CPU, memory bus, timers, serial output, and pixel pipeline. Hardware support is incomplete.

### [Cinderstore](https://github.com/DanielCuevas1208/cinderstore)

An embedded Crystal key-value store. It uses a write-ahead log, sorted data files, snapshots, and level-based compaction.

### [Sprout Language](https://github.com/DanielCuevas1208/sprout-lang)

A small Go programming language with an interpreter and a bytecode virtual machine. It supports file modules, imports, exports, and cycle checks.

### [Gatework](https://github.com/DanielCuevas1208/gatework)

A Haskell digital-logic simulator. It reads plain-text netlists and writes VCD waveform files and text reports.

### [Tumble Lab](https://github.com/DanielCuevas1208/tumble-lab)

A Lua rigid-body simulation lab with fixed steps, collision handling, record and replay, and a headless runner. Interactive presentation is planned.

### [Toybox](https://github.com/DanielCuevas1208/toybox)

Twelve experiments I made out of curiosity or boredom, from a dungeon crawler to a tiny SAT solver. I might revisit them someday.

## Current interests

Agent harnesses, model evaluation, LLM fine-tuning, computer-use benchmarks, robotics, embedded systems, CAD, digital fabrication, simulation, computer vision, compilers, language tooling, operating systems, databases, distributed systems, cybersecurity, privacy engineering, networks, protocol design, data science, finance software, scientific computing, graphics, shaders, audio, game development, web design, mobile software, accessibility, information visualization, quantitative systems, and software architecture.

I also plan to build EngineerKit. This tool family will support engineering calculations, CAD review, design memory, and agent-assisted design work.

## Elsewhere

- [Portfolio site](https://danielcuevas1208.github.io)
- [All repositories](https://github.com/DanielCuevas1208?tab=repositories)

<!-- portfolio-agent:start -->
## Showcase projects

- [cinderstore](https://github.com/DanielCuevas1208/cinderstore) `Crystal` - An embeddable key and value store built on a log structured merge tree. It keeps a write ahead log and merges data files in the background.
- [gatework](https://github.com/DanielCuevas1208/gatework) `Haskell` - An event-driven digital logic simulator written in Haskell. A plain-text netlist format describes gates, D flip-flops, and clocks. The simulator runs the circuit and writes standard VCD waveform files. GTKWave and other waveform viewers can open the
- [driftlog](https://github.com/DanielCuevas1208/driftlog) `Gleam` - A Gleam library of conflict-free replicated data types. Two peers edit the same data offline and then merge without conflicts.
- [tumble-lab](https://github.com/DanielCuevas1208/tumble-lab) `Lua` - A 2D rigid-body physics engine written in Lua from first principles. The engine solves circle and polygon collisions with an impulse solver. Interactive sandbox scenes run in the LOVE framework. A deterministic headless mode runs the same engine with
- [shader-sketchbook](https://github.com/DanielCuevas1208/shader-sketchbook) `C++` - A compact graphics playground for learning shader techniques through live examples, small experiments, and visual regression captures.
- [dot-matrix-deck](https://github.com/DanielCuevas1208/dot-matrix-deck) `Zig` - A Game Boy emulator written in Zig. It emulates the SM83 CPU, the memory bus, the timers, and the pixel pipeline. A software renderer shows the screen in an SDL2 window. A headless mode runs public test ROMs so that automated tests can check the emul
- [local-first-job-queue](https://github.com/DanielCuevas1208/local-first-job-queue) `Go` - A small durable background job queue demonstrating leases, retries, idempotency keys, crash recovery, and an inspectable append-only event log.
- [signal-garden](https://github.com/DanielCuevas1208/signal-garden) `Elixir` - An interactive distributed-systems simulator that makes message delay, partitions, retries, and eventual convergence visible and reproducible.
- [agent-trace-workbench](https://github.com/DanielCuevas1208/agent-trace-workbench) `Python` - A local workbench for recording, replaying, comparing, and inspecting tool-using agent runs without sending trace data to a hosted service.
- [sprout-lang](https://github.com/DanielCuevas1208/sprout-lang) `Go` - A small programming language with friendly diagnostics, a documented grammar, and an implementation that can grow from an interpreter into a bytecode virtual machine.
- [engineer-mcp](https://github.com/DanielCuevas1208/engineer-mcp) `TypeScript` - An MCP server that gives coding agents reliable mechanical-engineering calculations, references, material data, and transparent result provenance.

## Supporting projects

- [engineering-design-assistant](https://github.com/DanielCuevas1208/engineering-design-assistant) `Dart` - A focused interface for capturing engineering requirements, checking units and constraints, and handing a structured design brief to EngineerKit tools.
- [tiny-anomaly-lab](https://github.com/DanielCuevas1208/tiny-anomaly-lab) `Python` - An explainable anomaly-detection workbench for small time-series datasets with reproducible experiments and a browser-based report.
- [query-plan-playground](https://github.com/DanielCuevas1208/query-plan-playground) `Java` - A database learning tool that turns query plans into interactive trees and explains common scan, join, sort, and index decisions.
- [web-a11y-regression-guard](https://github.com/DanielCuevas1208/web-a11y-regression-guard) `TypeScript` - A CI-oriented tool that compares accessibility scans between two builds and blocks only newly introduced, evidence-backed regressions.
- [gtfs-accessibility-auditor](https://github.com/DanielCuevas1208/gtfs-accessibility-auditor) `TypeScript` - A production-quality TypeScript CLI that audits public-transit GTFS feeds for wheelchair-accessibility coverage, data quality, and actionable route-level gaps.
<!-- portfolio-agent:end -->
