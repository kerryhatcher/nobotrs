<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header.svg" alt="nobotrs: offline prose review and copyediting" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/kerryhatcher/nobotrs/actions/workflows/ci.yml"><img src="https://github.com/kerryhatcher/nobotrs/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <a href="https://github.com/kerryhatcher/nobotrs/releases/tag/v0.2.0"><img src="https://img.shields.io/badge/version-0.2.0-2563EB.svg" alt="Version 0.2.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <a href="https://www.rust-lang.org"><img src="https://img.shields.io/badge/rust-1.85%2B-orange.svg" alt="Rust 1.85 or newer"></a>
  <a href="https://github.com/kerryhatcher/nobotrs/issues"><img src="https://img.shields.io/github/issues/kerryhatcher/nobotrs.svg" alt="Open issues"></a>
</p>

**nobotrs** is an offline Rust CLI that reviews and copyedits English prose
for clarity, while keeping the author's facts, purpose and voice.

It gives located editing prompts, not authorship verdicts. Each finding says
what may trouble a reader, suggests an edit, and names good reasons to keep
the original. The default build makes no network requests and needs no keys
or model downloads.

<p align="center">
  <img src="assets/demo.svg" alt="Terminal session: nobotrs lint flags four word-level editing prompts in a short sample and exits with status 1" width="85%">
</p>

> [!IMPORTANT]
> **Authorship detection is not accurate enough to rely on.** nobotrs does
> not offer a human-or-bot verdict. Its detection signals are used
> internally as a check, and findings are for editing review only. See the
> [full assessment](docs/evaluation/final-assessment.md).

## ✨ Features

- **🔒 Offline by default.** Embedded dictionary, six deterministic backends,
  no network, no keys.
- **📝 Advisory `review`.** Editing prompts ranked by leverage, with reasons
  to keep the original.
- **✍️ Native `copyedit`.** Grammar, spelling, style and readability in one
  merged report, with American or British spelling.
- **🔁 `compare` drafts.** See which tells were removed, kept or added, and
  whether numbers, quotes, URLs and code survived.
- **🧾 `facts check`.** Catch a draft that says $4 million when the source
  says $8 million, with file, line and column.
- **🧭 CI-ready output.** JSON, SARIF 2.1.0, a pre-commit hook and a
  code-scanning workflow.
- **🤖 Portable agent skills.** Three skills for coding agents, installable
  with one command.

## 🚀 Quick Start

```sh
# 1. Install (Rust 1.85+)
cargo install --locked --git https://github.com/kerryhatcher/nobotrs --tag v0.2.0

# 2. Review a draft
nobotrs review draft.md --language en

# 3. Copyedit it, then confirm no facts changed
nobotrs copyedit draft.md --language en --dialect american
nobotrs compare draft.before.md draft.md --language en
```

## 📖 Table of Contents

