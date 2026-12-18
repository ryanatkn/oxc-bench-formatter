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
- **@prettier/plugin-oxc**: 0.2.5
- **Biome**: 2.6.11
- **Oxfmt**: 0.83.0
- **rsvelte-fmt**: 0.7.27
- **tsv**: 0.13.0 (@fuzdev/tsv-linux-x64-gnu)
- **tsv-wasm**: 0.13.0
- **Node**: 26.15.1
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
  Time (mean ± σ):     701.1 ms ±   8.9 ms    [User: 1327.3 ms, System: 140.1 ms]
  Range (min … max):   688.7 ms … 716.4 ms    20 runs

Benchmark 2: prettier+oxc-parser
  Time (mean ± σ):     496.3 ms ±   5.6 ms    [User: 738.3 ms, System: 95.6 ms]
  Range (min … max):   488.4 ms … 510.3 ms    20 runs

Benchmark 3: biome
  Time (mean ± σ):      85.8 ms ±   1.4 ms    [User: 57.0 ms, System: 36.7 ms]
  Range (min … max):    84.1 ms …  90.0 ms    20 runs

Benchmark 4: oxfmt
  Time (mean ± σ):      59.1 ms ±   1.3 ms    [User: 42.3 ms, System: 44.5 ms]
  Range (min … max):    55.3 ms …  60.8 ms    20 runs

Benchmark 5: bun-fmt
  Time (mean ± σ):      15.2 ms ±   0.4 ms    [User: 6.9 ms, System: 8.3 ms]
  Range (min … max):    14.6 ms …  16.5 ms    20 runs

Benchmark 6: tsv-npm
  Time (mean ± σ):      37.4 ms ±   1.1 ms    [User: 21.3 ms, System: 18.2 ms]
  Range (min … max):    36.1 ms …  40.2 ms    20 runs

Benchmark 7: tsv
  Time (mean ± σ):      12.3 ms ±   0.2 ms    [User: 5.7 ms, System: 6.6 ms]
  Range (min … max):    12.1 ms …  12.6 ms    20 runs

Summary
  tsv ran
    1.24 ± 0.04 times faster than bun-fmt
    3.03 ± 0.09 times faster than tsv-npm
    4.80 ± 0.12 times faster than oxfmt
    6.97 ± 0.14 times faster than biome
   40.30 ± 0.69 times faster than prettier+oxc-parser
   56.93 ± 1.03 times faster than prettier

Memory Usage:
  prettier: 242.6 MB (min: 233.5 MB, max: 249.8 MB, 19.63 ± 0.46 times more than tsv)
  prettier+oxc-parser: 182.5 MB (min: 181.1 MB, max: 183.8 MB, 14.77 ± 0.14 times more than tsv)
  biome: 103.3 MB (min: 100.9 MB, max: 105.8 MB, 8.36 ± 0.10 times more than tsv)
  oxfmt: 107.5 MB (min: 107.1 MB, max: 108.0 MB, 8.69 ± 0.08 times more than tsv)
  bun-fmt: 25.2 MB (min: 24.8 MB, max: 25.4 MB, 2.04 ± 0.02 times more than tsv)
  tsv-npm: 50.0 MB (min: 49.5 MB, max: 50.4 MB, 4.04 ± 0.04 times more than tsv)
  tsv: 12.4 MB (min: 12.1 MB, max: 12.5 MB)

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
  Time (mean ± σ):     11.525 s ±  0.138 s    [User: 19.817 s, System: 0.682 s]
  Range (min … max):   11.333 s … 11.726 s    10 runs

Benchmark 2: prettier+oxc-parser
  Time (mean ± σ):      9.226 s ±  0.068 s    [User: 12.875 s, System: 0.539 s]
  Range (min … max):    9.079 s …  9.308 s    10 runs

Benchmark 3: biome
  Time (mean ± σ):     251.1 ms ±   3.9 ms    [User: 1899.4 ms, System: 298.9 ms]
  Range (min … max):   243.6 ms … 257.5 ms    10 runs

Benchmark 4: oxfmt
  Time (mean ± σ):     123.1 ms ±   1.9 ms    [User: 616.5 ms, System: 273.0 ms]
  Range (min … max):   121.3 ms … 127.1 ms    10 runs

Summary
  oxfmt ran
    2.04 ± 0.04 times faster than biome
   74.93 ± 1.30 times faster than prettier+oxc-parser
   93.60 ± 1.85 times faster than prettier

