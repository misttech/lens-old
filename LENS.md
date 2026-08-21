# Lens

**Lens runs a real command, keeps its full output, and shows an AI coding agent the view of that output worth spending context on.**

```bash
lens git diff
lens cargo test
```

The name is the architecture. Lens does not summarize and does not delete — every byte the command produced is written to a content-addressed store and remains retrievable by handle. What Lens chooses is **which view enters the agent's context**, at what level of detail, within what token budget. Focus, not truncation.

Optimization target:

```text
minimum tokens
      +
maximum decision-relevant information
```

Implementation language: **Rust**. Single binary, minimal dependencies.

## Vocabulary

| Term | Meaning |
|---|---|
| **lens** | A named configuration — stage list, budget, rules — applied to a command. The unit of configuration and of sharing. |
| **view** | The rendered output at a given level. Levels 0–3, cheapest to raw. |
| **handle** | Content address of a stored run. Lets any view be re-derived without re-executing. |
| **elision** | Content outside the current view. Always announced, never lost. |
| **focus** | The act of re-rendering a stored run at a different level (`lens show <handle> --level 2`). |

Use these terms consistently in code, config, docs, and error messages.

---

## 1. Non-Negotiable Invariants

These are correctness properties. Violating any of them is a bug, not a tradeoff.

1. **Explicit invocation only.** Lens filters output only when invoked as `lens <cmd> [args...]`. It never installs symlinks into `PATH`, never intercepts commands it was not explicitly asked to run, and never sets environment variables that would cause nested processes to be filtered.
2. **Exit code fidelity.** The child's exit code is propagated unchanged. If the child is killed by a signal, replicate the shell convention (`128 + signum`).
3. **Stream separation.** stdout and stderr are captured and emitted separately. They are never merged.
4. **Elision is always announced.** If any content was removed, the output contains a machine-readable marker. A user config can decide *what* is removed; it can never decide *whether the caller is told*.
5. **Nothing is permanently lost.** Full raw output is written to a content-addressed store and retrievable by handle. This is what makes the name honest: a lens changes the view, never the subject. Any feature that would make output unrecoverable is rejected on principle.
6. **Passthrough on doubt.** Unknown command + unparseable output + any internal error ⇒ emit raw output, exit with the child's code. Lens failing must never break the user's command.
7. **No LLM in the default path.** Filtering is deterministic: parsers, regex, heuristics, ranking. No network calls, no model dependency.
8. **Line addressability is preserved.** When output contains `file:line` references, those references must remain correct in filtered output. Never renumber. Prefer eliding whole regions with a marker over rewriting line numbers.
9. **Logging never touches the child's streams.** All Lens diagnostics go to the log file or, for `LENS_DEBUG`, to stderr *after* the child's output has been flushed. Nothing Lens writes may be mistaken for command output.
10. **Logging never fails the run.** A full disk, an unwritable log directory, or a rotation error is swallowed and the command still succeeds.

---

## 2. Architecture

```text
lens git diff
      │
      ▼
┌─────────────┐
│  cli parse  │  split lens args from child argv
└─────────────┘
      │
      ▼
┌─────────────┐
│  resolve    │  find real binary (skip self), decide passthrough
└─────────────┘
      │
      ├── passthrough? ──► exec directly, inherit stdio, exit
      │
      ▼
┌─────────────┐
│  executor   │  spawn child, capture stdout/stderr, exit code, duration
└─────────────┘
      │
      ▼
┌─────────────┐
│  store      │  write raw output, compute handle
└─────────────┘
      │
      ▼
┌─────────────┐
│  pipeline   │  select stage list from config for (cmd, args)
└─────────────┘
      │
      ▼
┌─────────────┐
│  render     │  emit filtered output + elision markers
└─────────────┘
```

### Crate layout

