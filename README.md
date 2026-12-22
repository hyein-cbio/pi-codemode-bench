# pi-codemode-bench

An **implementation-neutral benchmark for the latency and correctness of codemode-compatible tools**. No tool name, host, or language runtime is mandatory. Pi's `codemode` and `codemode_o` are optional targets, not defaults.

The shared corpus contains **76 cases across 10 suites**, independent output and tool-call checks, and cold/warmup/warm reports. [Project provenance](docs/PROVENANCE.md)

[**Registered-tool results: OpenCode CodeMode 2.1.0 vs 2.6.1**](#opencode-codemode-210-vs-261) · The one-million-iteration arithmetic case fell from **2.13 seconds to 29.6 milliseconds**. A case with a 100 ms fixture delay barely changed.

## Architecture

```text
Shared corpus / fixtures / oracles
                 |
       Explicit target configuration
                 |
        Host-specific client adapter
                 |
        Actual code-execution tool
```

No execution target is selected automatically. A missing or failed tool never silently falls back to another runtime.

## Installation

The core requires **Node 22.19 or later**. For the 0.2.0 OpenCode adapter or the full test suite, use **Node 24 or later**: `psychoscript@0.20.0` requires native `Float16Array` support. Both CI environments use Node 26.15.0.

The published npm release is **0.1.2**:

```sh
npm install pi-codemode-bench@0.1.2
npx --no-install codemode-bench --help
```

A source checkout or locally built npm tarball of this candidate is **0.2.0**.
That version is not on npm yet. The historical **0.1.1** release lacks the
inline ESM fix and its Pi 1.0.4 binding needs
[legacy consumer overrides](docs/PI_TOOL_TARGETS.md#legacy-011-consumers).

Built-in engines use optional peer dependencies installed in your project:

```sh
# --engines=opencode with published 0.1.2
npm install @opencode/codemode@2.1.0 effect@4.0.1
# Instead, for the 0.2.0 source candidate:
# npm install @opencode/codemode@2.6.1 effect@4.1.0
# --engines=node needs no additional packages
```

```sh
# --engines=pi with the published 0.1.2 release
npm install @earendil-works/pi-coding-agent@1.5.0
```

Pi 1.5.0 pins its companion packages to compatible exact versions, so the
published 0.1.2 release needs **no consumer `overrides`**. Do not install Pi
1.11.0 beside that registry release: its optional peer is exact 1.5.0, and npm
rejects the pair with `ERESOLVE`. These peers remain optional.

The unpublished 0.2.0 candidate, installed from source or from
`pi-codemode-bench-0.2.0.tgz`, pairs with Pi 1.11.0 instead:

```sh
npm install @earendil-works/pi-coding-agent@1.11.0
```

Pi 1.11.0 likewise needs no consumer overrides. Pi 1.7.0 and earlier 1.x
releases still depend on `cross-spawn@7.0.6`.

From a source checkout, `npm run test:pack` packs this 0.2.0 candidate and
installs the peers declared by that tarball, including Pi 1.11.0. It checks
consumer types, the Node engine, optional engines installed without overrides,
inline ESM API calls, and missing-peer diagnostics. `npm run test:pack -- 0.1.1`
checks the historical registry release with its legacy overrides.
`npm run test:pack -- 0.1.2` checks the published release and installs the Pi
1.5.0 peer declared by that release. The script reads peer pins from the
package it installed, so it does not pair registry 0.1.2 with Pi 1.11.0.

For a direct comparison using the source pins, run `node bench.mjs --engines=pi,opencode --sets=smoke` after `npm ci`. The `bench:example` script instead loads a sibling extension with its own CodeMode dependency; check that version separately.

### Option A: run from source

```sh
git clone https://github.com/hyein-cbio/pi-codemode-bench.git
cd pi-codemode-bench
npm run bench:list
npm run bench:demo
npm run test:core
```

These commands need no Pi/OpenCode dependencies. The demo calls a local `run_script` tool to check the adapter contract; it is **not an external product performance result**.

Only if you want the optional Pi/OpenCode comparisons and full integration tests:

```sh
npm ci
npm test
```

Pi SDK, OpenCode CodeMode, and Effect are pinned development dependencies. `pi-opencode-mode` and other target interpreters are **not** installed automatically.

### Option B: install into another project

From the source checkout, build a tarball without publishing:

```sh
mkdir -p results/dist
npm pack --ignore-scripts --pack-destination=results/dist
```

Then, from your consumer project, install that file using its absolute path:

```sh
npm install --ignore-scripts /absolute/path/to/pi-codemode-bench/results/dist/pi-codemode-bench-0.2.0.tgz
npx --no-install codemode-bench --help
```

Replace the path with the tarball you built. The installed command is **`codemode-bench`**. It writes default output to **your project's `cwd/results/`**, never inside `node_modules`. Installed packages include examples and public types, but not the development test suite.

## Connect a tool: a working consumer-project example

The following opt-in example connects a local Python tool through JSONL. It needs `python3` on PATH, but no Pi/OpenCode installation. It demonstrates **three cases**, not full Python language parity. The same target/client contract can connect your existing host instead.

Run these steps in the consumer project from Option B.

### 1. Copy the example backend

```sh
cp node_modules/pi-codemode-bench/examples/python-jsonl-server.py ./backend.py
```

This is a trusted-code demonstration, **not a sandbox**. Its tool name is `run_python`.

### 2. Create the connection adapter

Save as `my-tool-client.mjs`:

```js
import { createJsonlClient } from "pi-codemode-bench";
import { fileURLToPath } from "node:url";

const backend = fileURLToPath(new URL("./backend.py", import.meta.url));

export async function createToolClient({ options }) {
  const client = await createJsonlClient({
    command: options.command ?? "python3",
    args: ["-I", "-u", backend],
  });
  client.implementationFiles = [backend];
  return client;
}
```

For a different host, replace this adapter with its actual connection. Return `callTool(name, input, {fixture, timeoutMs, signal})`, a normalized `{ok, value?, error?}` result, and `dispose()` for owned resources. Bind nested fixture requests to `fixture.call`; do not substitute real filesystem tools or compute answers in the host. Preserve warnings/truncation and distinguish guest errors from transport/decoding failures.

`createJsonlClient` is an optional ready-made transport, not a requirement for MCP, RPC or in-process clients. [Complete client and lifecycle contract](docs/TARGETS.md)

### 3. Register language sources

Save as `my-sources.mjs`:

```js
export function createSources() {
  return {
    language: "python",
    comment: { prefix: "#" },
    sources: {
      "even-squares-10": "return sum(n*n for n in range(1, 11) if n % 2 == 0)",
      "read-reduce":
        'raw = await tools.read({"path": "numbers.txt"})\n' +
        "return sum(int(n) for n in raw.split())",
      "parallel-context":
        'texts = await asyncio.gather(tools.read({"path": "src/api.ts"}), tools.read({"path": "src/user.ts"}))\n' +
        'return [sum("TODO" in line for line in text.splitlines()) for text in texts]',
    },
  };
}
```

Source plugins add programs without changing the installed corpus, fixture plans or independent oracles. Add variants incrementally for your own language and backend return convention. `comment` supplies fresh-source nonce syntax; block-comment languages can also specify `suffix`.

### 4. Configure the target

Save as `targets.json`:

```json
{
  "version": 1,
  "sources": ["./my-sources.mjs"],
  "targets": [
    {
      "id": "my-python",
      "kind": "tool",
      "tool": "run_python",
      "adapter": "./my-tool-client.mjs",
      "language": "python",
      "capabilities": ["tools"]
    }
  ]
}
```

`tool` is the exact name forwarded to your adapter; `id` is the result/selection label. Config paths resolve against the config file, not cwd. Nothing is auto-discovered, installed or silently replaced with a fallback. Declare only capabilities your target supports.

For an existing direct runtime adapter, use `{id:"my-runtime",kind:"runtime",adapter:"./runtime.mjs",options:{}}`; that module exports `createAdapter({options})` rather than `createToolClient`.

### 5. Check coverage, then benchmark

```sh
npx --no-install codemode-bench --config=targets.json --sets=all --check
npx --no-install codemode-bench --config=targets.json \
  --cases=even-squares-10,read-reduce,parallel-context \
  --source-mode=fresh --warmup=1 --samples=3
```

The check should show **3 eligible / 73 unsupported cases**. The benchmark command selects those three supported cases. Missing translations are reported as unsupported, not replaced by JavaScript or counted as speed wins. `--check` initializes trusted clients but executes no guest programs; zero eligible executions fail, and `--strict-coverage` also fails partial coverage.

From a source checkout, `node bench.mjs` accepts the same flags as the installed CLI. For the shipped **six-case** Python example, including guest errors and deadlines, use `--config=examples/targets/python.json`. [Integration guide and JSONL protocol](docs/EXTENDING.md)

## Use the typed ESM API

From your consumer project, save as `run-benchmark.mjs` and run `node run-benchmark.mjs`:

```js
import { runBenchmark } from "pi-codemode-bench";

const result = await runBenchmark([
  "--config=./targets.json",
  "--cases=even-squares-10,read-reduce,parallel-context",
  "--warmup=1",
  "--samples=3",
]);

if (result && "counts" in result) {
  console.log(result.counts);
  if (result.counts.invalid || result.sourceDrift) process.exitCode = 1;
}
```

Version 0.1.2 also supports inline ESM and stdin entry points, including
`node --input-type=module -e 'import { runBenchmark } from "pi-codemode-bench"; await runBenchmark(["--engines=node", "--sets=smoke", "--warmup=0", "--samples=1"]);'`.
The same entry points work with installed optional Pi/OpenCode peers; a `.mjs`
wrapper is not required.

The API returns a receipt without setting your process exit code. Pass `{signal, log}` as its second argument for cancellation or custom logging; `--check` returns a coverage report, while help/list/export return `undefined`. Public types include `ToolClient`, `RuntimeAdapter`, `SourceFactory` and `BenchmarkConfig`.

## Optional implementation bindings

These examples run from a **source checkout**, with `npm ci` completed for Pi/OpenCode targets. Adjust external extension paths before use; installing this benchmark does not install `pi-opencode-mode`.

- Registered Pi tool: `examples/targets/pi.json`
- Local `pi-opencode-mode` extension: `examples/targets/pi-opencode.json`
- Both registered Pi tools: `examples/targets/pi-comparison.json`
- Direct runtime controls: `--engines=pi,opencode,node`
- Another language/runtime: external source plugins plus `kind:"tool"` or `kind:"runtime", adapter:"./module.mjs"`
- Working Python JSONL tool bridge: `examples/targets/python.json` (6 conformance cases)

```sh
# Only when you choose the Pi binding
node bench.mjs --config=examples/targets/pi.json --sets=smoke,short

# Optional extension example: adjust its local path before use
node bench.mjs --config=examples/targets/pi-opencode.json --sets=smoke,short

# Direct runtimes, not registered-tool calls
node bench.mjs --engines=pi,opencode,node --sets=smoke,micro
```

Pi tool targets dispatch actual registered tools in isolated Pi sessions. Their path and clock differ from direct runtime controls and are identified in each receipt. [Pi binding details](docs/PI_TOOL_TARGETS.md)

## Example: native Pi `codemode` vs. `codemode_o`

This is **one optional implementation comparison**, not the purpose or default configuration of the benchmark. Here, “native Pi” means Pi's built-in QuickJS `codemode`, not a native-code VM or the separate Luau project. `codemode_o` is the actual tool registered by `pi-opencode-mode`, not a direct `@opencode/codemode` runtime alias.

### OpenCode CodeMode 2.1.0 vs 2.6.1

**`codemode_o` had a lower warm median in all 66 matched cases** in the December run. The largest differences were in computation. The million-iteration arithmetic case ran **72× faster**, while the workload with a 100 ms fixture wait finished only about 1 ms sooner.

These are **registered-tool measurements**, not standalone interpreter timings. Each number is the median of 20 warm calls in milliseconds. The last column divides the October median by the December median **before rounding**. A ratio above 1 means the December run was faster.

| Workload | 2.1.0 · Oct 23 (ms) | 2.6.1 · Dec 17 (ms) | Oct / Dec |
|---|---:|---:|---:|
| `even-squares-20000` | 66.376 | 0.893 | **74.30×** |
| `arithmetic-1000000` | 2,131.157 | 29.572 | **72.07×** |
| `arithmetic-100000` | 211.648 | 3.157 | **67.04×** |
| `matrix-32` | 113.287 | 2.005 | **56.50×** |
| `json-strings-48k-x4` | 8.834 | 0.893 | **9.89×** |
| `json-records-8k-x1` | 3.984 | 0.773 | **5.15×** |
| `cursor-pagination` | 1.252 | 0.768 | 1.63× |
| `read-reduce` | 0.738 | 0.521 | 1.42× |
| `fan-in-dag-64` | 13.023 | 11.427 | 1.14× |
| `retry-waves` | 8.857 | 8.585 | 1.03× |
| `diagnostics-8-wait-100` | 103.295 | 102.381 | 1.01× |

**The arithmetic comparison with Pi reversed.** On `arithmetic-100000`, Pi had the lower median in October (15.961 vs 211.648 ms). In December, `codemode_o` had the lower median (3.157 vs 15.191 ms). Across the December run, `codemode_o` had lower medians and p95s on all **70** cases eligible for timing on both tools. Pi validated **76/76** cases and the extension **71/76**: three cases exceeded declared source or call budgets, and two required undeclared capabilities. Expected errors count toward validation, not timing wins.

**Why 66 cases rather than 70?** The 70 compare two tools in December. The 66 compare `codemode_o` across dates. We matched by case name, required timing eligibility in both runs, and checked identical source hashes, fixture hashes and expected-output hashes. Four probes changed source (`string-length-1000` and the three `source-*` cases); six others were not timing-eligible on both dates. The table shows selected examples, not a weighted average.

| Measurement | [October 23, 2026 · samples and hashes](benchmarks/results/pi-comparison.release.json) | [December 17, 2026 · samples and hashes](benchmarks/results/pi-comparison.2026-12-17.json) |
|---|---|---|
| OpenCode CodeMode | 2.1.0 | 2.6.1 |
| Pi SDK / Node.js | 1.0.4 / 26.12.1 | 1.10.0 / 26.15.0 |
| `pi-opencode-mode` | 0.0.1 · `53b9dd9` | 0.2.4 · [`f95eecc`](https://github.com/hyein-cbio/pi-opencode-mode/commit/f95eecc3b6347b2d6dc12523fd052b32e29e4e14) |
| Benchmark revision | `484627b` | [`60c5da5`](https://github.com/hyein-cbio/pi-codemode-bench/commit/60c5da5f09258617d0b60f7d457ca5f096185d55) (measured as 0.1.3) |
| Executions / invalid | 3,675 / 0 | 3,675 / 0 |

Both runs used an Apple M5 Pro, one first invocation, four warmups and 20 warm samples per eligible cell. The clock covers root tool execution, not session setup or model generation. **This comparison does not isolate the effect of upgrading CodeMode.** The SDK, extension, Node.js and host load also varied. CodeMode 2.6.1 lists `psychoscript` 0.20.0 as a dependency where 2.1.0 did not, but these measurements cannot identify which change caused the difference. Small gaps in particular may reflect run-to-run noise.

### Historical baseline: October 2026

<!-- comparison:start -->
Measured on **2026-10-23**, Apple M5 Pro / macOS arm64 / Node **26.12.1**. Both registered tools used Pi SDK **1.0.4**; `codemode_o` came from `pi-opencode-mode` **0.0.1**, pinned at revision `53b9dd9`, with OpenCode CodeMode **2.1.0**.

**20 warm samples**, 4 warmups, and one first-invocation control per eligible cell. All 76 cases were retained: **3,675 executions, 0 invalid, 75 expected-error checks, 5 unsupported cells**.

Benchmark source: clean commit [`484627b`](https://github.com/hyein-cbio/pi-codemode-bench/commit/484627b84d81873d487a116f20fd08da0f761439). Every published benchmark source hash matches that commit. The extension revision and package/lock hashes were captured before timing and verified at export. This release baseline is separate from the [historical pre-review result](benchmarks/results/pi-comparison.json); samples are never pooled.

The table is a preselected cross-section; values are **median / nearest-rank p95 in milliseconds**. It measures root tool execution, including guest runtime/bridge work but **excluding session setup and model generation**.

| Case | Pi codemode median / p95 (ms) | codemode_o median / p95 (ms) |
|---|---:|---:|
| even-squares-10 | 13.820 / 14.774 | 0.602 / 0.745 |
| read-reduce | 12.244 / 12.886 | 0.738 / 1.661 |
| parallel-context | 15.243 / 18.113 | 3.210 / 3.734 |
| cursor-pagination | 12.950 / 14.201 | 1.252 / 1.450 |
| retry-waves | 20.106 / 20.519 | 8.857 / 9.270 |
| fan-in-dag-64 | 23.789 / 25.372 | 13.023 / 14.313 |
| deep-roundtrip-64 | 18.095 / 18.984 | 7.224 / 8.971 |
| arithmetic-100000 | 15.961 / 16.942 | 211.648 / 226.553 |
| json-records-8k-x1 | 15.369 / 16.366 | 3.984 / 5.911 |
| json-strings-48k-x4 | 13.649 / 15.814 | 8.834 / 9.970 |

In this run, short orchestration cases had lower medians with `codemode_o`, while the arithmetic control had a lower median with Pi. This is **not a universal ranking**: one host, one run, synthetic fixtures, different runtime/security limits, no confidence intervals or production-frequency weights.

The five unsupported `codemode_o` cells remain visible: two 128-call cases exceed its 64-call quota; class syntax, depth-40 JSON, and per-call deadlines are not declared supported. Expected errors are validated checks, not performance wins. This is a pinned implementation snapshot, **not a claim about the latest extension revision**.

[All 76 cases](benchmarks/results/pi-comparison.release.json.md) · [Public JSON with every timing sample and source hashes](benchmarks/results/pi-comparison.release.json)
<!-- comparison:end -->

For the exact release baseline, use benchmark source commit `484627b84d81873d487a116f20fd08da0f761439` and sibling extension revision `53b9dd937ad53cd3558b086ab21e812780524d5a` in clean checkouts with their locked dependencies installed. At that source revision the config uses Pi SDK 1.0.4, not the globally installed Pi CLI. The published 0.1.2 release uses Pi 1.5.0 and must not be treated as reproducing those historical timings. The unpublished 0.2.0 candidate uses Pi 1.10.0. Newer extension revisions have different routing policies and are not interchangeable with this snapshot.

```sh
# In separate trusted checkouts; do not reset a dirty working tree.
git checkout --detach 484627b84d81873d487a116f20fd08da0f761439
git -C ../pi-opencode-mode checkout --detach 53b9dd937ad53cd3558b086ab21e812780524d5a
npm ci --ignore-scripts
npm ci --ignore-scripts --prefix ../pi-opencode-mode
# Confirm both checkouts are clean and check the extension path first.
npm run bench:example -- --out=results/my-pi-comparison.json
node scripts/publish-example.mjs results/my-pi-comparison.json benchmarks/results/my-pi-comparison.json
```

Use new output paths when rerunning: artifacts are not overwritten. The publication step is an explicit, sanitized export, not an upload. [Protocol, provenance, and all-case results](benchmarks/README.md)

## Corpus

| Suite | Tier | Cases | Workload |
|---|---:|---:|---|
| smoke | 0 | 1 | Small arithmetic startup control |
| micro | 1 | 4 | Loops, arrays, objects, strings |
| short | 1–2 | 11 | Reads, config projection, parallel context, optional failures, discovery, diagnostics, triage |
| workflow | 3 | 4 | Pagination, join/top-k, retries, ETL |
| apex | 4 | 3 | Version reconciliation, DAG, deep round trips |
| stress | 5 | 9 | Arithmetic, matrix multiplication, sorting, BFS, allocation, 128-call bridge |
| json-scale | Separate axis | 36 | 2–48 KiB × two shapes × 1/4/16 parse passes |
| source | Separate axis | 3 | Source size and parsing/compilation |
| capabilities | Separate axis | 3 | Classes, deep JSON, Unicode/null |
| limits | Separate axis | 2 | Error propagation and deadlines |

Tiers organize the corpus; they are not a runtime-cost ranking. The default case selection is smoke/micro/short/workflow, but **there is no default execution target**.

```sh
node bench.mjs --sets=all --list
node bench.mjs --sets=all --export=results/corpus.json
node bench.mjs --config=bench.config.local.json --tags=json --seed=719 --source-mode=fresh
npm run bench:all -- --config=bench.config.local.json --warmup=1 --samples=1
```

[Detailed cases and independent oracles](docs/CORPUS.md)

## Where are results recorded?

Every run writes a receipt, a readable report, and a streaming sample journal:

| Path | Contents |
|---|---|
| `results/run-<timestamp>.json` | Full local receipt, validation outcomes, timings, traces, configuration, hashes |
| `results/run-<timestamp>.json.md` | Human-readable per-case summary |
| `results/run-<timestamp>.json.samples.jsonl` | Samples appended during execution |
| `results/latest.json` | In the caller's working directory; latest completed default-path run; not necessarily the full corpus |
| `benchmarks/results/` | Deliberately sanitized, version-controlled public examples |

`results/` is git-ignored. Earlier local full sweeps are recorded in `results/final-validation-all.json` (direct runtimes) and `results/pi-tools-all.json` (registered Pi tools); they are historical smoke runs, not the repeated README example. See [the validation history](docs/VALIDATION.md).

`--out=path.json` selects a new path and refuses overwrites. Do not publish raw local receipts directly: they may include absolute paths, configuration, or tool traces. Only sanitized examples belong under `benchmarks/results/`.

## Interpretation

- Validate complete values, call arguments/counts/statuses, dependencies, and specified concurrency.
- Preserve failures from every phase; any failure makes the cell ineligible for performance comparison.
- Use `coverage.commonTimingCases` for comparisons across all targets. The Markdown report separates declared policy limits from missing capabilities. Both remain in `counts.unsupported` for strict coverage; unexpected failures still count as invalid.
- The current corpus uses a local `str` binding in `string-length-1000` and exact UTF-8 byte sizes with grouped sums in the three source probes. Do not treat those four timings as identical workloads to the historical snapshot.
- Median/p95 use valid warm successes only. Expected errors and unsupported cases are not speed wins.
- `cold` means the first invocation of that case, **not process-cold**.
- Retain raw samples, source/fixture/config hashes, target versions, and timing boundaries.
- Generic clients time `callTool`; the Pi binding times root tool execution events. Do not pool incompatible lifecycle, transport, or security contracts into a universal speedup.

Nested tools are controlled in-memory fixtures, not real file I/O, production traffic, or LLM generation. Client modules are trusted host code; external effects, billing, and security depend on the chosen adapter.

[Methodology](docs/METHODOLOGY.md) · [Adapters](docs/ADAPTERS.md) · [Validation](docs/VALIDATION.md)

## Optional source-generation tasks

`npm run tasks` prints eight prompts without solutions. The existing `tasks.mjs` offline grader is an optional Pi/OpenCode utility, not a requirement for generic benchmarks. It makes no model requests and records generation time, tokens, and cost as `null`. [Task contract](docs/TASKS.md)

## Contribution and release policy

Distribution files are explicitly allowlisted; tests and CI configuration are not included. `npm test` also packs and extracts the real tarball, then executes all demo cases without dependencies or a lockfile. A missing bundled lockfile is recorded as a null hash, not silently treated as pinned dependencies. Use a source checkout and `npm ci` for locked Pi/OpenCode studies. Package publication is an explicit maintainer action; no CI workflow automatically publishes releases.

See [CONTRIBUTING.md](CONTRIBUTING.md) for development checks, [SECURITY.md](SECURITY.md) for trust boundaries and private reporting, [CHANGELOG.md](CHANGELOG.md) for release notes, and [the release checklist](docs/RELEASING.md) for maintainer-only publication steps.

All repository content must be in English, including documentation, comments, examples, fixtures, and public artifacts. Run `npm run check:language` before submitting changes. The automated gate detects Hangul; English-language review is still required.

The Pi SDK's transitive `brace-expansion` is explicitly overridden to **5.0.12** to address the previously disclosed denial-of-service advisories. Pi SDK is now pinned to **1.0.4**, whose package does not ship the override-blocking shrinkwrap from 1.0.0. Its coordinated Pi packages are also overridden to **1.0.4** to avoid incompatible caret-range upgrades; OpenCode CodeMode and Effect remain pinned at their earlier versions. Historical timings retain their original dependency hashes; new measurements are separate snapshots. Run `npm audit` for current advisories, and never expose these trusted-code integrations as a general-purpose service.

CI publishes only an allowlisted numeric demo-validation summary. Raw `results/` receipts are never uploaded as Actions artifacts.