- [Why nobotrs](#-why-nobotrs)
- [Installation](#-installation)
- [Usage](#-usage)
- [Command reference](#-command-reference)
- [Agent skills](#-portable-agent-skills)
- [Privacy and GPTZero](#-privacy-and-the-opt-in-gptzero-comparison)
- [Support](#-support)
- [Contributing](#-contributing)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

## 💡 Why nobotrs

Most "AI detectors" return a confident percentage that nobody can audit.
nobotrs takes the opposite stance. Its heuristics are inherited,
uncalibrated and openly reported as such. The tool keeps that honesty and
turns it into something useful: a copyeditor that points at specific
passages and leaves the decision to you.

Common vocabulary, uniform rhythm and em dashes occur in human prose, and
generated text can evade these rules. A clean result does not establish
human origin.

<details>
<summary>Measured results so far</summary>

- The independent assessment pilot recalled 0.019 of generated samples.
  General authorship qualification is **FAILED / not-qualified**.
- The 2026-11-21 offline owner-archive baseline flagged **0 of 28
  AI-drafted posts** (27 Clean, one inconclusive) and 0 of 15 human-labelled
  posts. These are development measurements, and the human posts are older
  and shorter. See the
  [baseline record](evaluation/baselines/owner-posts-v1-offline/run.json)
  and [provenance labels](evaluation/corpora/owner-posts-v1/manifest.json).
- Engineering gates for the default core, evaluation and integrations
  passed. See [release measurements](docs/core-validation.md).

</details>

## 📦 Installation

Rust 1.85 or newer is required.

<details open>
<summary>From a release tag</summary>

```sh
cargo install --locked --git https://github.com/kerryhatcher/nobotrs --tag v0.2.0
```

</details>

<details>
<summary>From a checkout</summary>

```sh
git clone https://github.com/kerryhatcher/nobotrs
cd nobotrs
cargo install --locked --path .
```

</details>

<details>
<summary>Optional build features</summary>

| Feature | What it adds |
|---------|--------------|
| `models` | Local evidence models; see [local models](docs/local-models.md) |
| `api-clients` | Opt-in GPTZero comparison, which sends text off-machine |

```sh
cargo build --release --features api-clients
```

</details>

## 🛠️ Usage

```sh
# Draft, edit and check sources
nobotrs review draft.md --language en
nobotrs copyedit draft.md --language en --dialect american
nobotrs compare draft.before.md draft.md --language en
nobotrs facts check draft.md --reference budget-notes.md

# Detection and linting
nobotrs detect README.md
printf 'delve leverage\n' | nobotrs lint - --format json
nobotrs lint docs/one.md docs/two.md --minimum-severity high
nobotrs analyze essay.txt --language en --format json

# Batch scan with SARIF for code scanning
nobotrs scan docs --format sarif > prose.sarif

# Read-only queries
nobotrs guide --format json
nobotrs ai-writing-guide
nobotrs config
```

Exit codes: `0` completed and unflagged, `1` actionable findings or a
flagged ensemble, `2` operational error or incomplete analysis, `3`
inconclusive. `review` is advisory and exits `0` when analysis completes.

## 🧰 Command reference

| Command | Purpose |
|---------|---------|
| `review` | Advisory editorial review, ordered by leverage |
| `copyedit` | Grammar, spelling, style and readability |
| `compare` | Diff two drafts: tells, metrics and hard facts |
| `facts check` | Compare labelled quantities and dates across sources |
| `lint` | Individual findings, gated by minimum severity |
| `detect` | Quorum across vocabulary, punctuation and burstiness |
| `analyze` | Raw metrics and typed backend outcomes |
| `scan` | Batch detection over `.txt`, `.md` and `.markdown` |
| `guide` | Print the canonical [writing brief](guidance/brief.md) |
| `ai-writing-guide` | Print the [AI writing field guide](docs/ai-writing-guide.md) |
| `config` | Show effective settings and where each came from |

Exit-code precedence, resource budgets, suppression, Markdown handling,
SARIF mapping and JSON schema are in the
[CLI reference](docs/cli-reference.md). Rules have stable IDs in the
[rule catalog](docs/rule-catalog.md), and settings are in
[configuration](docs/configuration.md).

## 🤖 Portable agent skills

| Skill | File | Purpose |
|-------|------|---------|
| `nobotrs` | `skills/nobotrs/SKILL.md` | CLI reference and exit-code semantics |
| `humanize-writing` | `skills/humanize-writing/SKILL.md` | Draft from notes, no binary needed |
| `review-writing` | `skills/review-writing/SKILL.md` | Revise with `review`, `copyedit`, `compare` |

```sh
npx skills add kerryhatcher/nobotrs --skill review-writing
```

The `nobotrs` skill needs the binary installed. The other two work with or
without it and fall back to their embedded guides.

## 🔐 Privacy and the opt-in GPTZero comparison

Nothing leaves your machine unless you build with `api-clients`, set
`GPTZERO_API_KEY` and pass `--gptzero`. Then the full analyzed text goes to
`api.gptzero.me`, and a notice with the character count prints to stderr
first. The result is informational and never changes the verdict or exit
status. See the [full details](docs/cli-reference.md#gptzero-comparison-opt-in).

## 💬 Support

- Questions and bugs: [open an issue](https://github.com/kerryhatcher/nobotrs/issues)
- Security reports: see [SECURITY.md](SECURITY.md)
- Release history: [CHANGELOG.md](CHANGELOG.md)

## 🤝 Contributing

Contributions are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) covers setup,
the verification commands and the evidence rules for dictionary and
threshold changes. Please follow the [code of conduct](CODE_OF_CONDUCT.md).

Run the tests with `cargo test --locked` before you open a pull request.

## 🙏 Acknowledgements

- [RAID](https://github.com/liamdugan/raid) and
  [HC3](https://github.com/Hello-SimpleAI/HC3) for the evaluation pilots.
- [GPTZero](https://gptzero.me) for the optional comparison API.
- [Contributor Covenant](https://www.contributor-covenant.org/) for the
  code of conduct.

## 📄 License

Code is [MIT](LICENSE). Dictionary data keeps its separate CC BY-SA 4.0
license; see [NOTICE](NOTICE) and [dictionary/LICENSE](dictionary/LICENSE).