```text
lens/
├── Cargo.toml
├── src/
│   ├── main.rs
│   ├── cli.rs            # arg splitting, subcommands
│   ├── resolve.rs        # PATH resolution, self-detection
│   ├── executor.rs       # spawn + capture
│   ├── store.rs          # content-addressed raw output store
│   ├── tokens.rs         # token estimation
│   ├── config/
│   │   ├── mod.rs        # load + merge layers -> ResolvedPipeline
│   │   └── schema.rs     # serde types
│   ├── pipeline/
│   │   ├── mod.rs        # Stage trait, Doc model, runner
│   │   ├── ansi.rs
│   │   ├── progress.rs
│   │   ├── dedupe.rs
│   │   ├── collapse.rs
│   │   ├── classify.rs
│   │   ├── rules.rs      # user-defined regex rules
│   │   ├── context.rs
│   │   ├── rank.rs
│   │   └── budget.rs
│   ├── adapters/
│   │   ├── mod.rs        # Adapter trait + registry
│   │   ├── git.rs
│   │   └── generic.rs
│   ├── render.rs
│   ├── log.rs            # structured logging + rotation
│   ├── plot.rs           # pipeline visualization (text/dot/json)
│   └── report.rs         # LENS_DEBUG output
├── benches/
│   └── pipeline.rs       # throughput/latency micro-benchmarks
├── bench/
│   ├── tasks/            # retention benchmark task suite
│   ├── runner.rs         # agent harness
│   └── results/          # committed baseline curves
└── tests/
    ├── fixtures/         # recorded raw command outputs
    └── golden/           # expected filtered outputs
```

### Dependencies

Keep the tree small. Approved:

- `regex` — required for rules and classification
- `serde` + `toml` — config parsing
- `anyhow` — error plumbing

Everything else needs justification. Explicitly **not** wanted: async runtimes, `clap` (hand-roll the arg split; it is ~50 lines and the parsing is unusual), tokenizer crates with model data blobs, plugin/WASM runtimes, `tracing`/`log` + subscriber stack (see §12 — the logger is ~150 lines and pulling in the ecosystem costs more than it saves here).

---

## 3. CLI Surface

```text
lens <command> [args...]      Run command, filter output
lens show <handle> [--level N] [--section NAME]
lens explain <handle>         Filtering report for a past run
lens stats [--since 7d] [--cmd git]
lens plot <command> [args...] [--handle H] [--format text|dot|json]
lens lenses [--show NAME]      List resolved lenses and their source file
lens config [--show] [--path]
lens logs [--tail N] [--level warn]
lens --version
```

Argument splitting rule: everything after the first non-flag token belongs to the child. `lens --budget 500 git diff --stat` ⇒ lens args `--budget 500`, child argv `["git", "diff", "--stat"]`. No lens flag may appear after the command name.

### Environment variables

| Var | Effect |
|---|---|
| `LENS_BUDGET` | Token budget for this invocation |
| `LENS_MODE` | `ai` (default) \| `raw` |
| `LENS_DEBUG` | `1` ⇒ emit filtering report on stderr |
| `LENS_CONFIG` | Override config file path |
| `LENS_STORE` | Override store directory |
| `LENS_LOG` | Level: `off` \| `error` \| `warn` \| `info` \| `debug` \| `trace` (default `info`) |
| `LENS_LOG_DIR` | Override log directory |

Env vars are read by Lens and **removed from the child's environment** before spawn. A nested `lens` (there should not be one, but scripts surprise you) must not inherit a budget.

---

## 4. Passthrough Detection

Before filtering, decide whether to filter at all. Emit raw and exit if **any** of:

- `LENS_MODE=raw`
- the resolved command is unknown to any adapter **and** output is under the passthrough floor (default 512 tokens — filtering small output is pure loss)
- argv contains a machine-readable output flag. Maintain a per-command list; start with:
  - git: `--porcelain`, `-z`, `--name-only`, `--name-status`, `--format`, `--pretty`, `--numstat`, `--raw`
  - generic: `--json`, `--output=json`, `--quiet`, `-q`
- the child is interactive (see below)
- any stage returns an error

### Interactive detection

If the child may take over the terminal (`git rebase -i`, `git add -p`, anything invoking `$EDITOR` or a pager), Lens must `exec` it with inherited stdio and never capture. Heuristics:

- argv contains `-i`/`--interactive`/`--patch` for known commands
- command is in a known-interactive denylist (`vim`, `less`, `top`, `ssh`, ...)
- stdin is a TTY **and** the command is in the "may prompt" list

When in doubt: passthrough.

Also force `git` into non-paging, non-color mode for captured runs by passing `--no-pager` / setting `GIT_PAGER=cat`, `TERM=dumb` in the child env.

---

## 5. Output Store

Content-addressed, so progressive disclosure is cheap and lossless.

