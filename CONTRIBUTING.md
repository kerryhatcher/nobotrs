# Contributing to nobotrs

Thank you for helping. Please read the [code of conduct](CODE_OF_CONDUCT.md)
first.

## Set up

You need Rust 1.85 or newer and Python 3 for the acceptance scripts.

```sh
git clone https://github.com/kerryhatcher/nobotrs
cd nobotrs
cargo build --locked
```

## Verify your change

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
python3 scripts/acceptance.py --skip-package   # drop the flag before a release
```

CI runs the same checks, plus SARIF and evaluation baselines. See
[release measurements](docs/core-validation.md) and the
[handoff notes](HANDOFF.md).

## Rules for specific changes

- **Dictionary entries** keep their IDs, metadata and licensing, pass
  schema and regex validation, and include boundary and overlap tests.
  Dictionary data is CC BY-SA 4.0; see [NOTICE](NOTICE).
- **Voting thresholds or new default voting signals** need
  development and validation evidence, and a fresh independent assessment
  when test results informed the revision.
- **Claims** about accuracy must match the
  [final assessment](docs/evaluation/final-assessment.md). Do not describe
  findings as proof of authorship.

## Pull requests

1. Open or find an [issue](https://github.com/kerryhatcher/nobotrs/issues).
2. Branch from `main` and keep the change focused.
3. Add tests for new behavior and update the docs it touches.
4. Run the verification commands above, then open the pull request.
