# ECMAScript Analyzer Benchmark (npm)

How fast the JavaScript and TypeScript analyzers on npm build the semantic model of real codebases: every scope and binding, every reference resolved to its declaration, and every import linked across files.

## Summary

Median time to analyze a whole codebase. The fastest in each row is bold, and every other time shows how many times it is of the fastest.

| | Files | Yuku | TypeScript | typescript-eslint |
|---|---:|---|---|---|
| [TypeScript compiler](#typescript-compiler) | 77 | **104 ms** | 927 ms · 8.88× | 982 ms · 9.41× |
| [Excalidraw](#excalidraw) | 618 | **75.1 ms** | 784 ms · 10.5× | 863 ms · 11.5× |
| [three.js](#threejs) | 755 | **38.5 ms** | 538 ms · 14.0× | 427 ms · 11.1× |
| [Vue](#vue) | 473 | **48.3 ms** | 514 ms · 10.6× | 581 ms · 12.0× |
| [Zod](#zod) | 332 | **33.1 ms** | 345 ms · 10.4× | 500 ms · 15.1× |
| [date-fns](#date-fns) | 1,643 | **43.4 ms** | 496 ms · 11.4× | 321 ms · 7.39× |
| [Svelte](#svelte) | 416 | **21.8 ms** | 338 ms · 15.5× | 240 ms · 11.0× |
| [Preact](#preact) | 33 | **1.8 ms** | 35.9 ms · 20.2× | 39.1 ms · 22.0× |

On single files:

| | Files | Yuku | TypeScript | typescript-eslint |
|---|---:|---|---|---|
| [typescript.js](#typescriptjs) | 1 | **67.3 ms** | 720 ms · 10.7× | 955 ms · 14.2× |
| [checker.ts](#checkerts) | 1 | **22.1 ms** | 280 ms · 12.7× | 317 ms · 14.4× |
| [lib.dom.d.ts](#libdomdts) | 1 | **5.7 ms** | 79.7 ms · 13.9× | 138 ms · 24.1× |
| [react.js](#reactjs) | 1 | **0.25 ms** | 5.5 ms · 21.7× | 5.2 ms · 20.6× |

## Projects

### [TypeScript compiler](https://github.com/microsoft/TypeScript/tree/050880ce59e30b356b686bd3144efe24f875ebc8)

77 files · 9.0 MB · TypeScript

![Bar chart of the time each analyzer takes on TypeScript compiler](charts/typescript.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **104 ms** | **±4.29%** | **85.4 ms** | **481 ms** | **baseline** |
| TypeScript | 927 ms | ±0.88% | 893 ms | 2,065 ms | 8.88× slower |
| typescript-eslint | 982 ms | ±1.37% | 920 ms | 1,290 ms | 9.41× slower |

### [Excalidraw](https://github.com/excalidraw/excalidraw/tree/1919728724a1b71af73cb7e6d2d1a418a1415b1c)

618 files · 7.6 MB · declarations, JavaScript, TypeScript, TSX

![Bar chart of the time each analyzer takes on Excalidraw](charts/excalidraw.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **75.1 ms** | **±1.97%** | **65.3 ms** | **247 ms** | **baseline** |
| TypeScript | 784 ms | ±1.56% | 726 ms | 1,067 ms | 10.5× slower |
| typescript-eslint | 863 ms | ±3.71% | 788 ms | 1,541 ms | 11.5× slower |

### [three.js](https://github.com/mrdoob/three.js/tree/157f0885b8428b5ffe8f6f7309b2d6f59faa1497)

755 files · 4.4 MB · JavaScript

![Bar chart of the time each analyzer takes on three.js](charts/three.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **38.5 ms** | **±1.63%** | **30.9 ms** | **64.4 ms** | **baseline** |
| typescript-eslint | 427 ms | ±1.21% | 407 ms | 590 ms | 11.1× slower |
| TypeScript | 538 ms | ±0.97% | 518 ms | 737 ms | 14.0× slower |

### [Vue](https://github.com/vuejs/core/tree/4ab865a848a1da3d10fb674f857e5fff13094644)

473 files · 4.1 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on Vue](charts/vue.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **48.3 ms** | **±1.01%** | **45.0 ms** | **67.2 ms** | **baseline** |
| TypeScript | 514 ms | ±0.55% | 492 ms | 571 ms | 10.6× slower |
| typescript-eslint | 581 ms | ±0.76% | 548 ms | 732 ms | 12.0× slower |

### [Zod](https://github.com/colinhacks/zod/tree/004d800c9e3cd4c79930f55aa4ad080225b22efd)

332 files · 2.9 MB · TypeScript

![Bar chart of the time each analyzer takes on Zod](charts/zod.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **33.1 ms** | **±1.31%** | **26.6 ms** | **52.3 ms** | **baseline** |
| TypeScript | 345 ms | ±0.82% | 331 ms | 675 ms | 10.4× slower |
| typescript-eslint | 500 ms | ±4.48% | 458 ms | 1,203 ms | 15.1× slower |

### [date-fns](https://github.com/date-fns/date-fns/tree/717ce0a807ea4c6b540d015b5c408723175b2838)

1,643 files · 2.8 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on date-fns](charts/date_fns.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **43.4 ms** | **±1.97%** | **29.5 ms** | **76.8 ms** | **baseline** |
| typescript-eslint | 321 ms | ±1.09% | 307 ms | 554 ms | 7.39× slower |
| TypeScript | 496 ms | ±2.02% | 467 ms | 712 ms | 11.4× slower |

### [Svelte](https://github.com/sveltejs/svelte/tree/020242d6bef059df9ae8c13dc8dbff4c9b31e0ff)

416 files · 1.9 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on Svelte](charts/svelte.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **21.8 ms** | **±1.38%** | **16.8 ms** | **34.0 ms** | **baseline** |
| typescript-eslint | 240 ms | ±1.09% | 226 ms | 285 ms | 11.0× slower |
| TypeScript | 338 ms | ±1.10% | 325 ms | 441 ms | 15.5× slower |

### [Preact](https://github.com/preactjs/preact/tree/3fcc391adc243d479ab10b4cf70fa609708c9348)

33 files · 0.3 MB · declarations, JavaScript

![Bar chart of the time each analyzer takes on Preact](charts/preact.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **1.8 ms** | **±0.31%** | **1.6 ms** | **9.9 ms** | **baseline** |
| TypeScript | 35.9 ms | ±0.88% | 33.1 ms | 63.1 ms | 20.2× slower |
| typescript-eslint | 39.1 ms | ±0.73% | 35.6 ms | 70.7 ms | 22.0× slower |

## Single files

### [typescript.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/typescript.js)

1 file · 7.8 MB · JavaScript

![Bar chart of the time each analyzer takes on typescript.js](charts/typescript_js.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **67.3 ms** | **±3.37%** | **52.4 ms** | **115 ms** | **baseline** |
| TypeScript | 720 ms | ±0.59% | 699 ms | 809 ms | 10.7× slower |
| typescript-eslint | 955 ms | ±1.19% | 903 ms | 1,267 ms | 14.2× slower |

### [checker.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/checker.ts)

1 file · 3.0 MB · TypeScript

![Bar chart of the time each analyzer takes on checker.ts](charts/checker.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **22.1 ms** | **±1.79%** | **20.5 ms** | **50.9 ms** | **baseline** |
| TypeScript | 280 ms | ±0.67% | 273 ms | 323 ms | 12.7× slower |
| typescript-eslint | 317 ms | ±1.53% | 300 ms | 464 ms | 14.4× slower |

### [lib.dom.d.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/lib.dom.d.ts)

1 file · 2.2 MB · declarations

![Bar chart of the time each analyzer takes on lib.dom.d.ts](charts/lib_dom.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **5.7 ms** | **±1.45%** | **5.0 ms** | **18.6 ms** | **baseline** |
| TypeScript | 79.7 ms | ±1.35% | 73.2 ms | 112 ms | 13.9× slower |
| typescript-eslint | 138 ms | ±1.70% | 124 ms | 185 ms | 24.1× slower |

### [react.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/react.js)

1 file · 0.1 MB · JavaScript

![Bar chart of the time each analyzer takes on react.js](charts/react.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **0.25 ms** | **±0.15%** | **0.24 ms** | **2.6 ms** | **baseline** |
| typescript-eslint | 5.2 ms | ±1.05% | 5.0 ms | 16.5 ms | 20.6× slower |
| TypeScript | 5.5 ms | ±0.26% | 4.9 ms | 9.8 ms | 21.7× slower |

## Analyzers

| Analyzer | Packages | What it is |
|----------|----------|------------|
| [Yuku](https://github.com/yuku-toolchain/yuku) | `Yuku Analyzer` | Computed natively in Zig, in the same pass as the parse. |
| [TypeScript](https://github.com/microsoft/typescript-go) | `typescript@7` | The TypeScript compiler, written in Go, through its API. |
| [typescript-eslint](https://github.com/typescript-eslint/typescript-eslint/tree/main/packages/scope-manager) | `@typescript-eslint/typescript-estree` + `@typescript-eslint/scope-manager` | The parser and scope analysis behind typescript-eslint, linked across files by the benchmark. |

## Methodology

### The work

Every analyzer does the same job on a whole codebase, the job an editor, linter, or bundler needs done:

1. Parse every file into an AST of JavaScript objects.
2. Bind its scopes and declarations, with TypeScript's declaration merging and its separate value, type, and namespace spaces.
3. Resolve every reference to its declaration.
4. Follow every import and re-export across files to the declaration it names.

### Codebases

Each project is its source directories at a pinned commit, the files its own `tsconfig` covers. The single files are the [parser benchmark files](https://github.com/yuku-toolchain/parser-benchmark-files).

### Measurement

Every analyzer × codebase runs in its own freshly spawned Node.js process, so JIT state and garbage from one never affect another. Timing uses [Tinybench](https://github.com/tinylibs/tinybench), with warmup iterations followed by timed iterations, in 3 independent runs per analyzer. The reported median is the median across those runs, which is robust to GC pauses and scheduling blips. RME is the relative margin of error (99% confidence) within a run.

## System

| Property | Value |
|----------|-------|
| OS | macOS 25.6.0 (arm64) |
| CPU | Apple M5 Max |
| Cores | 18 |
| Memory | 64 GB |
| Runtime | Node.js v24.20.0 |

## Run the benchmarks

Requires [Node.js](https://nodejs.org/) 24 and [Bun](https://bun.sh/).

```bash
git clone https://github.com/yuku-toolchain/ecmascript-analyzer-benchmark-js.git
cd ecmascript-analyzer-benchmark-js
bun install
bun load-files
bun bench
```

`bun load-files` downloads the benchmark files and the pinned projects. `bun bench` measures every codebase on Node.js, saves the results to `result/`, and regenerates this README. Measure some codebases only by naming them, as in `node scripts/bench.ts vue zod`.

| Variable | Default | Meaning |
|----------|---------|---------|
| `BENCH_TIME` | 10000 | Timed duration per run, in ms |
| `BENCH_WARMUP` | 2000 | Warmup duration per run, in ms |
| `BENCH_RUNS` | 3 | Independent runs per analyzer |

For the most stable numbers, run on AC power with nothing else running.