```text
$XDG_CACHE_HOME/lens/runs/<handle>/
    meta.json      # argv, cwd, exit code, timestamp, duration, token counts
    stdout
    stderr
```

- `handle` = first 8 hex chars of a hash over `(argv, cwd, stdout, stderr)`. Use a small in-tree FNV-1a or SipHash from `std::hash` — do not pull in a crypto crate.
- Prune on write: keep the most recent N runs (default 200) or M bytes (default 64 MiB), whichever binds first.
- `lens show <handle>` re-runs the render stage at a different level against stored raw output. It does **not** re-execute the command.

---

## 6. Document Model

The pipeline operates on a structured document, not a string. This is what makes stages composable and what makes elision markers possible.

```rust
pub struct Doc {
    pub blocks: Vec<Block>,
    pub source: Stream,        // Stdout | Stderr
}

pub struct Block {
    pub id: BlockId,
    pub kind: Kind,
    pub lines: Vec<Line>,
    pub class: Class,          // set by classify stage
    pub score: f32,            // set by rank stage
    pub keep: Keep,            // Force | Normal | Drop
    pub elided: Option<Elision>,
}

pub struct Line {
    pub text: String,
    pub origin: usize,         // 1-based index in the raw stream — never mutated
}

pub enum Kind {
    Plain,
    Diff { file: String, hunk: Option<String> },
    TestResult { name: String, passed: bool },
    Diagnostic { file: String, line: u32, severity: Severity },
    Progress,
    Header,
}

pub enum Class {
    Error, Failure, Warning, Info, Progress, Success, Debug, Noise,
}

pub struct Elision {
    pub lines_removed: usize,
    pub reason: &'static str,
    pub rule: Option<String>,   // which config rule, if any
}
```

Rules for stages:

- A stage may **mark**, **merge**, **reorder**, or **annotate** blocks.
- A stage may not mutate `Line::origin` and may not rewrite text containing `file:line` references.
- Dropping a block means setting `keep = Drop` and recording an `Elision`. Actual removal happens once, in render.

```rust
pub trait Stage {
    fn name(&self) -> &'static str;
    fn apply(&self, doc: &mut Doc, ctx: &Ctx) -> Result<()>;
}
```

---

## 7. Stages

Implement in this order. Each is independently testable against fixtures.

### 7.1 `ansi`
Strip ANSI SGR and terminal control sequences. Also strip carriage-return overwrites (`\r` without `\n`): keep only the final state of an overwritten line.

### 7.2 `progress`
Drop progress indicators: lines matching percentage/spinner/bar patterns, download counters, `Compiling`/`Downloading` churn. Detection is pattern-based plus the `\r` signal from stage 7.1.

### 7.3 `dedupe`
Collapse consecutive identical lines to one, annotated with a count. Then detect repeated multi-line *blocks* (rolling hash over normalized line windows) and collapse those.

### 7.4 `collapse`
Collapse runs of same-outcome structured items. Requires `Kind::TestResult` or adapter-provided structure.

```text
941 tests passed
1 test failed: tests/auth.rs::test_refresh
```

Never collapse failures. Never collapse a passing item that is the only item.

### 7.5 `classify`
Assign `Class` per block. Generic signals: `error`, `failed`, `panic`, `exception`, `traceback`, `fatal`, `warning`, `deprecated`. Case-insensitive, word-boundary anchored. Adapter classification, when available, overrides generic.

Non-zero child exit code raises the floor: at least one block must be classified `Error`/`Failure`, otherwise the last N lines of stderr are force-kept. A failing command whose filtered output shows no failure is the worst possible bug.

### 7.6 `rules`
Apply user-configured regex rules (see §9). Runs after built-in classification so users can override it. Records the rule name in any `Elision` it produces.

### 7.7 `context`
For every block with `Class::Error | Failure`, force-keep N blocks before and after (default 3), plus the nearest preceding `Kind::Header`. Context is what makes an error actionable; budget pressure must not strip it.

### 7.8 `rank`
Score blocks in `[0,1]`:

```text
base by class:  Error 1.0 | Failure 1.0 | Warning 0.6 | Info 0.3
                Success 0.2 | Progress 0.05 | Debug 0.05 | Noise 0.0

modifiers:
  + adapter-supplied salience (e.g. diff churn in a source file)
  - path is generated/vendored (lock files, node_modules, target/, dist/, *.min.*)
  + block is referenced by another kept block (same file path)
  + block is in stderr and exit code != 0
```

