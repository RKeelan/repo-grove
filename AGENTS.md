# AGENTS.md

A Rust CLI tool for managing a collection of Git repositories.

See @README.md for configuration, usage, and build commands. CI checks formatting with `cargo fmt --all -- --check`.

## Releasing

- `cargo publish`: publish to crates.io
- `gh release create "v$(cargo metadata --no-deps --format-version 1 | jq -r '.packages[0].version')" --generate-notes`: tag and create a GitHub release

## Dependency Policy

All dependencies are pinned to exact versions (e.g., `serde = "1.0.210"`). Do not use version ranges (`^`, `~`, `>=`). Dependabot handles upgrades.