Memory Usage:
  prettier: 400.7 MB (min: 376.4 MB, max: 438.8 MB, 2.01 ± 0.11 times more than oxfmt)
  prettier+oxc-parser: 265.9 MB (min: 250.7 MB, max: 285.3 MB, 1.33 ± 0.07 times more than oxfmt)
  biome: 204.4 MB (min: 200.2 MB, max: 208.2 MB, 1.03 ± 0.03 times more than oxfmt)
  oxfmt: 199.3 MB (min: 191.7 MB, max: 202.8 MB)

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
  Time (mean ± σ):     32.629 s ±  0.175 s    [User: 42.895 s, System: 1.914 s]
  Range (min … max):   32.439 s … 32.785 s    3 runs

Benchmark 2: oxfmt
  Time (mean ± σ):      2.126 s ±  0.044 s    [User: 19.806 s, System: 1.832 s]
  Range (min … max):    2.089 s …  2.175 s    3 runs

Summary
  oxfmt ran
   15.35 ± 0.33 times faster than prettier+oxc-parser

Memory Usage:
  prettier+oxc-parser: 1306.8 MB (min: 1306.5 MB, max: 1307.0 MB, 0.86 ± 0.01 times more than oxfmt)
  oxfmt: 1524.7 MB (min: 1500.8 MB, max: 1541.8 MB)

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
  Time (mean ± σ):     24.428 s ±  0.099 s    [User: 33.500 s, System: 1.511 s]
  Range (min … max):   24.318 s … 24.507 s    3 runs

Benchmark 2: oxfmt
  Time (mean ± σ):      2.177 s ±  0.061 s    [User: 19.480 s, System: 1.863 s]
  Range (min … max):    2.109 s …  2.228 s    3 runs

Summary
  oxfmt ran
   11.22 ± 0.32 times faster than prettier+oxc-parser

Memory Usage:
  prettier+oxc-parser: 575.5 MB (min: 556.3 MB, max: 594.9 MB, 0.30 ± 0.01 times more than oxfmt)
  oxfmt: 1927.5 MB (min: 1848.4 MB, max: 1983.2 MB)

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
  Time (mean ± σ):      8.394 s ±  0.100 s    [User: 14.533 s, System: 0.524 s]
  Range (min … max):    8.164 s …  8.551 s    10 runs

Benchmark 2: prettier+oxc-parser
  Time (mean ± σ):      6.542 s ±  0.148 s    [User: 9.033 s, System: 0.420 s]
  Range (min … max):    6.306 s …  6.687 s    10 runs

Benchmark 3: biome
  Time (mean ± σ):     193.5 ms ±   3.4 ms    [User: 1286.5 ms, System: 238.7 ms]
  Range (min … max):   186.3 ms … 197.5 ms    10 runs

Benchmark 4: oxfmt
  Time (mean ± σ):     103.5 ms ±   1.6 ms    [User: 406.2 ms, System: 241.1 ms]
  Range (min … max):   101.1 ms … 106.1 ms    10 runs

Benchmark 5: bun-fmt
  Time (mean ± σ):      65.0 ms ±   0.7 ms    [User: 308.2 ms, System: 304.2 ms]
  Range (min … max):    64.1 ms …  66.3 ms    10 runs

Benchmark 6: tsv-npm
  Time (mean ± σ):      60.2 ms ±   1.0 ms    [User: 198.1 ms, System: 121.0 ms]
  Range (min … max):    58.9 ms …  61.9 ms    10 runs

Benchmark 7: tsv
  Time (mean ± σ):      34.4 ms ±   0.4 ms    [User: 171.8 ms, System: 116.0 ms]
  Range (min … max):    33.9 ms …  35.1 ms    10 runs

Summary
  tsv ran
    1.75 ± 0.04 times faster than tsv-npm
    1.89 ± 0.03 times faster than bun-fmt
    3.01 ± 0.06 times faster than oxfmt
    5.63 ± 0.12 times faster than biome
  190.36 ± 4.86 times faster than prettier+oxc-parser
  244.25 ± 4.11 times faster than prettier