### 7.9 `budget`
Estimate tokens; if under budget, done. Otherwise drop blocks by ascending score until the estimate fits, subject to:

- `Keep::Force` blocks are never dropped, even if that exceeds budget. Report the overrun instead.
- Dropping stops at the "irreducible core": all `Error`/`Failure` blocks plus their context. If that alone exceeds budget, emit it and report `budget_exceeded`.
- Every dropped block contributes to an aggregate `Elision` in render.

---

## 8. Token Estimation

```rust
pub trait TokenEstimator {
    fn estimate(&self, s: &str) -> usize;
}
```

Default implementation: heuristic, no model data. Approximate as `max(word_count * 1.3, byte_count / 4)`, with a correction for long runs of punctuation/hex (which tokenize poorly). Accuracy target: within 15% of a BPE tokenizer on CLI output. This is good enough for budget decisions and costs nothing.

Leave the trait in place for a future exact implementation; do not add a tokenizer dependency now.

---

## 9. Lenses (Configuration)

A **lens** is the named unit of configuration: which stages run, at what budget, with which rules. Lenses are what users write, share, and contribute. Making this the load-bearing noun means "write a lens for pytest" is the obvious way to extend the tool — a unit of sharing without a plugin runtime.

Merge order, later wins:

1. Built-in lenses
2. `$XDG_CONFIG_HOME/lens/config.toml`
3. `./.lens.toml` (walk up from cwd to repo root)
4. Environment variables
5. Command-line flags

```toml
[lens.default]
budget = 2000
stages = ["ansi", "progress", "dedupe", "classify", "rules", "context", "rank", "budget"]
context_lines = 3
passthrough_floor = 512

[lens.git]
match = "git"
budget = 4000

[lens."git-diff"]
match = "git diff"
budget = 6000
stages = ["ansi", "classify", "rules", "rank", "budget"]
adapter = "git"

[lens."cargo-test"]
match = "cargo test"
stages = ["ansi", "progress", "dedupe", "collapse", "classify", "context", "rank", "budget"]

# A lens may extend another rather than restating it
[lens."cargo-test-verbose"]
extends = "cargo-test"
budget = 12000
```

Selection: match on exact `cmd`, then `cmd + first subcommand`; most specific wins. A lens may be selected explicitly with `lens --use cargo-test-verbose cargo test`.

### Rules

Rules are the fine-grained layer inside a lens. Global rules apply to every lens; a lens may add its own.

```toml
[[rule]]
name = "keep-panics"
pattern = '(?i)panicked at'
action = "keep"

[[rule]]
name = "deprioritize-lockfiles"
pattern = '(package-lock\.json|Cargo\.lock|yarn\.lock)'
action = "weight"
weight = 0.05

[[lens."cargo-test".rule]]
name = "collapse-compiling"
pattern = '^\s+Compiling '
action = "collapse"
```

Rule actions: `keep` (force), `drop`, `collapse`, `weight`, `context = N`.

Every rule needs a `name`. It is not decorative — it is the attribution key in the debug report (§15) and in `lens plot`. A rule that eats output anonymously is a rule nobody can debug.

### Sharing

A lens is a self-contained TOML fragment, so distribution needs no infrastructure: paste it, commit `./.lens.toml` to a repo, or drop a file in `$XDG_CONFIG_HOME/lens/lenses/*.toml` (all files in that directory are loaded and merged at layer 2).

Project-local `.lens.toml` matters most. A monorepo's `cargo test` output profile is a property of that repo; committing the lens means the whole team and every agent working in it get the same view.

**No in-process plugins.** No WASM, no dylibs, no embedded scripting — these cost the single-binary, zero-dependency, sub-10ms properties that are the tool's actual advantage. If declarative rules are insufficient, the escape hatch is a subprocess stage:

```toml
[[rule]]
name = "custom"
action = "exec"
command = "./scripts/my-filter.sh"   # stdin -> stdout, must be line-preserving
```

Opt-in, documented as slow, and its output is still subject to elision marking. A user-supplied rule decides what leaves the view; it never decides whether the elision is announced.

---

## 10. Rendering

