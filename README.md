# JavaScript/TypeScript Formatter Benchmark

This is a fork of [oxc-project/bench-formatter](https://github.com/oxc-project/bench-formatter)
with [tsv](https://github.com/fuzdev/tsv) added.
Comparing execution time and memory usage of **Prettier**, **Biome**, **Oxfmt**, and **Bun**'s formatter with **tsv** and **rsvelte-fmt**.

> **About this fork.** It adds [tsv](https://tsv.fuz.dev) — a native-Rust formatter for the JS/TS family, CSS, and Svelte — and two more formatters to face it, Bun's built-in `bun fmt` and rsvelte-fmt, plus three scenarios and a set of guards against silently unfair comparisons. Upstream's own scenarios gain those guards and `bench-large-single-file` the tsv rows, and are otherwise changed little; [CLAUDE.md](CLAUDE.md) lists every deviation and the full methodology.
>
> - **tsv has no JSX/TSX parser**, so it runs only on JSX-free corpora: `bench-large-single-file` (`parser.ts`) and the fork-added `bench-ts-only` (Outline's non-JSX JS/TS files, every formatter scoped to that same set) and `bench-svelte`, plus the tsv-only `bench-tsv-delivery`.
> - **`bench-svelte`** puts tsv against [rsvelte-fmt](https://github.com/baseballyama/rsvelte) (`@rsvelte/fmt`) and Bun's formatter on a third-party `.svelte` corpus (Bun's, like `tsv`, is a native executable with no launcher in front); rsvelte-fmt's time includes the oxfmt it launches for non-`.svelte` files, which walks the corpus and finds none. That launch and its Node launcher are fixed cost, and about half of rsvelte-fmt's row at this corpus size: on a one-file directory it takes ~85 ms, where `tsv-npm` takes ~33 ms and `tsv` ~2 ms. So the ratios here move with the size of the corpus as much as with the formatters, and `tsv-npm`, which pays a launch of its own, is the row to read against it. rsvelte-fmt 0.7.x aborts (SIGABRT) when its check output and stderr share one pipe — its Node-run oxfmt leg leaves that pipe non-blocking and a full write panics — so preflight merges each check's output into a file rather than a pipe; the timed runs were never exposed. Should a run still abort, it publishes as-is, abort line included.
> - **`bench-tsv-delivery`** asks a different question — what each way of _installing_ tsv costs — so only tsv's own rows appear in it.
> - **Reading the numbers:** they measure the whole CLI — process spawn, I/O, and each tool's own multi-file parallelism — not the engine, so the ratios move with the core count of the machine named under [Versions](#versions).

## Formatters

- [Prettier](https://prettier.io/)
- [Prettier](https://prettier.io/) + @prettier/plugin-oxc
- [Biome](https://biomejs.dev/) Formatter
- [Oxfmt](https://oxc.rs)
- [rsvelte-fmt](https://github.com/baseballyama/rsvelte) (`@rsvelte/fmt`, Svelte scenario only)
- [Bun](https://bun.sh/)'s built-in formatter (`bun fmt`, the `bun-fmt` row; new in Bun 1.4.4), in the three scenarios where tsv faces other formatters, configured from the same Prettier config as the Prettier row and run as the pinned `bun` devDependency's binary, with no Node in front
- [tsv](https://tsv.fuz.dev/), as up to five rows — one per way of running it:

| Row                            | What is timed                                                                                                                                                  | Scenarios                 |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| `tsv`                          | the native binary, run directly                                                                                                                                | every tsv scenario        |
| `tsv-npm`                      | the same binary, started the way an npm install starts it (`npx tsv`, a `package.json` script): `@fuzdev/tsv`'s `tsv` bin, a Node script that execs the binary | every tsv scenario        |
| `tsv-wasm`                     | the same CLI contract, mirrored in JS over a WASM engine in Node (`@fuzdev/tsv-wasm`) — the package for platforms with no prebuilt binary                      | `bench-tsv-delivery` only |
| `tsv-npm-bun` / `tsv-wasm-bun` | `tsv-npm` and `tsv-wasm` on Bun instead of Node (`bunx --bun tsv`)                                                                                             | `bench-tsv-delivery` only |

`tsv` and `tsv-npm` do identical formatting work in the same binary. The only
difference is the launch in front of `tsv-npm`, a fixed ~25 ms whatever the
corpus — most of a single-file run, a shrinking share of a multi-file one. Timed
layer by layer on this machine, that is ~20 ms of Node starting, ~2 ms of the
dispatcher resolving the binary and replacing its own process with it
(`process.execve`, Node 26.1+ and Bun), and ~3 ms of pnpm's `.bin/` shell shim;
the binary's own start is under 1 ms.

**Read `tsv-npm` against the other formatters.** They are all timed through
their npm bins, which start Node first too (Biome's and rsvelte-fmt's then run
a native binary, as `tsv-npm` does), so it is the like-for-like row.
The exception is `bun-fmt`: `bun fmt` runs as the Bun binary itself, with no
Node in front of it, so `tsv` is its counterpart.
`tsv` is the engine's own cost, and the fixed baseline the memory ratios are
taken against. `tsv-npm`'s memory row is mostly its Node launcher (~50 MB), not tsv —
see the memory note under [Benchmark Details](#benchmark-details).

## Run

```bash
# One-time setup (dependencies + test corpora) — the only step that uses the network
pnpm run setup   # ./init.sh

# Run all benchmarks
pnpm run bench

# Or only check that every formatter still accepts every corpus (nothing timed)
pnpm run preflight

# Or one scenario at a time
node ./bench-large-single-file/bench.mjs
node ./bench-js-no-embedded/bench.mjs
node ./bench-mixed-embedded/bench.mjs
node ./bench-full-features/bench.mjs
node ./bench-ts-only/bench.mjs
node ./bench-svelte/bench.mjs
node ./bench-tsv-delivery/bench.mjs
```

Offline, run `node bench-all.mjs` (or `node bench-all-and-update-readme.mjs`)
instead of `pnpm run …`: when the installed pnpm doesn't match the
`packageManager` pin, pnpm tries to fetch the pinned version on every invocation
and stalls for a minute before the script starts.

`pnpm run update-readme` runs everything and publishes it twice: the console
output into [Results](#results) below, and the same run as data in
[`results.json`](results.json) — one record per scenario (the corpus revision it
ran on, timings from hyperfine's own export rather than scraped text, the memory
and preflight rows), when and from which harness commit it ran, the versions and
machine, and `node_startup`, a bare `node -e ""` timed the same way (the launch
floor every npm-bin row pays).

## Notes

- Each formatter runs on the exact same codebase state (git reset between runs)
- Times include both parsing and formatting of all matched files
- Memory measurements track peak resident set size (RSS) during execution
- I intended to bench checker.ts, but it appears to be running for a very long time or stuck with 100% CPU.

## Benchmark Details

- **Test Data**:
  - TypeScript compiler's [parser.ts](https://github.com/microsoft/TypeScript/blob/v5.9.2/src/compiler/parser.ts) (~13.7K lines, single large file)
  - [Outline](https://github.com/outline/outline) repository (JS/JSX/TS/TSX only)
  - [Storybook](https://github.com/storybookjs/storybook) repository (mixed with embedded languages)
  - [Continue](https://github.com/continuedev/continue) repository (full features: sort imports + Tailwind CSS)
  - [Outline](https://github.com/outline/outline) again, scoped to its non-JSX subset — the set every formatter including tsv supports (fork-added)
  - `.svelte` files from seven third-party sources (layerchart, svelte-ux, flowbite-svelte's `src/lib`, layercake, svelte.dev, svelte-maplibre, and a handful from SvelteKit), read from [fuzdev/corpora](https://github.com/fuzdev/corpora) at a pinned commit (fork-added)
  - `parser.ts` again for the tsv delivery comparison — one file, so every row is single-threaded (fork-added)
- **Methodology**:
  - Multiple warmup runs before measurement
  - Multiple benchmark runs for statistical accuracy
  - Git reset before each run to ensure identical starting conditions
  - Memory usage measured using GNU time (peak RSS)
  - Local binaries via `./node_modules/.bin/`
- **Methodology added by this fork**:
  - tsv is the native binary inside `@fuzdev/tsv`'s platform package (or `TSV_BIN`, for a local build), not a `.bin/` entry. That binary is profile-guided, as released; a plain local build formats slower than it. `tsv-npm` and `tsv-wasm` run through bin shims the harness copies from pnpm's own — both packages claim the `tsv` bin name and pnpm links only one — so they pay the same ~3 ms shell shim as every other `.bin/` row. That levels `tsv-npm` with the other npm-bin rows; it is a tenth of the gap between `tsv-npm` and `tsv`, not the explanation for it
  - tsv is non-configurable (width 100, tabs, single quotes, no trailing commas), so every formatter compared against it is pinned to that style: equal break decisions and equal output volume, at the cost of taking each tool off its defaults
  - `bun-fmt` is held to the style and scope it is given: its command names the Prettier row's config and ignore file and passes flags that stop a `bunfig.toml`, an `.editorconfig`, or a `fmt` script in the corpus or its parents from changing what it does (CLAUDE.md lists each one and why)
  - Every scenario runs a preflight check first and aborts rather than time an unequal comparison: if any formatter rejects a file, if the file counts the formatters report differ, if one has nothing to change (a mis-scoped tool that formats nothing would post an unbeatable time), or if a formatter's check crashes or can't be read at all. Upstream instead passes hyperfine `--ignore-failure`, which times a formatter that errored on part of the corpus as though it had done the work; no scenario here does. A self-test (`pnpm run preflight-selftest`, also run before the suite) verifies preflight can still read each formatter's output, so an upgrade can't silently turn the guard into a no-op
  - Where one formatter rejects files another formats, they are removed for all of them before each run, and the scenario says so in its header: on Storybook, two test fixtures named `.cjs` and written as ES modules (Oxfmt refuses them); on Continue, three declaration files (one both tools reject, two that Prettier's sort-imports plugin refuses). The preflight line under that header, "all formatters accept the whole corpus; nothing excluded", describes the corpus after the removal. In `bench-js-no-embedded` Oxfmt's ignore patterns are tightened to the JS/TS/JSX/TSX set the other three are scoped to — upstream's also took `.mjs`
  - `pnpm run preflight` runs those checks alone, in a few minutes: the thing to run after upgrading a formatter or moving a corpus pin, which are the only two things that change what a formatter accepts
  - hyperfine runs the formatters in the order listed, never interleaved, so on a machine that throttles, later rows run warmer. The tsv scenarios idle 10 s before each formatter to narrow that drift; tsv runs last in them, so what remains biases against it
  - Peak RSS is the largest single process in a command's tree, not the sum, so a Node launcher and the native binary it spawns are never added together: Biome's and rsvelte-fmt's rows are their binary without the ~45 MB launcher, and tsv-npm's row is the larger of its Node launcher's peak and tsv's own, since the launcher execs into the binary and a process's peak survives the exec (in practice the launcher's ~50 MB until tsv outgrows it). The single-process rows — Prettier, Oxfmt, `bun-fmt`, `tsv`, and the WASM rows — are whole
  - Memory ratios are taken against a fixed baseline per scenario (tsv where it runs, oxfmt elsewhere), not that run's smallest, so the column stays comparable across regenerations; a ratio below 1 means less than the baseline
  - A memory run that dies from a signal is never averaged in: the scenario aborts on one, as its timed runs do
  - The per-run reset of a git-backed corpus checks every tracked file against the commit by content, not by git's cached stat data: a file rewritten in place at the same size while a reset is under way can leave that data calling it clean, and a plain `git reset --hard` then never restores it
  - One run at a time per checkout: a run holds a lock on it and a second one refuses to start, as does one started beside a hyperfine an earlier run left behind (Linux; elsewhere the run warns that it is unguarded)
  - Each scenario prints the corpus commit (or the file's content hash) it ran against — in the block below and in `results.json` — and the cloned corpora are pinned to fixed commits (`shared/corpus-pins.mjs`), so a rerun formats the same bytes

## Versions

- **Prettier**: 3.10.2
- **@prettier/plugin-oxc**: 0.2.4
- **Biome**: 2.6.10
- **Oxfmt**: 0.81.0
- **rsvelte-fmt**: 0.7.27
- **tsv**: 0.10.0 (@fuzdev/tsv-linux-x64-gnu)
- **tsv-wasm**: 0.10.0
- **Node**: 26.13.0
- **Bun**: 1.4.5

_Measured on: AMD Ryzen 5 PRO 7530U with Radeon Graphics · 12 threads · linux x86_64 — the ratios below depend on the core count._

## Results

<!-- BENCHMARK_RESULTS_START -->

```
=========================================
Benchmarking Large Single File
=========================================

Target: TypeScript compiler parser.ts (~540KB)
Corpus: 539588 bytes, sha256:dcddb577aa14
- 3 warmup runs, 20 benchmark runs, 10s settle before each formatter
- Copy original before each run


Preflight (per-formatter parse check):
  prettier: clean (1 would change)
  prettier+oxc-parser: clean (1 would change)
  biome: clean (1 file, 1 would change)
  oxfmt: clean (1 file, 1 would change)
  bun-fmt: clean (1 file, 1 would change)
  tsv-npm: clean (1 file, 1 would change)
  tsv: clean (1 file, 1 would change)
  → all formatters accept the whole corpus; nothing excluded
Benchmark 1: prettier
  Time (mean ± σ):     694.4 ms ±   6.2 ms    [User: 1325.1 ms, System: 128.6 ms]
  Range (min … max):   682.9 ms … 708.0 ms    20 runs

Benchmark 2: prettier+oxc-parser
  Time (mean ± σ):     496.4 ms ±   4.6 ms    [User: 740.1 ms, System: 93.3 ms]
  Range (min … max):   489.1 ms … 505.6 ms    20 runs

Benchmark 3: biome
  Time (mean ± σ):      85.1 ms ±   1.6 ms    [User: 56.2 ms, System: 36.9 ms]
  Range (min … max):    82.7 ms …  89.0 ms    20 runs

Benchmark 4: oxfmt
  Time (mean ± σ):      58.2 ms ±   1.3 ms    [User: 39.2 ms, System: 47.7 ms]
  Range (min … max):    54.6 ms …  60.0 ms    20 runs

Benchmark 5: bun-fmt
  Time (mean ± σ):      15.3 ms ±   0.3 ms    [User: 8.0 ms, System: 7.2 ms]
  Range (min … max):    14.8 ms …  16.0 ms    20 runs

Benchmark 6: tsv-npm
  Time (mean ± σ):      38.3 ms ±   0.8 ms    [User: 25.3 ms, System: 15.2 ms]
  Range (min … max):    37.1 ms …  39.5 ms    20 runs

Benchmark 7: tsv
  Time (mean ± σ):      13.7 ms ±   0.3 ms    [User: 8.0 ms, System: 5.7 ms]
  Range (min … max):    13.1 ms …  14.3 ms    20 runs

Summary
  tsv ran
    1.12 ± 0.03 times faster than bun-fmt
    2.80 ± 0.08 times faster than tsv-npm
    4.25 ± 0.14 times faster than oxfmt
    6.22 ± 0.19 times faster than biome
   36.29 ± 0.90 times faster than prettier+oxc-parser
   50.76 ± 1.26 times faster than prettier

Memory Usage:
  prettier: 238.3 MB (min: 230.6 MB, max: 256.2 MB, 18.85 ± 0.54 times more than tsv)
  prettier+oxc-parser: 179.4 MB (min: 178.1 MB, max: 180.4 MB, 14.19 ± 0.20 times more than tsv)
  biome: 102.7 MB (min: 100.6 MB, max: 105.6 MB, 8.12 ± 0.16 times more than tsv)
  oxfmt: 106.4 MB (min: 106.2 MB, max: 106.6 MB, 8.42 ± 0.11 times more than tsv)
  bun-fmt: 25.2 MB (min: 24.9 MB, max: 25.4 MB, 1.99 ± 0.03 times more than tsv)
  tsv-npm: 48.2 MB (min: 47.9 MB, max: 48.3 MB, 3.81 ± 0.05 times more than tsv)
  tsv: 12.6 MB (min: 12.3 MB, max: 12.9 MB)

Large single file benchmark complete!


=========================================
Benchmarking JS/TS (no embedded)
=========================================

Target: Outline repository (js/ts/tsx only)
Corpus: 8cf997c 2026-07-14
- 3 warmup runs, 10 benchmark runs
- Git reset before each run


Preflight (per-formatter parse check):
  prettier: clean (2224 would change)
  prettier+oxc-parser: clean (2224 would change)
  biome: clean (2329 files, 2224 would change)
  oxfmt: clean (2329 files, 2224 would change)
  → all formatters accept the whole corpus; nothing excluded
Benchmark 1: prettier
  Time (mean ± σ):     11.051 s ±  0.121 s    [User: 19.432 s, System: 0.674 s]
  Range (min … max):   10.895 s … 11.336 s    10 runs

Benchmark 2: prettier+oxc-parser
  Time (mean ± σ):      8.901 s ±  0.055 s    [User: 12.049 s, System: 0.521 s]
  Range (min … max):    8.786 s …  8.968 s    10 runs

Benchmark 3: biome
  Time (mean ± σ):     245.8 ms ±   5.5 ms    [User: 1859.3 ms, System: 300.6 ms]
  Range (min … max):   238.3 ms … 256.4 ms    10 runs

Benchmark 4: oxfmt
  Time (mean ± σ):     124.7 ms ±   1.9 ms    [User: 618.3 ms, System: 284.5 ms]
  Range (min … max):   121.0 ms … 128.0 ms    10 runs

Summary
  oxfmt ran
    1.97 ± 0.05 times faster than biome
   71.38 ± 1.16 times faster than prettier+oxc-parser
   88.61 ± 1.65 times faster than prettier

Memory Usage:
  prettier: 420.6 MB (min: 401.3 MB, max: 491.4 MB, 2.14 ± 0.14 times more than oxfmt)
  prettier+oxc-parser: 269.1 MB (min: 249.3 MB, max: 282.5 MB, 1.37 ± 0.06 times more than oxfmt)
  biome: 204.6 MB (min: 201.5 MB, max: 208.3 MB, 1.04 ± 0.02 times more than oxfmt)
  oxfmt: 196.7 MB (min: 193.6 MB, max: 201.8 MB)

JS/TS (no embedded) benchmark complete!


=========================================
Benchmarking Mixed (embedded)
=========================================

Target: Storybook repository (mixed with embedded languages)
Corpus: 5073688 2026-07-15
- 1 warmup runs, 3 benchmark runs
- Git reset before each run
- 2 files a formatter rejects removed before each run


Preflight (per-formatter parse check):
  prettier+oxc-parser: clean (4678 would change)
  oxfmt: clean (5615 files, 4694 would change)
  → all formatters accept the whole corpus; nothing excluded
Benchmark 1: prettier+oxc-parser
  Time (mean ± σ):     31.676 s ±  0.294 s    [User: 40.874 s, System: 1.942 s]
  Range (min … max):   31.484 s … 32.015 s    3 runs

Benchmark 2: oxfmt
  Time (mean ± σ):      2.204 s ±  0.017 s    [User: 20.785 s, System: 1.906 s]
  Range (min … max):    2.187 s …  2.220 s    3 runs

Summary
  oxfmt ran
   14.37 ± 0.17 times faster than prettier+oxc-parser

Memory Usage:
  prettier+oxc-parser: 1279.5 MB (min: 1267.3 MB, max: 1301.1 MB, 0.85 ± 0.03 times more than oxfmt)
  oxfmt: 1501.3 MB (min: 1456.1 MB, max: 1546.8 MB)

Mixed (embedded) benchmark complete!


=========================================
Benchmarking Full features
=========================================

Target: Continue repository (full features)
Corpus: d0a3c0b 2026-06-18
- 1 warmup runs, 3 benchmark runs
- Git reset before each run
- 3 files a formatter rejects removed before each run


Preflight (per-formatter parse check):
  prettier+oxc-parser: clean (2081 would change)
  oxfmt: clean (2312 files, 2079 would change)
  → all formatters accept the whole corpus; nothing excluded
Benchmark 1: prettier+oxc-parser
  Time (mean ± σ):     23.528 s ±  0.117 s    [User: 32.035 s, System: 1.563 s]
  Range (min … max):   23.422 s … 23.654 s    3 runs

Benchmark 2: oxfmt
  Time (mean ± σ):      2.190 s ±  0.025 s    [User: 19.693 s, System: 1.887 s]
  Range (min … max):    2.175 s …  2.219 s    3 runs

Summary
  oxfmt ran
   10.74 ± 0.13 times faster than prettier+oxc-parser

Memory Usage:
  prettier+oxc-parser: 600.3 MB (min: 581.1 MB, max: 626.4 MB, 0.32 ± 0.02 times more than oxfmt)
  oxfmt: 1901.3 MB (min: 1850.0 MB, max: 1958.6 MB)

Full features benchmark complete!


=========================================
Benchmarking TypeScript-only (non-JSX subset)
=========================================

Scope configs agree: .cjs .cts .js .mjs .mts .ts
Target: Outline repository (non-JSX JS/TS subset)
Corpus: 8cf997c 2026-07-14
- 3 warmup runs, 10 benchmark runs, 10s settle before each formatter
- Git reset before each run
- .ts/.mts/.cts/.js/.mjs/.cjs only: the common file set every formatter (incl. tsv) supports


Preflight (per-formatter parse check):
  prettier: clean (1644 would change)
  prettier+oxc-parser: clean (1644 would change)
  biome: clean (1648 files, 1644 would change)
  oxfmt: clean (1648 files, 1644 would change)
  bun-fmt: clean (1648 files, 1644 would change)
  tsv-npm: clean (1648 files, 1644 would change)
  tsv: clean (1648 files, 1644 would change)
  → all formatters accept the whole corpus; nothing excluded
Benchmark 1: prettier
  Time (mean ± σ):      8.009 s ±  0.044 s    [User: 13.916 s, System: 0.518 s]
  Range (min … max):    7.942 s …  8.089 s    10 runs

Benchmark 2: prettier+oxc-parser
  Time (mean ± σ):      6.389 s ±  0.109 s    [User: 8.660 s, System: 0.408 s]
  Range (min … max):    6.188 s …  6.508 s    10 runs

Benchmark 3: biome
  Time (mean ± σ):     189.9 ms ±   2.8 ms    [User: 1289.0 ms, System: 216.0 ms]
  Range (min … max):   186.4 ms … 195.3 ms    10 runs

Benchmark 4: oxfmt
  Time (mean ± σ):     103.6 ms ±   2.2 ms    [User: 407.2 ms, System: 255.8 ms]
  Range (min … max):   101.3 ms … 107.4 ms    10 runs

Benchmark 5: bun-fmt
  Time (mean ± σ):      65.0 ms ±   0.8 ms    [User: 305.0 ms, System: 313.1 ms]
  Range (min … max):    63.9 ms …  66.2 ms    10 runs

Benchmark 6: tsv-npm
  Time (mean ± σ):      61.6 ms ±   0.8 ms    [User: 210.2 ms, System: 129.1 ms]
  Range (min … max):    60.2 ms …  63.3 ms    10 runs

Benchmark 7: tsv
  Time (mean ± σ):      37.7 ms ±   0.9 ms    [User: 196.1 ms, System: 120.9 ms]
  Range (min … max):    36.8 ms …  39.0 ms    10 runs

Summary
  tsv ran
    1.63 ± 0.04 times faster than tsv-npm
    1.72 ± 0.04 times faster than bun-fmt
    2.75 ± 0.09 times faster than oxfmt
    5.04 ± 0.14 times faster than biome
  169.54 ± 4.81 times faster than prettier+oxc-parser
  212.51 ± 4.96 times faster than prettier

Memory Usage:
  prettier: 383.9 MB (min: 360.9 MB, max: 409.1 MB, 19.80 ± 1.16 times more than tsv)
  prettier+oxc-parser: 258.7 MB (min: 245.8 MB, max: 273.7 MB, 13.34 ± 0.75 times more than tsv)
  biome: 158.8 MB (min: 154.8 MB, max: 163.1 MB, 8.19 ± 0.27 times more than tsv)
  oxfmt: 191.7 MB (min: 185.5 MB, max: 196.1 MB, 9.89 ± 0.34 times more than tsv)
  bun-fmt: 50.4 MB (min: 49.8 MB, max: 50.8 MB, 2.60 ± 0.08 times more than tsv)
  tsv-npm: 48.1 MB (min: 48.1 MB, max: 48.2 MB, 2.48 ± 0.07 times more than tsv)
  tsv: 19.4 MB (min: 18.5 MB, max: 20.6 MB)

TypeScript-only (non-JSX subset) benchmark complete!


=========================================
Benchmarking Svelte (tsv vs rsvelte-fmt)
=========================================

Target: third-party .svelte corpus (kit, svelte.dev, layerchart, svelte-ux, flowbite-svelte src/lib, svelte-maplibre, layercake)
Corpus: fuzdev/corpora@52bff709bbd3 (collections tree 98dc2cc10ac5), snapshot ca661af 2026-11-03
- 3 warmup runs, 10 benchmark runs, 10s settle before each formatter
- Git reset before each run
- .svelte only: tsv against rsvelte-fmt and bun-fmt


Preflight (per-formatter parse check):
  rsvelte-fmt: clean (1150 files, 956 would change)
  bun-fmt: clean (1150 files, 958 would change)
  tsv-npm: clean (1150 files, 980 would change)
  tsv: clean (1150 files, 980 would change)
  → all formatters accept the whole corpus; nothing excluded
Benchmark 1: rsvelte-fmt
  Time (mean ± σ):     160.3 ms ±   4.1 ms    [User: 603.2 ms, System: 636.9 ms]
  Range (min … max):   154.7 ms … 168.3 ms    10 runs

Benchmark 2: bun-fmt
  Time (mean ± σ):      59.6 ms ±   0.5 ms    [User: 392.8 ms, System: 188.0 ms]
  Range (min … max):    58.8 ms …  60.4 ms    10 runs

Benchmark 3: tsv-npm
  Time (mean ± σ):      47.7 ms ±   0.8 ms    [User: 124.4 ms, System: 86.4 ms]
  Range (min … max):    46.2 ms …  49.2 ms    10 runs

Benchmark 4: tsv
  Time (mean ± σ):      22.3 ms ±   0.3 ms    [User: 110.3 ms, System: 73.8 ms]
  Range (min … max):    21.9 ms …  22.9 ms    10 runs

Summary
  tsv ran
    2.14 ± 0.05 times faster than tsv-npm
    2.67 ± 0.05 times faster than bun-fmt
    7.19 ± 0.21 times faster than rsvelte-fmt

Memory Usage:
  rsvelte-fmt: 132.1 MB (min: 124.1 MB, max: 144.0 MB, 10.40 ± 0.58 times more than tsv)
  bun-fmt: 52.4 MB (min: 52.1 MB, max: 52.9 MB, 4.12 ± 0.07 times more than tsv)
  tsv-npm: 48.2 MB (min: 47.9 MB, max: 48.4 MB, 3.79 ± 0.06 times more than tsv)
  tsv: 12.7 MB (min: 12.5 MB, max: 13.0 MB)

Svelte benchmark complete!


=========================================
Benchmarking tsv Delivery Paths
=========================================

Target: TypeScript compiler parser.ts (~540KB), through each tsv distribution
Corpus: 539588 bytes, sha256:dcddb577aa14
- 3 warmup runs, 20 benchmark runs, 10s settle before each formatter
- Copy original before each run


Preflight (per-formatter parse check):
  tsv-wasm-bun: clean (1 file, 1 would change)
  tsv-wasm: clean (1 file, 1 would change)
  tsv-npm: clean (1 file, 1 would change)
  tsv-npm-bun: clean (1 file, 1 would change)
  tsv: clean (1 file, 1 would change)
  → all formatters accept the whole corpus; nothing excluded
Benchmark 1: tsv-wasm-bun
  Time (mean ± σ):     109.7 ms ±   2.8 ms    [User: 593.1 ms, System: 80.0 ms]
  Range (min … max):   103.7 ms … 113.2 ms    20 runs

Benchmark 2: tsv-wasm
  Time (mean ± σ):     177.6 ms ±   2.8 ms    [User: 487.5 ms, System: 49.6 ms]
  Range (min … max):   173.6 ms … 184.6 ms    20 runs

Benchmark 3: tsv-npm
  Time (mean ± σ):      38.2 ms ±   0.9 ms    [User: 22.3 ms, System: 17.9 ms]
  Range (min … max):    36.6 ms …  39.8 ms    20 runs

Benchmark 4: tsv-npm-bun
  Time (mean ± σ):      22.2 ms ±   0.4 ms    [User: 12.1 ms, System: 10.3 ms]
  Range (min … max):    21.6 ms …  23.1 ms    20 runs

Benchmark 5: tsv
  Time (mean ± σ):      13.9 ms ±   0.4 ms    [User: 7.7 ms, System: 6.1 ms]
  Range (min … max):    13.0 ms …  14.6 ms    20 runs

Summary
  tsv ran
    1.59 ± 0.06 times faster than tsv-npm-bun
    2.74 ± 0.11 times faster than tsv-npm
    7.87 ± 0.31 times faster than tsv-wasm-bun
   12.75 ± 0.43 times faster than tsv-wasm

Memory Usage:
  tsv-wasm-bun: 143.6 MB (min: 136.8 MB, max: 148.7 MB, 11.27 ± 0.28 times more than tsv)
  tsv-wasm: 127.4 MB (min: 122.1 MB, max: 131.5 MB, 10.00 ± 0.24 times more than tsv)
  tsv-npm: 48.2 MB (min: 48.0 MB, max: 48.4 MB, 3.78 ± 0.03 times more than tsv)
  tsv-npm-bun: 28.7 MB (min: 28.4 MB, max: 28.9 MB, 2.26 ± 0.02 times more than tsv)
  tsv: 12.7 MB (min: 12.5 MB, max: 12.9 MB)

tsv delivery benchmark complete!

=========================================
All benchmarks complete!
=========================================
```

<!-- BENCHMARK_RESULTS_END -->

# [Sponsored By](https://oxc.rs/sponsor)

<p align="center">
  <a href="https://oxc.rs/sponsor">
    <img src="https://raw.githubusercontent.com/oxc-project/sponsors/main/sponsors.svg" alt="Our sponsors" />
  </a>
</p>
