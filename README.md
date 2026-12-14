# ECMAScript Analyzer Benchmark (npm)

How fast the JavaScript and TypeScript analyzers on npm build the semantic model of real codebases: every scope and binding, every reference resolved to its declaration, and every import linked across files.

## Summary

Median time to analyze a whole codebase. The fastest in each row is bold, and every other time shows how many times it is of the fastest.

| | Files | Yuku | TypeScript | typescript-eslint |
|---|---:|---|---|---|
| [TypeScript compiler](#typescript-compiler) | 77 | **86.8 ms** | 626 ms · 7.21× | 954 ms · 11.0× |
| [Excalidraw](#excalidraw) | 618 | **69.6 ms** | 557 ms · 8.00× | 803 ms · 11.5× |
| [three.js](#threejs) | 755 | **38.2 ms** | 396 ms · 10.4× | 409 ms · 10.7× |
| [Vue](#vue) | 473 | **48.4 ms** | 378 ms · 7.80× | 567 ms · 11.7× |
| [Zod](#zod) | 332 | **32.3 ms** | 254 ms · 7.84× | 467 ms · 14.4× |
| [date-fns](#date-fns) | 1,643 | **38.4 ms** | 373 ms · 9.73× | 312 ms · 8.12× |
| [Svelte](#svelte) | 416 | **21.3 ms** | 244 ms · 11.5× | 232 ms · 10.9× |
| [Preact](#preact) | 33 | **1.8 ms** | 23.8 ms · 13.2× | 38.3 ms · 21.2× |

On single files:

| | Files | Yuku | TypeScript | typescript-eslint |
|---|---:|---|---|---|
| [typescript.js](#typescriptjs) | 1 | **67.8 ms** | 568 ms · 8.38× | 939 ms · 13.8× |
| [checker.ts](#checkerts) | 1 | **24.0 ms** | 205 ms · 8.54× | 316 ms · 13.2× |
| [lib.dom.d.ts](#libdomdts) | 1 | **5.6 ms** | 62.7 ms · 11.2× | 132 ms · 23.6× |
| [react.js](#reactjs) | 1 | **0.25 ms** | 4.1 ms · 16.2× | 5.2 ms · 20.5× |

## Projects

### [TypeScript compiler](https://github.com/microsoft/TypeScript/tree/050880ce59e30b356b686bd3144efe24f875ebc8)

77 files · 9.0 MB · TypeScript

![Bar chart of the time each analyzer takes on TypeScript compiler](charts/typescript.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **86.8 ms** | **±0.33%** | **84.0 ms** | **95.1 ms** | **baseline** |
| TypeScript | 626 ms | ±0.45% | 615 ms | 682 ms | 7.21× slower |
| typescript-eslint | 954 ms | ±0.90% | 915 ms | 1,104 ms | 11.0× slower |

### [Excalidraw](https://github.com/excalidraw/excalidraw/tree/1919728724a1b71af73cb7e6d2d1a418a1415b1c)

618 files · 7.6 MB · declarations, JavaScript, TypeScript, TSX

![Bar chart of the time each analyzer takes on Excalidraw](charts/excalidraw.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **69.6 ms** | **±1.26%** | **63.7 ms** | **87.7 ms** | **baseline** |
| TypeScript | 557 ms | ±0.58% | 541 ms | 644 ms | 8.00× slower |
| typescript-eslint | 803 ms | ±0.83% | 763 ms | 922 ms | 11.5× slower |

### [three.js](https://github.com/mrdoob/three.js/tree/157f0885b8428b5ffe8f6f7309b2d6f59faa1497)

755 files · 4.4 MB · JavaScript

![Bar chart of the time each analyzer takes on three.js](charts/three.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **38.2 ms** | **±1.66%** | **29.9 ms** | **53.3 ms** | **baseline** |
| TypeScript | 396 ms | ±0.61% | 379 ms | 505 ms | 10.4× slower |
| typescript-eslint | 409 ms | ±0.44% | 392 ms | 458 ms | 10.7× slower |

### [Vue](https://github.com/vuejs/core/tree/4ab865a848a1da3d10fb674f857e5fff13094644)

473 files · 4.1 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on Vue](charts/vue.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **48.4 ms** | **±0.61%** | **45.0 ms** | **56.6 ms** | **baseline** |
| TypeScript | 378 ms | ±0.45% | 365 ms | 404 ms | 7.80× slower |
| typescript-eslint | 567 ms | ±1.06% | 537 ms | 675 ms | 11.7× slower |

### [Zod](https://github.com/colinhacks/zod/tree/004d800c9e3cd4c79930f55aa4ad080225b22efd)

332 files · 2.9 MB · TypeScript

![Bar chart of the time each analyzer takes on Zod](charts/zod.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **32.3 ms** | **±1.27%** | **25.9 ms** | **45.6 ms** | **baseline** |
| TypeScript | 254 ms | ±0.85% | 244 ms | 321 ms | 7.84× slower |
| typescript-eslint | 467 ms | ±1.04% | 440 ms | 561 ms | 14.4× slower |

### [date-fns](https://github.com/date-fns/date-fns/tree/717ce0a807ea4c6b540d015b5c408723175b2838)

1,643 files · 2.8 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on date-fns](charts/date_fns.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **38.4 ms** | **±1.50%** | **27.5 ms** | **51.2 ms** | **baseline** |
| typescript-eslint | 312 ms | ±0.99% | 301 ms | 350 ms | 8.12× slower |
| TypeScript | 373 ms | ±0.56% | 360 ms | 399 ms | 9.73× slower |

### [Svelte](https://github.com/sveltejs/svelte/tree/020242d6bef059df9ae8c13dc8dbff4c9b31e0ff)

416 files · 1.9 MB · declarations, JavaScript, TypeScript

![Bar chart of the time each analyzer takes on Svelte](charts/svelte.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **21.3 ms** | **±1.33%** | **16.3 ms** | **30.3 ms** | **baseline** |
| typescript-eslint | 232 ms | ±0.98% | 222 ms | 281 ms | 10.9× slower |
| TypeScript | 244 ms | ±0.75% | 234 ms | 286 ms | 11.5× slower |

### [Preact](https://github.com/preactjs/preact/tree/3fcc391adc243d479ab10b4cf70fa609708c9348)

33 files · 0.3 MB · declarations, JavaScript

![Bar chart of the time each analyzer takes on Preact](charts/preact.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **1.8 ms** | **±0.92%** | **1.6 ms** | **8.2 ms** | **baseline** |
| TypeScript | 23.8 ms | ±0.57% | 22.3 ms | 38.0 ms | 13.2× slower |
| typescript-eslint | 38.3 ms | ±0.65% | 34.4 ms | 48.2 ms | 21.2× slower |

## Single files

### [typescript.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/typescript.js)

1 file · 7.8 MB · JavaScript

![Bar chart of the time each analyzer takes on typescript.js](charts/typescript_js.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **67.8 ms** | **±2.43%** | **55.6 ms** | **93.3 ms** | **baseline** |
| TypeScript | 568 ms | ±0.35% | 554 ms | 641 ms | 8.38× slower |
| typescript-eslint | 939 ms | ±0.84% | 879 ms | 1,089 ms | 13.8× slower |

### [checker.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/checker.ts)

1 file · 3.0 MB · TypeScript

![Bar chart of the time each analyzer takes on checker.ts](charts/checker.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **24.0 ms** | **±1.85%** | **19.8 ms** | **37.8 ms** | **baseline** |
| TypeScript | 205 ms | ±0.66% | 195 ms | 222 ms | 8.54× slower |
| typescript-eslint | 316 ms | ±1.01% | 296 ms | 365 ms | 13.2× slower |

### [lib.dom.d.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/lib.dom.d.ts)

1 file · 2.2 MB · declarations

![Bar chart of the time each analyzer takes on lib.dom.d.ts](charts/lib_dom.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **5.6 ms** | **±1.35%** | **4.9 ms** | **14.9 ms** | **baseline** |
| TypeScript | 62.7 ms | ±0.49% | 58.8 ms | 75.6 ms | 11.2× slower |
| typescript-eslint | 132 ms | ±1.04% | 122 ms | 151 ms | 23.6× slower |

### [react.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/react.js)

1 file · 0.1 MB · JavaScript

![Bar chart of the time each analyzer takes on react.js](charts/react.svg)

| Analyzer | Median | RME | Min | Max | Relative |
|----------|--------|-----|-----|-----|----------|
| **Yuku** | **0.25 ms** | **±0.09%** | **0.23 ms** | **12.8 ms** | **baseline** |
| TypeScript | 4.1 ms | ±0.69% | 3.8 ms | 20.3 ms | 16.2× slower |
| typescript-eslint | 5.2 ms | ±0.78% | 4.5 ms | 10.5 ms | 20.5× slower |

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