Filtered output goes to stdout/stderr as the child produced it, with elision markers inserted where blocks were removed.

```text
src/auth.ts      +121 -12
src/session.ts   +42 -19

[lens: 312 lines elided from 6 files · lens show a3f19c2b --level 2]
```

Marker requirements:

- One line, bracketed, prefixed `[lens:`
- Phrased as content *outside the view*, not content destroyed — wording matters, this is the tool's core claim
- Always includes the handle
- Always includes what was removed and how much
- Emitted even at `--level 3` if anything at all was dropped

The marker exists so that (a) the agent knows to ask for more, and (b) anything that naively pipes filtered output into another program fails loudly rather than silently processing truncated data.

### Progressive levels

| Level | Content |
|---|---|
| 0 | Summary only — counts, outcome, changed file count |
| 1 | Per-item summary — file list with stats, failing test names |
| 2 | Ranked detail — key hunks, failure tracebacks with context |
| 3 | Raw, unfiltered |

Default level is chosen by budget, not fixed. `lens show <handle> --level N` overrides.

---

## 11. Adapters

```rust
pub trait Adapter {
    fn matches(&self, argv: &[String]) -> bool;
    fn parse(&self, raw: &str, stream: Stream) -> Result<Doc>;
    fn render(&self, doc: &Doc, level: u8) -> Result<String>;
}
```

`generic.rs` is the fallback: line-based blocking with blank lines and indentation as separators. It must handle any command.

`git.rs` is the only structured adapter for MVP. Parse `status`, `diff`, `log`, `show`. Produce `Kind::Diff` blocks with file and hunk headers; preserve `@@` line numbers exactly.

Adapters are opt-in refinement, never a requirement. An unrecognized command still gets the full generic pipeline.

---

## 12. Logging

Two distinct things, do not conflate them:

- **Command log** — one record per Lens invocation. Structured, append-only, rotated. This is the data source for `lens stats` and for diagnosing "why was my output mangled last Tuesday."
- **Diagnostic log** — free-text internal events at a level. Same file, different record type.

Hand-roll it. No `tracing`, no `log` + `env_logger`. Requirements are narrow enough that a single module is smaller than the dependency surface.

```rust
pub enum Level { Off, Error, Warn, Info, Debug, Trace }

pub struct Logger { /* file handle, level, rotation policy */ }

impl Logger {
    pub fn init(cfg: &LogConfig) -> Self;      // never returns Err — degrades to Off
    pub fn event(&self, lvl: Level, msg: &str, kv: &[(&str, &str)]);
    pub fn run(&self, record: &RunRecord);     // the command log record
}
```

### Format

JSON Lines, one object per line. Machine-parseable without a dependency (hand-write the serializer for these two record types; `serde_json` is not worth pulling in for a fixed schema — but if `serde` is already in the tree for config, reusing it is acceptable).

```json
{"t":"2026-08-20T14:02:11Z","lvl":"info","type":"run","handle":"a3f19c2b","cmd":"git","argv":["git","diff"],"cwd":"/home/b/proj","exit":0,"dur_ms":8,"in_tok":18420,"out_tok":1743,"in_lines":1204,"out_lines":118,"lens":"git-diff","stages":["ansi","dedupe","rank","budget"],"dropped":{"ansi":412,"dedupe":891,"budget":203},"passthrough":false,"level":2}
{"t":"2026-08-20T14:02:11Z","lvl":"warn","type":"event","msg":"adapter parse failed, falling back to generic","cmd":"git","err":"unexpected hunk header"}
```

`RunRecord` is written for **every** invocation including passthrough — a passthrough with `"passthrough":true,"reason":"machine_readable_flag"` is exactly the record you need when someone reports that filtering "didn't work."

Never log command output content at `info` or below. At `trace`, log at most the first 200 bytes of each stream. Command output can contain secrets; the log is not the store.

### Rotation

Size-based with a generation count. No time-based rotation, no external logrotate dependency.

```text
$XDG_STATE_HOME/lens/logs/
    lens.log        # current
    lens.log.1      # previous
    lens.log.2
    ...
    lens.log.N
```

```toml
[log]
level = "info"
max_size_mb = 8      # rotate when current file exceeds this
max_files = 5        # keep N generations, delete beyond
```

Rotation algorithm, executed on open before the first write:

1. `stat` the current log. If under `max_size_mb`, open append and return.
2. Otherwise rename `lens.log.{N-1}` → `lens.log.N` descending, then `lens.log` → `lens.log.1`.
3. Delete any generation above `max_files`.
4. Create a fresh `lens.log`.

Concurrency: multiple `lens` processes can run at once. Take an advisory lock (`flock` on the log file) around the rename sequence. If the lock cannot be acquired within a short timeout, skip rotation and append anyway — an oversized log is strictly better than a lost write or a blocked command.

Every write is `O_APPEND` and followed by no explicit flush beyond line granularity. Do not `fsync`; the latency budget is ~10ms total and a log is not worth a disk round-trip.

### `lens stats`

Reads the command log (all generations) and aggregates:

```text
lens stats  --since 7d

runs                  2,927     passthrough  412 (14%)
input tokens         11.6M
output tokens         1.4M
reduction             87.9%
median overhead        6ms      p99  31ms

by command
  git diff      1,204   91.2%
  cargo test      316   94.8%
  rg              227   49.5%
  git status      215   80.8%

adapter fallbacks       18
budget exceeded          7
```

Report reduction in **output tokens only** and label it as such. Do not extrapolate to cost.

---

## 13. Benchmarking

Both benchmark types exist from the first commit. They are not a later phase.

### 13.1 Micro-benchmarks (`benches/pipeline.rs`)

Guards the latency invariant. Lens must be invisible in the workflow; the target is **<10ms wall overhead** on top of the child process for typical output, and the pipeline must be linear in input size.

Use `std::time::Instant` and a small hand-rolled harness — `criterion` is a large tree for what amounts to "run it 100 times and report percentiles." Measure per stage and end-to-end against `tests/fixtures/`:

```text
fixture                  bytes    stage       p50      p99
git_diff_large          412 KB    ansi       1.1ms    1.4ms
                                  dedupe     2.3ms    3.1ms
                                  rank       0.8ms    1.0ms
                                  budget     0.4ms    0.5ms
                                  total      4.9ms    6.2ms
```

CI fails on a >20% p50 regression against the committed baseline. Also assert no stage is worse than O(n log n) by running each fixture at 1x/4x/16x scale and checking the growth ratio.

### 13.2 Retention benchmark (`bench/`)

The differentiating artifact. Build the harness before building the clever filters, because it is the only thing that tells you whether a filter is clever or destructive.

**Task suite** (`bench/tasks/`). Each task is a directory:

```text
bench/tasks/fix-failing-test/
    task.toml       # repo pin (git URL + sha), prompt, budget sweep
    setup.sh        # apply the break, install deps
    verify.sh       # exit 0 iff the task was completed correctly
```

Tasks must have a **mechanically verifiable** success condition — a test that passes, a build that succeeds, a grep that matches. No LLM-judged rubrics; that reintroduces nondeterminism into the one thing that has to be trustworthy.

Start with eight tasks spanning the failure surface:

1. Fix a failing unit test (the failure is in a 900-line test log)
2. Fix a compile error (buried in cascading diagnostics)
3. Find where a symbol is defined in a large repo (`rg` heavy)
4. Summarize what changed on a branch (`git diff` heavy, includes a lockfile)
5. Resolve a merge conflict (`git status` + `git diff` heavy)
6. Locate the source of a runtime panic from a stack trace
7. Add a function following existing conventions (requires reading several files)
8. A task where the critical line is the **last** line of a 5,000-line output (naive-truncation trap)

**Runner** (`bench/runner.rs`). For each `(task, budget)` cell:

1. Fresh checkout at the pinned sha, run `setup.sh`
2. Run the agent with Lens at that budget, capped at a turn limit
3. Run `verify.sh`
4. Record the row

Budget sweep: `raw` (control), 100%, 50%, 25%, 10%, 5% of the raw token count.

**Metrics.** Record all of these; the headline is not the first one.

| Metric | Why |
|---|---|
| Task success | The only thing that actually matters |
| Total model tokens | Input + output across all turns — the real cost |
| Tool calls | Detects the compression-causes-more-turns failure |
| Turns to completion | Same, from the other side |
| Output tokens | The vanity metric; report it, don't lead with it |
| Wall time | Lens overhead plus extra round-trips |
| Lens overhead ms | From the command log |

The report is a curve, not a number:

