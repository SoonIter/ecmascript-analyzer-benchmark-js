# ECMAScript Analyzer Benchmark (npm)

How fast the JavaScript and TypeScript analyzers on npm build the semantic model of real codebases: every scope and binding, every reference resolved to its declaration, and every import linked across files.

## Summary

Median time to analyze a whole codebase. The fastest in each row is bold, and every other time shows how many times it is of the fastest.

| | Files | Yuku | TypeScript | typescript-eslint |
|---|---:|---|---|---|
| [TypeScript compiler](#typescript-compiler) | 77 | **89.3 ms** | 916 ms · 10.3× | 1,001 ms · 11.2× |
| [Excalidraw](#excalidraw) | 618 | **72.7 ms** | 771 ms · 10.6× | 811 ms · 11.1× |
| [three.js](#threejs) | 755 | **38.8 ms** | 549 ms · 14.2× | 441 ms · 11.4× |
| [Vue](#vue) | 473 | **48.4 ms** | 533 ms · 11.0× | 585 ms · 12.1× |
| [Zod](#zod) | 332 | **32.9 ms** | 349 ms · 10.6× | 474 ms · 14.4× |
| [date-fns](#date-fns) | 1,643 | **39.0 ms** | 498 ms · 12.8× | 319 ms · 8.19× |
| [Svelte](#svelte) | 416 | **21.1 ms** | 341 ms · 16.2× | 232 ms · 11.0× |
| [Preact](#preact) | 33 | **1.8 ms** | 35.2 ms · 19.1× | 38.7 ms · 21.0× |

On single files:

| | Files | Yuku | TypeScript | typescript-eslint |
|---|---:|---|---|---|
| [typescript.js](#typescriptjs) | 1 | **69.9 ms** | 710 ms · 10.2× | 937 ms · 13.4× |
| [checker.ts](#checkerts) | 1 | **22.5 ms** | 272 ms · 12.1× | 313 ms · 13.9× |
| [lib.dom.d.ts](#libdomdts) | 1 | **5.7 ms** | 77.3 ms · 13.5× | 128 ms · 22.4× |
| [react.js](#reactjs) | 1 | **0.25 ms** | 5.3 ms · 21.7× | 5.4 ms · 21.8× |

## Projects

### [TypeScript compiler](https://github.com/microsoft/TypeScript/tree/050880ce59e30b356b686bd3144efe24f875ebc8)

77 files · 9.0 MB · TypeScript

![Bar chart of the time each analyzer takes on TypeScript compiler](charts/typescript.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **89.3 ms** | **±0.53%** | **82.2 ms** | **112 ms** | **baseline** |
| TypeScript | 916 ms | ±0.47% | 888 ms | 975 ms | 10.3× slower |
| typescript-eslint | 1,001 ms | ±1.24% | 913 ms | 1,393 ms | 11.2× slower |

### [Excalidraw](https://github.com/excalidraw/excalidraw/tree/1919728724a1b71af73cb7e6d2d1a418a1415b1c)

618 files · 7.6 MB · declarations, JavaScript, TypeScript, TSX

![Bar chart of the time each analyzer takes on Excalidraw](charts/excalidraw.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **72.7 ms** | **±1.45%** | **64.5 ms** | **102 ms** | **baseline** |
| TypeScript | 771 ms | ±0.81% | 735 ms | 896 ms | 10.6× slower |
| typescript-eslint | 811 ms | ±0.84% | 765 ms | 1,041 ms | 11.1× slower |

### [three.js](https://github.com/mrdoob/three.js/tree/157f0885b8428b5ffe8f6f7309b2d6f59faa1497)

755 files · 4.4 MB · JavaScript

![Bar chart of the time each analyzer takes on three.js](charts/three.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **38.8 ms** | **±1.75%** | **30.5 ms** | **59.5 ms** | **baseline** |
| typescript-eslint | 441 ms | ±1.24% | 407 ms | 566 ms | 11.4× slower |
| TypeScript | 549 ms | ±0.74% | 523 ms | 621 ms | 14.2× slower |

### [Vue](https://github.com/vuejs/core/tree/4ab865a848a1da3d10fb674f857e5fff13094644)

473 files · 4.1 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on Vue](charts/vue.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **48.4 ms** | **±0.89%** | **45.7 ms** | **60.1 ms** | **baseline** |
| TypeScript | 533 ms | ±0.95% | 505 ms | 614 ms | 11.0× slower |
| typescript-eslint | 585 ms | ±2.01% | 552 ms | 1,294 ms | 12.1× slower |

### [Zod](https://github.com/colinhacks/zod/tree/004d800c9e3cd4c79930f55aa4ad080225b22efd)

332 files · 2.9 MB · TypeScript

![Bar chart of the time each analyzer takes on Zod](charts/zod.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **32.9 ms** | **±1.19%** | **26.4 ms** | **57.4 ms** | **baseline** |
| TypeScript | 349 ms | ±0.96% | 327 ms | 410 ms | 10.6× slower |
| typescript-eslint | 474 ms | ±1.56% | 445 ms | 656 ms | 14.4× slower |

### [date-fns](https://github.com/date-fns/date-fns/tree/717ce0a807ea4c6b540d015b5c408723175b2838)

1,643 files · 2.8 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on date-fns](charts/date_fns.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **39.0 ms** | **±1.66%** | **29.0 ms** | **80.7 ms** | **baseline** |
| typescript-eslint | 319 ms | ±0.93% | 302 ms | 361 ms | 8.19× slower |
| TypeScript | 498 ms | ±0.48% | 461 ms | 539 ms | 12.8× slower |

### [Svelte](https://github.com/sveltejs/svelte/tree/020242d6bef059df9ae8c13dc8dbff4c9b31e0ff)

416 files · 1.9 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on Svelte](charts/svelte.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **21.1 ms** | **±1.16%** | **16.5 ms** | **37.5 ms** | **baseline** |
| typescript-eslint | 232 ms | ±0.93% | 221 ms | 267 ms | 11.0× slower |
| TypeScript | 341 ms | ±1.09% | 329 ms | 418 ms | 16.2× slower |

### [Preact](https://github.com/preactjs/preact/tree/3fcc391adc243d479ab10b4cf70fa609708c9348)

33 files · 0.3 MB · declarations, JavaScript

![Bar chart of the time each analyzer takes on Preact](charts/preact.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **1.8 ms** | **±0.91%** | **1.5 ms** | **7.4 ms** | **baseline** |
| TypeScript | 35.2 ms | ±0.57% | 33.1 ms | 44.4 ms | 19.1× slower |
| typescript-eslint | 38.7 ms | ±0.92% | 34.9 ms | 60.8 ms | 21.0× slower |

## Single files

### [typescript.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/typescript.js)

1 file · 7.8 MB · JavaScript

![Bar chart of the time each analyzer takes on typescript.js](charts/typescript_js.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **69.9 ms** | **±3.07%** | **52.3 ms** | **212 ms** | **baseline** |
| TypeScript | 710 ms | ±0.63% | 682 ms | 787 ms | 10.2× slower |
| typescript-eslint | 937 ms | ±0.85% | 877 ms | 1,121 ms | 13.4× slower |

### [checker.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/checker.ts)

1 file · 3.0 MB · TypeScript

![Bar chart of the time each analyzer takes on checker.ts](charts/checker.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **22.5 ms** | **±1.83%** | **19.8 ms** | **41.0 ms** | **baseline** |
| TypeScript | 272 ms | ±0.51% | 266 ms | 299 ms | 12.1× slower |
| typescript-eslint | 313 ms | ±1.17% | 291 ms | 473 ms | 13.9× slower |

### [lib.dom.d.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/lib.dom.d.ts)

1 file · 2.2 MB · declarations

![Bar chart of the time each analyzer takes on lib.dom.d.ts](charts/lib_dom.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **5.7 ms** | **±1.41%** | **5.0 ms** | **19.0 ms** | **baseline** |
| TypeScript | 77.3 ms | ±0.71% | 70.9 ms | 95.5 ms | 13.5× slower |
| typescript-eslint | 128 ms | ±1.07% | 120 ms | 153 ms | 22.4× slower |

### [react.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/react.js)

1 file · 0.1 MB · JavaScript

![Bar chart of the time each analyzer takes on react.js](charts/react.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **0.25 ms** | **±0.11%** | **0.23 ms** | **2.3 ms** | **baseline** |
| TypeScript | 5.3 ms | ±0.32% | 4.7 ms | 11.8 ms | 21.7× slower |
| typescript-eslint | 5.4 ms | ±1.09% | 4.8 ms | 12.6 ms | 21.8× slower |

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
