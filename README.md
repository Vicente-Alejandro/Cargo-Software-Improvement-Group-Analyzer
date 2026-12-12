<div align="center">

# cargo-sig

**Local SIG maintainability ratings and Git-churn hotspots for Rust.**

[![crates.io version](https://img.shields.io/crates/v/cargo-sig?style=flat-square&color=b7410e)](https://crates.io/crates/cargo-sig)
[![Rust 1.85 or later](https://img.shields.io/crates/msrv/cargo-sig?style=flat-square&logo=rust&color=b7410e&label=rust)](#requirements)
[![License: MIT](https://img.shields.io/crates/l/cargo-sig?style=flat-square&color=0366d6)](./LICENSE)

Nine&nbsp;SIG&nbsp;guidelines · Churn&nbsp;×&nbsp;coverage&nbsp;hotspots · Markdown,&nbsp;HTML,&nbsp;PDF · 1–7&nbsp;star&nbsp;rating

</div>

---

## Overview

Cargo Software Improvement Group Analyzer (`cargo-sig`) scores a Rust repository's maintainability on a 1–7 star scale using Software Improvement Group (SIG) guidelines, `tree-sitter` syntax trees, and Git churn history. It runs locally on your workspace with no uploads, accounts, or telemetry.

```text
Cargo SIG - Running check...

Summary:
Total Functions: 205
Volume > 15 lines: 0
Interface > 4 params: 0
Complexity > 5 branches: 0
Code Duplication: 1.6% (=)

Component Balance:
  All components are balanced. [OK]

Module Coupling:
  70 external dependencies ignored.
  Fan-Out is healthy across all modules. [OK]
  No Circular Dependencies. [OK]

Risk Profile:
Moderate Risk: 0.0%
High Risk: 0.0%
Very High Risk: 0.0%

─────────────────────────────────────
Maintainability Rating:
  Code Health:   ★★★★★★★ (7 / 7) (=)
  Test Coverage: ★★★★★★☆ (6 / 7) [92.4% weighted] (=)
  System Volume: ★★★★★★★ (7 / 7) [Total: 1836 func LOC] (=)
  ──────────────────────────────
  Final Score:   ★★★★★★☆ (6 / 7) (=)
```

*(Output of `cargo sig -a` on this repository at v1.3.0, abridged: the closing tip line is cut. The `(=)` markers compare each metric against the previous run.)*

See [Installation](#installation).

---

## Table of Contents

- [Overview](#overview)
- [Why cargo-sig](#why-cargo-sig)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Reports](#reports)
- [What Gets Measured](#what-gets-measured)
- [CI Quality Gate](#ci-quality-gate)
- [Exit Codes](#exit-codes)
- [Contributing](#contributing)
- [License](#license)

---

## Why cargo-sig

Rust already has `clippy` for compiler-level style and correctness lints, while whole-codebase maintainability scoring usually requires uploading source code to a hosted platform. `cargo-sig` fills the local gap using the [Software Improvement Group](https://www.softwareimprovementgroup.com/) maintainability model (ISO/IEC 25010) combined with churn × coverage hotspot analysis.

- **Published quality model.** Scores unit volume, branching complexity, duplication, interface size, module coupling, component balance, codebase volume, and test coverage against published SIG thresholds.
- **Churn-weighted priorities.** Cross-references structural risk against `git log` change frequency so the top hotspots are the complex files you edit most often.
- **Native parallel parsing.** Parses Rust ASTs in-process with `tree-sitter` and `rayon`, keeping only five direct dependencies (`owo-colors`, `anyhow`, `tree-sitter`, `tree-sitter-rust`, `rayon`).
- **Longitudinal tracking.** Appends each run to `tools/cargo-sig/.sig_history.md` and prints deltas (`(=)`, `(+1)`, `(-2)`) without an external database.
- **Multi-format reports.** Emits terminal summaries, JSON, GitHub-ready Markdown, an offline HTML dashboard, and a print-ready PDF.

### Comparison with clippy

| Axis | cargo-sig | clippy |
|---|---|---|
| Scope | Whole-codebase structure, duplication, churn × coverage | Per-expression style, idioms, and bug lints |
| Output | 1–7 star rating, history deltas, Markdown/HTML/PDF/JSON | Compiler diagnostics and fix suggestions |
| Code edits | Strictly read-only on source files | Supports `--fix` rewrites |

Use `clippy` for compiler-level style, idiom, and bug lints; `cargo-sig` complements it with codebase-level maintainability and Git churn scoring.

### Non-Goals

- **Not a linter or formatter.** Measures structural maintainability and never modifies `.rs` files; use `clippy` and `rustfmt` for line-level diagnostics and formatting.
- **No hosted service or telemetry.** Runs locally on your workspace and never uploads source code or metrics.

---

## Requirements

| Requirement | Version |
|---|---|
| Rust toolchain | 1.85 or later (edition 2024) |
| Git | Any recent version (churn analysis reads `git log`) |
| `cargo-llvm-cov` (optional) | Required only for `-a` / `--auto-cov` |
| Chrome, Edge, Chromium, or Brave (optional) | Required only for `-p` / `--pdf` |

---

## Installation

> [!NOTE]
> Every run creates or appends to `tools/cargo-sig/.sig_history.md` inside the analyzed workspace (never modifies `.rs` files). Report flags write files in `tools/cargo-sig/` and prompt interactively to add that folder to `.gitignore`; `-a` also writes `coverage.lcov`. Remove generated artifacts with `rm -rf tools/cargo-sig` (and `coverage.lcov` if created).

Install from crates.io and run an analysis from the root of any Rust project with Git history:

```bash
cargo install cargo-sig --locked
cargo sig
```

### From source

```bash
git clone https://github.com/Vicente-Alejandro/Cargo-Software-Improvement-Group-Analyzer.git
cd Cargo-Software-Improvement-Group-Analyzer
cargo install --path . --locked
```

---

## Usage

```text
cargo sig [OPTIONS]
```

### Options

Report artifacts are written to `tools/cargo-sig/` inside the analyzed project.

| Option | Description |
|---|---|
| `-a`, `--auto-cov` | Generate `coverage.lcov` via `cargo-llvm-cov` and include coverage in the rating |
| `-r`, `--report` | Write the Markdown report to `tools/cargo-sig/SIG_REPORT.md` |
| `-w`, `--html`, `--web` | Write the standalone HTML dashboard to `tools/cargo-sig/SIG_REPORT.html` |
| `-p`, `--pdf` | Write `tools/cargo-sig/SIG_REPORT.pdf` via a local headless browser |
| `--fail-below <1-7>` | Exit with code `1` when the final star rating is below this threshold |
| `--format <format>` | Output format: `terminal` (default) or `json` |
| `-h`, `--help` | Print CLI options and exit |

Combine flags in a single pass—for example, coverage plus all three report formats:

```bash
cargo sig -a -r -w -p
```

A non-numeric `--fail-below` value disables the gate, and unrecognized flags are ignored.

### Coverage

If `coverage.lcov` already exists in the project root, `cargo-sig` reads it automatically. Passing `-a` runs `cargo llvm-cov --lcov --output-path coverage.lcov` when no `coverage.lcov` is present; without coverage data (or when `cargo-llvm-cov` is not installed), Test Coverage displays `N/A`.

---

## Reports

Every run appends one line to `.sig_history.md`; report flags write their outputs alongside it:

| File in `tools/cargo-sig/` | Contents |
|---|---|
| `.sig_history.md` | One row per run: timestamp, commit, ratings, coverage, LOC, violations, duplication |
| `SIG_REPORT.md` | GitHub-flavored Markdown report with violation tables and history (`-r`) |
| `SIG_REPORT.html` | Offline HTML dashboard with score gauge, tabs, and source viewer (`-w`) |
| `SIG_REPORT.pdf` | Print-formatted audit PDF rendered from the HTML dashboard (`-p`) |

### JSON Output

`--format json` writes a structured summary (violation counts, component balance, module coupling, top 5 hotspots, risk profile, and ratings) to stdout:

```bash
cargo sig --format json > sig-metrics.json
```

### Gitignore Protection

When `-r`, `-w`, or `-p` is used and `tools/cargo-sig/` is not ignored, `cargo-sig` prompts interactively before appending `tools/cargo-sig/` to `.gitignore`. In non-interactive environments (such as CI), `.gitignore` is left untouched.

---

## What Gets Measured

| Guideline | Target | What it checks |
|---|---|---|
| SIG 1: Short units | <= 15 lines per function | Long functions that should be split |
| SIG 2: Simple units | <= 5 branch points | Cyclomatic complexity (`if`, `while`, `for`, `loop`, match arms, `&&`, `\|\|`) |
| SIG 3: Write code once | <= 3.0% duplication | Cloned AST subtrees hashed across production code (`#[cfg(test)]` excluded) |
| SIG 4: Small interfaces | <= 4 parameters | Functions with wide parameter lists |
| SIG 5 and 6: Module coupling | Fan-out <= 5, no cycles | Internal `use` fan-out and circular module dependencies |
| SIG 7: Balanced components | <= 50% of LOC per folder | No single directory dominates the codebase |
| SIG 8: System volume | Scaled LOC tiers | Total functional LOC against SIG volume tiers |
| SIG 9: Automated tests | Weighted coverage | Churn-weighted line coverage from LCOV |
| Churn × coverage hotspots | Risk points × commits | Complex, high-churn files with low test coverage |

---

## CI Quality Gate

Use `--fail-below <1-7>` to fail a CI job when the final maintainability rating drops below your threshold:

```yaml
# .github/workflows/maintainability.yml
name: Maintainability Quality Gate

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  sig-gate:
    name: SIG Maintainability Gate
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Full history required for Git churn analysis

      - name: Install Rust toolchain
        uses: dtolnay/rust-toolchain@stable

      - name: Install cargo-sig
        run: cargo install cargo-sig --locked

      - name: Run Maintainability Gate
        run: cargo sig --fail-below 4
```

---

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | Analysis completed and met `--fail-below` (if set) |
| `1` | Final rating fell below `--fail-below`, or analysis stopped with an error on stderr |

---

## Contributing

Issues and pull requests are welcome in the [issue tracker](https://github.com/Vicente-Alejandro/Cargo-Software-Improvement-Group-Analyzer/issues). Before opening a pull request, run the CI checks (including the self-audit):

```bash
cargo build
cargo test
cargo fmt -- --check
cargo clippy -- -D warnings
cargo run --release -- sig --fail-below 5
```

Release notes live in [CHANGELOG.md](./CHANGELOG.md), and [ROADMAP.md](https://github.com/Vicente-Alejandro/Cargo-Software-Improvement-Group-Analyzer/blob/main/ROADMAP.md) tracks every milestone through v1.3.0.

---

## License

This project is licensed under the [MIT License](./LICENSE).