```text
Budget    Output tok   Total model tok   Tool calls   Success
raw           18,400           118,000           12      100%
100%          18,400           118,000           12      100%
50%            9,000            71,200           12      100%
25%            5,000            48,900           13       99%
10%            2,000            31,400           14       98%
5%             1,000            26,800           17       91%
```

**The number to publish is the knee** — the budget at which success starts falling. "Lens holds 98% task success at 10% of raw output" is a claim nobody else in this space can make, and it is worth more than "90% reduction."

Nondeterminism: run each cell 3x minimum, report success as a rate with the spread. A single-run curve is noise.

**Regression gate.** Commit `bench/results/baseline.json`. Any PR that moves the knee in the wrong direction is a regression regardless of what it does to compression ratio. This is the rule that keeps the project honest — without it, every incentive points toward deleting more.

The retention benchmark is slow and costs API credits, so it does not run per-commit. Run it nightly and on any PR touching `pipeline/` or `adapters/`.

---

## 14. `lens plot`

Renders the filtering pipeline for a command so a human can see what will happen — or what did happen — without reading the config merge in their head.

```bash
lens plot git diff
```

Two modes, distinguished by whether a handle is supplied:

- **Dry mode** (no `--handle`): resolves config only. Shows which stages are selected, which config layer contributed each setting, and which rules match this command. **Does not execute the command.** This must be safe to run against `git push` or `rm`.
- **Trace mode** (`--handle H`): reads the stored run and annotates the same graph with real token/line counts per stage. Does not re-execute either.

### Dry output

```text
lens plot  cmd="git diff"

resolution
  lens           git-diff                     ./.lens.toml [lens."git-diff"]
  adapter        git                          (from lens)
  budget         6000 tokens                  ./.lens.toml [command."git diff"]
  context_lines  3                            builtin default
  passthrough    no
                 ↳ would passthrough if argv had: --porcelain -z --name-only …

pipeline
  ┌─ ansi                    builtin
  ├─ classify                builtin
  │    └─ rule: keep-panics                   ~/.config/lens/config.toml
  ├─ rules                   2 matching
  │    ├─ deprioritize-lockfiles  weight=0.05  ~/.config/lens/config.toml
  │    └─ drop-vendored          drop         ./.lens.toml [lens."git-diff"]
  ├─ context                 ±3 blocks
  ├─ rank                    builtin
  └─ budget                  6000 tokens

  disabled: progress, dedupe, collapse
            ↳ lens "git-diff" overrides the default stage list
```

The provenance column is the point. "Which file turned off dedupe for git diff" is the question this subcommand exists to answer, and it is the same question `LENS_DEBUG` cannot answer because debug only reports what ran.

### Trace output

```text
lens plot --handle a3f19c2b

  git diff                                    exit 0   8ms
  raw                                                  18,420 tok  1,204 ln
   │
   ├─ ansi          -412 ln    -1,890 tok  →  16,530 tok    792 ln
   ├─ classify       (marks only)              errors 3  warnings 8
   ├─ rules         -9,321 ln  -12,100 tok →   4,430 tok    471 ln
   │    └─ deprioritize-lockfiles  9,321 ln
   ├─ context        +21 forced                 4,430 tok    471 ln
   ├─ rank           (scores only)              median 0.31
   └─ budget        -203 ln    -2,687 tok  →   1,743 tok    118 ln
                                                 ▲
                                            under 6,000 budget

  reduction  90.5%     forced blocks kept: 21     budget exceeded: no
```

Bar widths are proportional to token count so the dominant consumer is visible at a glance. Use plain ASCII by default; box-drawing only when stdout is a TTY and `TERM` is not `dumb`.

### Formats

- `text` (default) — the above
- `dot` — Graphviz, for docs and for pipelines complex enough that the tree rendering stops helping
- `json` — the resolved pipeline as data, so the benchmark harness and tests can assert on config resolution without string-matching

### Why it earns its place

Three uses, all real:

1. **Debugging config.** The merge order in §9 is five layers deep. Without a way to print the resolved result, users will guess wrong and blame the filters.
2. **Trust.** A user deciding whether to raise a budget wants to see which stage is eating their output. The trace view answers that directly from stored data with no re-run.
3. **Development.** `--format json` gives the test suite a stable assertion target for config resolution, which is otherwise tested only indirectly through golden output.

