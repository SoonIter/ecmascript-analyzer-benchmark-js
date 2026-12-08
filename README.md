# ECMAScript Analyzer Benchmark (npm)

How fast the JavaScript and TypeScript analyzers on npm build the semantic model of real codebases: every scope and binding, every reference resolved to its declaration, and every import linked across files.

## Summary

Median time to analyze a whole codebase. The fastest in each row is bold, and every other time shows how many times it is of the fastest.

| | Files | Yuku | TypeScript | typescript-eslint |
|---|---:|---|---|---|
| [TypeScript compiler](#typescript-compiler) | 77 | **89.2 ms** | 643 ms · 7.21× | 997 ms · 11.2× |
| [Excalidraw](#excalidraw) | 618 | **72.3 ms** | 569 ms · 7.88× | 840 ms · 11.6× |
| [three.js](#threejs) | 755 | **39.2 ms** | 406 ms · 10.4× | 418 ms · 10.7× |
| [Vue](#vue) | 473 | **48.3 ms** | 384 ms · 7.94× | 593 ms · 12.3× |
| [Zod](#zod) | 332 | **33.1 ms** | 273 ms · 8.26× | 493 ms · 14.9× |
| [date-fns](#date-fns) | 1,643 | **39.7 ms** | 380 ms · 9.57× | 329 ms · 8.27× |
| [Svelte](#svelte) | 416 | **22.1 ms** | 247 ms · 11.2× | 245 ms · 11.1× |
| [Preact](#preact) | 33 | **1.9 ms** | 25.2 ms · 13.2× | 41.2 ms · 21.6× |

On single files:

| | Files | Yuku | TypeScript | typescript-eslint |
|---|---:|---|---|---|
| [typescript.js](#typescriptjs) | 1 | **72.4 ms** | 605 ms · 8.36× | 1,016 ms · 14.0× |
| [checker.ts](#checkerts) | 1 | **23.5 ms** | 216 ms · 9.20× | 321 ms · 13.7× |
| [lib.dom.d.ts](#libdomdts) | 1 | **5.8 ms** | 65.3 ms · 11.3× | 134 ms · 23.2× |
| [react.js](#reactjs) | 1 | **0.25 ms** | 4.1 ms · 16.5× | 5.2 ms · 20.9× |

## Projects

### [TypeScript compiler](https://github.com/microsoft/TypeScript/tree/050880ce59e30b356b686bd3144efe24f875ebc8)

77 files · 9.0 MB · TypeScript

![Bar chart of the time each analyzer takes on TypeScript compiler](charts/typescript.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **89.2 ms** | **±0.27%** | **84.4 ms** | **134 ms** | **baseline** |
| TypeScript | 643 ms | ±0.42% | 630 ms | 1,230 ms | 7.21× slower |
| typescript-eslint | 997 ms | ±2.42% | 945 ms | 1,637 ms | 11.2× slower |

### [Excalidraw](https://github.com/excalidraw/excalidraw/tree/1919728724a1b71af73cb7e6d2d1a418a1415b1c)

618 files · 7.6 MB · declarations, JavaScript, TypeScript, TSX

![Bar chart of the time each analyzer takes on Excalidraw](charts/excalidraw.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **72.3 ms** | **±1.27%** | **65.8 ms** | **116 ms** | **baseline** |
| TypeScript | 569 ms | ±1.71% | 552 ms | 1,309 ms | 7.88× slower |
| typescript-eslint | 840 ms | ±2.20% | 791 ms | 1,454 ms | 11.6× slower |

### [three.js](https://github.com/mrdoob/three.js/tree/157f0885b8428b5ffe8f6f7309b2d6f59faa1497)

755 files · 4.4 MB · JavaScript

![Bar chart of the time each analyzer takes on three.js](charts/three.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **39.2 ms** | **±1.70%** | **31.2 ms** | **57.6 ms** | **baseline** |
| TypeScript | 406 ms | ±5.91% | 381 ms | 1,031 ms | 10.4× slower |
| typescript-eslint | 418 ms | ±3.05% | 404 ms | 708 ms | 10.7× slower |

### [Vue](https://github.com/vuejs/core/tree/4ab865a848a1da3d10fb674f857e5fff13094644)

473 files · 4.1 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on Vue](charts/vue.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **48.3 ms** | **±0.95%** | **45.9 ms** | **81.4 ms** | **baseline** |
| TypeScript | 384 ms | ±5.49% | 368 ms | 917 ms | 7.94× slower |
| typescript-eslint | 593 ms | ±1.81% | 549 ms | 943 ms | 12.3× slower |

### [Zod](https://github.com/colinhacks/zod/tree/004d800c9e3cd4c79930f55aa4ad080225b22efd)

332 files · 2.9 MB · TypeScript

![Bar chart of the time each analyzer takes on Zod](charts/zod.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **33.1 ms** | **±1.57%** | **26.7 ms** | **64.8 ms** | **baseline** |
| TypeScript | 273 ms | ±4.95% | 250 ms | 573 ms | 8.26× slower |
| typescript-eslint | 493 ms | ±1.83% | 459 ms | 833 ms | 14.9× slower |

### [date-fns](https://github.com/date-fns/date-fns/tree/717ce0a807ea4c6b540d015b5c408723175b2838)

1,643 files · 2.8 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on date-fns](charts/date_fns.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **39.7 ms** | **±1.60%** | **29.5 ms** | **62.2 ms** | **baseline** |
| typescript-eslint | 329 ms | ±1.31% | 313 ms | 549 ms | 8.27× slower |
| TypeScript | 380 ms | ±1.46% | 357 ms | 1,139 ms | 9.57× slower |

### [Svelte](https://github.com/sveltejs/svelte/tree/020242d6bef059df9ae8c13dc8dbff4c9b31e0ff)

416 files · 1.9 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on Svelte](charts/svelte.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **22.1 ms** | **±1.35%** | **17.1 ms** | **41.2 ms** | **baseline** |
| typescript-eslint | 245 ms | ±1.63% | 230 ms | 432 ms | 11.1× slower |
| TypeScript | 247 ms | ±0.62% | 236 ms | 629 ms | 11.2× slower |

### [Preact](https://github.com/preactjs/preact/tree/3fcc391adc243d479ab10b4cf70fa609708c9348)

33 files · 0.3 MB · declarations, JavaScript

![Bar chart of the time each analyzer takes on Preact](charts/preact.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **1.9 ms** | **±0.85%** | **1.6 ms** | **9.6 ms** | **baseline** |
| TypeScript | 25.2 ms | ±0.83% | 23.2 ms | 67.9 ms | 13.2× slower |
| typescript-eslint | 41.2 ms | ±1.17% | 36.3 ms | 80.7 ms | 21.6× slower |

## Single files

### [typescript.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/typescript.js)

1 file · 7.8 MB · JavaScript

![Bar chart of the time each analyzer takes on typescript.js](charts/typescript_js.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **72.4 ms** | **±2.48%** | **56.6 ms** | **108 ms** | **baseline** |
| TypeScript | 605 ms | ±2.45% | 583 ms | 923 ms | 8.36× slower |
| typescript-eslint | 1,016 ms | ±2.81% | 935 ms | 1,692 ms | 14.0× slower |

### [checker.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/checker.ts)

1 file · 3.0 MB · TypeScript

![Bar chart of the time each analyzer takes on checker.ts](charts/checker.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **23.5 ms** | **±1.94%** | **19.4 ms** | **64.1 ms** | **baseline** |
| TypeScript | 216 ms | ±0.76% | 205 ms | 363 ms | 9.20× slower |
| typescript-eslint | 321 ms | ±1.02% | 303 ms | 528 ms | 13.7× slower |

### [lib.dom.d.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/lib.dom.d.ts)

1 file · 2.2 MB · declarations

![Bar chart of the time each analyzer takes on lib.dom.d.ts](charts/lib_dom.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **5.8 ms** | **±1.43%** | **5.1 ms** | **20.7 ms** | **baseline** |
| TypeScript | 65.3 ms | ±0.54% | 61.7 ms | 108 ms | 11.3× slower |
| typescript-eslint | 134 ms | ±0.88% | 126 ms | 149 ms | 23.2× slower |

### [react.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/react.js)

1 file · 0.1 MB · JavaScript

![Bar chart of the time each analyzer takes on react.js](charts/react.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **0.25 ms** | **±0.07%** | **0.23 ms** | **0.99 ms** | **baseline** |
| TypeScript | 4.1 ms | ±0.70% | 3.8 ms | 22.5 ms | 16.5× slower |
| typescript-eslint | 5.2 ms | ±1.06% | 4.9 ms | 16.1 ms | 20.9× slower |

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