Memory Usage:
  prettier: 384.1 MB (min: 336.9 MB, max: 423.3 MB, 20.39 ± 1.43 times more than tsv)
  prettier+oxc-parser: 270.9 MB (min: 250.9 MB, max: 311.1 MB, 14.38 ± 1.06 times more than tsv)
  biome: 159.8 MB (min: 157.4 MB, max: 164.3 MB, 8.48 ± 0.26 times more than tsv)
  oxfmt: 192.3 MB (min: 185.6 MB, max: 202.8 MB, 10.21 ± 0.38 times more than tsv)
  bun-fmt: 50.4 MB (min: 50.2 MB, max: 50.7 MB, 2.68 ± 0.08 times more than tsv)
  tsv-npm: 49.9 MB (min: 48.6 MB, max: 50.3 MB, 2.65 ± 0.08 times more than tsv)
  tsv: 18.8 MB (min: 17.8 MB, max: 19.5 MB)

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
  Time (mean ± σ):     161.2 ms ±   2.8 ms    [User: 585.9 ms, System: 658.0 ms]
  Range (min … max):   155.7 ms … 165.8 ms    10 runs

Benchmark 2: bun-fmt
  Time (mean ± σ):      59.9 ms ±   0.5 ms    [User: 404.7 ms, System: 173.0 ms]
  Range (min … max):    58.9 ms …  60.6 ms    10 runs

Benchmark 3: tsv-npm
  Time (mean ± σ):      46.1 ms ±   1.0 ms    [User: 119.7 ms, System: 81.6 ms]
  Range (min … max):    45.3 ms …  48.1 ms    10 runs

Benchmark 4: tsv
  Time (mean ± σ):      21.3 ms ±   0.4 ms    [User: 99.8 ms, System: 74.0 ms]
  Range (min … max):    20.7 ms …  22.2 ms    10 runs

Summary
  tsv ran
    2.16 ± 0.07 times faster than tsv-npm
    2.81 ± 0.06 times faster than bun-fmt
    7.56 ± 0.20 times faster than rsvelte-fmt

Memory Usage:
  rsvelte-fmt: 137.7 MB (min: 122.0 MB, max: 152.1 MB, 10.69 ± 0.81 times more than tsv)
  bun-fmt: 52.4 MB (min: 51.9 MB, max: 52.9 MB, 4.07 ± 0.07 times more than tsv)
  tsv-npm: 50.1 MB (min: 49.9 MB, max: 50.4 MB, 3.89 ± 0.06 times more than tsv)
  tsv: 12.9 MB (min: 12.5 MB, max: 13.2 MB)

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
  Time (mean ± σ):      91.3 ms ±   2.7 ms    [User: 406.3 ms, System: 74.9 ms]
  Range (min … max):    87.6 ms …  99.5 ms    20 runs

Benchmark 2: tsv-wasm
  Time (mean ± σ):     173.2 ms ±   2.4 ms    [User: 362.9 ms, System: 65.2 ms]
  Range (min … max):   168.5 ms … 177.2 ms    20 runs

Benchmark 3: tsv-npm
  Time (mean ± σ):      37.5 ms ±   1.0 ms    [User: 23.6 ms, System: 16.0 ms]
  Range (min … max):    36.1 ms …  40.0 ms    20 runs

Benchmark 4: tsv-npm-bun
  Time (mean ± σ):      20.5 ms ±   0.3 ms    [User: 10.4 ms, System: 10.4 ms]
  Range (min … max):    19.9 ms …  21.2 ms    20 runs

Benchmark 5: tsv
  Time (mean ± σ):      12.5 ms ±   0.4 ms    [User: 7.7 ms, System: 4.8 ms]
  Range (min … max):    11.9 ms …  13.2 ms    20 runs

Summary
  tsv ran
    1.64 ± 0.05 times faster than tsv-npm-bun
    2.99 ± 0.12 times faster than tsv-npm
    7.28 ± 0.30 times faster than tsv-wasm-bun
   13.81 ± 0.43 times faster than tsv-wasm

Memory Usage:
  tsv-wasm-bun: 131.2 MB (min: 122.9 MB, max: 137.8 MB, 10.60 ± 0.28 times more than tsv)
  tsv-wasm: 122.7 MB (min: 118.6 MB, max: 126.8 MB, 9.91 ± 0.21 times more than tsv)
  tsv-npm: 50.0 MB (min: 47.9 MB, max: 50.5 MB, 4.04 ± 0.06 times more than tsv)
  tsv-npm-bun: 28.7 MB (min: 28.5 MB, max: 28.9 MB, 2.32 ± 0.02 times more than tsv)
  tsv: 12.4 MB (min: 12.1 MB, max: 12.6 MB)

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
