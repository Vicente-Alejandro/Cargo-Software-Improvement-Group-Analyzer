<div align="center">

# cargo-sig

**Cargo Software Improvement Group Analyzer: local SIG ratings for Rust.**

[![crates.io version](https://img.shields.io/crates/v/cargo-sig?style=flat-square&color=b7410e)](https://crates.io/crates/cargo-sig)
[![Rust 1.85 or later](https://img.shields.io/crates/msrv/cargo-sig?style=flat-square&logo=rust&color=b7410e&label=rust)](#requirements)
[![License: MIT](https://img.shields.io/crates/l/cargo-sig?style=flat-square&color=0366d6)](./LICENSE)

Nine&nbsp;SIG&nbsp;guidelines · Churn&nbsp;×&nbsp;coverage&nbsp;hotspots · Markdown,&nbsp;HTML,&nbsp;PDF · 1–7&nbsp;star&nbsp;rating

</div>

---

## Overview

`cargo-sig` rates the maintainability of a Rust project on a 1–7 star scale, using the Software Improvement Group (SIG) guidelines and the project's Git history. It runs on your machine: no uploads, no account, no telemetry.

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

*(Output of `cargo sig -a` on this repository at v1.3.0, abridged: the closing tip line is cut. The `(=)` markers compare each value with the previous run.)*

Quick start, from the root of any Rust project with Git history:

```bash
cargo install cargo-sig --locked
cargo sig
```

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

Static analysis for Rust usually means a fast linter such as `clippy`, which looks at style and idioms, or a hosted service that needs your code uploaded. `cargo-sig` sits in between: it applies the [Software Improvement Group](https://www.softwareimprovementgroup.com/) maintainability model, the basis of ISO/IEC 25010 benchmarks, and cross-references it with a churn × coverage hotspot analysis in the spirit of Michael Feathers' *Working Effectively with Legacy Code* and Adam Tornhill's *Your Code as a Crime Scene*.

- **A published quality model.** Ratings follow SIG's published guidelines and ISO/IEC 25010 maintainability criteria, not a private score.
- **Churn-aware priorities.** Complexity is weighed against how often each file changes in Git, so the hotspots shown are the ones worth fixing first.
- **Native syntax trees.** `tree-sitter` parses the code in-process; there is no Node.js runtime to install.
- **Parallel analysis.** `rayon` spreads the parsing across all cores, which keeps large repositories fast.
- **Reports for every audience.** Markdown for pull requests, an offline HTML dashboard, and a print-ready PDF.
- **Zero configuration.** Run it in any Rust project; arguments are parsed by hand and the dependency list is short.

---

## Requirements

| Requirement | Version |
|---|---|
| Rust toolchain | 1.85 or later (edition 2024) |
| Git | Any recent version; the churn analysis reads `git log` |
| `cargo-llvm-cov` (optional) | Only for `-a` / `--auto-cov` |
| Chrome, Edge, Chromium or Brave (optional) | Only for `-p` / `--pdf` |

---

## Installation

The quick start above installs the published crate. To build from source instead:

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

Reports are written to `tools/cargo-sig/` inside the analysed project.

| Option | What it does |
|---|---|
| `-a`, `--auto-cov` | Generate test coverage with `cargo-llvm-cov` and include it in the rating |
| `-r`, `--report` | Write the Markdown report, `SIG_REPORT.md` |
| `-w`, `--html`, `--web` | Write the standalone HTML dashboard, `SIG_REPORT.html` |
| `-p`, `--pdf` | Write the PDF report, `SIG_REPORT.pdf`, through a headless browser |
| `--fail-below <1-7>` | Exit with code 1 when the final rating is below this value |
| `--format <format>` | `terminal` (default) or `json` |
| `-h`, `--help` | Print the options and exit |

Options can be combined in one run, for example all three reports with coverage:

```bash
cargo sig -a -r -w -p
```

A value for `--fail-below` that is not a number turns the gate off, and unknown arguments are ignored.

### Coverage

`-a` runs `cargo-llvm-cov`, shows a progress indicator while the tests run, and reads the resulting LCOV data, so there is no coverage file to manage by hand. Without `-a`, or when `cargo-llvm-cov` is not installed, the Test Coverage line reads `N/A` and says how to enable it.

---

## Reports

Every run, with or without report options, appends a line to the run history. The report options add their files next to it:

| File in `tools/cargo-sig/` | Contents |
|---|---|
| `.sig_history.md` | One line per run: time, commit, ratings, coverage, LOC, violations, duplication |
| `SIG_REPORT.md` | Markdown report, with the history table (`-r`) |
| `SIG_REPORT.html` | Offline HTML dashboard (`-w`) |
| `SIG_REPORT.pdf` | Print-ready PDF report (`-p`) |

### Terminal Summary

The default output, shown in the [Overview](#overview): violation counts, component balance, module coupling, the risk profile and the 1–7 star ratings. From the second run on, each value carries a marker comparing it with the previous run, such as `(=)`, `(+1)` or `(-2)`.

### Run History

`.sig_history.md` keeps the trajectory of the project over time. The Markdown, HTML and PDF reports turn it into a history table, with no external database.

### Markdown Report

`SIG_REPORT.md` uses GitHub-flavored tables and code blocks, with the change markers and the history table, ready to paste into a pull request or the project's docs.

### HTML Dashboard

`SIG_REPORT.html` is a single offline file, with no CDN, web fonts or tracking scripts:

- A dark theme with a radial score gauge and change badges on each metric card.
- Tabs for Overview (with the history table), Violations, Hotspots Matrix, Duplication Spans and Architecture.
- A **View Code** button that shows the exact source lines of each finding.

### PDF Report

`SIG_REPORT.pdf` is printed from the same dashboard by a local headless Chrome, Edge, Chromium or Brave. The print layout adds an audit header, starts each section on a new page and hides the interactive controls.

### JSON Output

`--format json` prints a JSON summary instead of the terminal summary: violation counts, component balance, coupling, hotspots, risk profile and ratings.

```bash
cargo sig --format json > sig-metrics.json
```

### Gitignore Protection

When a report option is used and `tools/cargo-sig/` is not in the project's `.gitignore`, `cargo-sig` asks before adding it. In a non-interactive run, such as CI, it leaves `.gitignore` unchanged.

---

## What Gets Measured

| Guideline | Target | What it checks |
|---|---|---|
| SIG 1: Short units | ≤ 15 lines per function | Long functions that should be split |
| SIG 2: Simple units | ≤ 5 branch points | Cyclomatic complexity: `if`, `while`, `for`, `loop`, match arms, `&&` and `\|\|` |
| SIG 3: Write code once | ≤ 3.0% duplication | Copied blocks, found by hashing syntax-tree blocks |
| SIG 4: Small interfaces | ≤ 4 parameters | Functions with too many parameters |
| SIG 5 and 6: Module coupling | Fan-out ≤ 5, no cycles | `use` dependencies and circular chains |
| SIG 7: Balanced components | ≤ 50% of LOC per module | No top-level folder dominates the codebase |
| SIG 8: System volume | Scaled LOC limits | Total functional lines against volume scales |
| SIG 9: Automated tests | Weighted coverage | Churn-weighted test coverage |
| Churn × coverage hotspots | Risk points × commits | Complex, often-changed files with low coverage |

---

## CI Quality Gate

`--fail-below <1-7>` makes the run exit with code 1 when the final rating is lower, which fails the CI job.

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
          fetch-depth: 0 # Full history, needed for the churn analysis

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
| `0` | The analysis finished, and the rating met `--fail-below` if it was set |
| `1` | The rating is below `--fail-below`, or the analysis stopped with an error (printed to stderr) |

---

## Contributing

Issues and pull requests are welcome in the [issue tracker](https://github.com/Vicente-Alejandro/Cargo-Software-Improvement-Group-Analyzer/issues). Before opening a pull request, run the same checks as CI:

```bash
cargo build
cargo test
cargo fmt -- --check
cargo clippy -- -D warnings
```

Release notes are in [CHANGELOG.md](./CHANGELOG.md), and [ROADMAP.md](https://github.com/Vicente-Alejandro/Cargo-Software-Improvement-Group-Analyzer/blob/main/ROADMAP.md) lists every milestone up to v1.3.0.

---

## License

This project is licensed under the [MIT License](./LICENSE).
