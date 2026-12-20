# Awesome Rattle

A community guide to [Rattle](https://github.com/anthropics/rattle), Anthropic’s Rust-like systems language for writing programs with machine-checked proofs.

> Rattle is a research preview. The upstream team lists known limitations and advises against production use.

## Getting started

- [Build the compiler](https://github.com/anthropics/rattle/blob/main/rattle/README.md) — Check the x86-64 Linux and AVX2 requirements, bootstrap the toolchain, then verify and run the example that copies standard input.
- [Language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) — Learn how a crate separates implementation, specifications, and proofs.
- [Agent skills](https://github.com/anthropics/rattle/tree/main/skills) — Give a coding assistant the upstream instructions for Rattle and AnTT.

## Verification and examples

- [AnTT](https://github.com/anthropics/rattle/tree/main/antt) — Explore the proof assistant used to express contracts and check proofs.
- [Processor model](https://github.com/anthropics/rattle/tree/main/x86-model) — See how the project models x86 execution and Linux processes.
- [Example programs](https://github.com/anthropics/rattle/tree/main/rattle/tests/programs) — Read small programs alongside their build definitions.

## Community projects

- [Bob](https://github.com/Bndrwe/bob) — A scriptable 3D modeling and path-tracing engine written in Rattle. Start with a sample scene or inspect the geometry checks in the source.
- [ratio](https://github.com/xuckless/ratio) — An experimental async I/O runtime with stackless tasks on work-stealing workers, over a standalone C driver with io_uring, kqueue and IOCP backends. Read the proved task and op lifecycles in `src/lifecycle.rt`, or the driver's language-neutral contract in `sys/CONTRACT.md`.

## Contributing

Open a pull request with a direct link and one sentence explaining what readers can learn or build. For benchmark claims, include the workload, versions, and measurement method.