Implementation note: dry mode must share the exact code path that a real run uses to resolve config and build the stage list. If `plot` has its own resolution logic, it will drift and become a liar. Resolution returns a `ResolvedPipeline` struct; the runner executes it and `plot` prints it.

---

## 15. Debug Report

`LENS_DEBUG=1` writes to stderr, after the child's output:

```text
lens report  handle=a3f19c2b  cmd="git diff"  exit=0  8ms

input             18,420 tokens   1,204 lines
output             1,743 tokens     118 lines
reduction            90.5%

removed by stage
  ansi                412 lines
  progress            204 lines
  dedupe              891 lines
  rules/deprioritize-lockfiles   9,321 lines
  budget              203 lines

preserved
  errors                   3
  warnings                 8
  forced by context       21
```

Per-rule attribution is required, not optional. A user must be able to see exactly which rule ate their output.

---

## 16. Testing

### Golden tests
`tests/fixtures/` holds recorded raw output (stdout, stderr, exit code) from real commands on real repos. `tests/golden/` holds expected filtered output per level. Every stage change must be reviewed as a golden diff.

Fixtures to record first: `git status` (clean, dirty, large), `git diff` (small, 5k-line, binary files, lockfile-heavy), `cargo test` (all pass, one fail, compile error), `pytest` (500 pass 1 fail), `npm test`, `rg` with many hits, `find` on a large tree.

### Property tests
- Exit code always matches the child's
- `origin` line numbers are strictly increasing and never mutated
- Any output shorter than raw contains at least one elision marker
- Forced blocks always survive budget pressure
- Passthrough mode is byte-identical to running the command directly
- `lens plot` (dry) never spawns a child process — assert on process count
- The `ResolvedPipeline` printed by `plot` equals the one the runner executes for the same argv and config

### Benchmarks
See §13. Both the micro-benchmark suite and the retention harness are part of the test story, not separate from it, and both gate CI.

---

## 17. MVP Scope

Ship this, nothing more:

- [ ] `lens <cmd>` execution with exit code and stream fidelity
- [ ] Passthrough detection (raw mode, machine-readable flags, interactive, small output)
- [ ] Content-addressed store + `lens show`
- [ ] `Doc` model + `Stage` trait + pipeline runner
- [ ] Stages: `ansi`, `progress`, `dedupe`, `classify`, `context`, `rank`, `budget`
- [ ] Heuristic token estimator
- [ ] Git adapter (`status`, `diff`, `log`)
- [ ] Generic adapter
- [ ] Lens resolution: five-layer merge, `extends`, `match` specificity
- [ ] Elision markers
- [ ] `LENS_DEBUG` report with per-stage attribution
- [ ] Logging: `RunRecord` per invocation, JSONL, size-based rotation
- [ ] `lens stats` over the command log
- [ ] `lens plot` dry + trace modes, sharing the runner's resolution path
- [ ] Built-in lenses: `default`, `git`, `git-diff`
- [ ] Golden test harness + first 8 fixtures
- [ ] Micro-benchmark suite with committed baseline + CI regression gate
- [ ] Retention harness + first 3 tasks, baseline curve committed

Build order note: the retention harness comes **before** `rank` and `budget`. Those two stages are where output gets deleted, and shipping them without a way to measure the damage is how this project fails. Three tasks and a crude curve beat eight tasks arriving after the filters are already tuned by vibes.

Deferred: `collapse` stage, test-runner adapters, user rules, subprocess stages, project-local config, retention tasks 4-8.

Explicitly out of scope, permanently: PATH symlink installation, LLM-based summarization in the default path, in-process plugin runtimes.

---

## 18. Known Failure Modes

Document these in the README; do not pretend they do not exist.

- **Agent forgets to invoke `lens`.** Explicit invocation is a correctness win and an adoption cost. Mitigate with an agent skill/instruction file, not with symlinks.
- **Permission allowlists.** `git status` may be pre-approved by the agent harness while `lens git status` prompts. Ship `lens init` to write allowlist entries for common agent configs.
- **Filtered output piped into a program.** Cannot be detected from inside Lens. Mitigated by loud markers, not prevented.
- **Output reduction ≠ cost reduction.** Prompt caching, prefix invalidation, and extra turns all interfere. Never claim a bill reduction from an output reduction number.
