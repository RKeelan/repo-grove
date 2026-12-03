# repo-grove

[![CI](https://github.com/RKeelan/repo-grove/actions/workflows/ci.yml/badge.svg)](https://github.com/RKeelan/repo-grove/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/repo-grove.svg)](https://crates.io/crates/repo-grove)

A Rust CLI tool for managing a collection of Git repositories.

## Installation

```bash
cargo install repo-grove
```

This installs the `grove` binary. It needs Git and the [GitHub CLI](https://cli.github.com/) (`gh`), signed in to your account.

## Configuration

Configuration is through environment variables:

- `GITHUB_PERSONAL_OWNER`: your GitHub username. It defaults to the maintainer's, so set it before running `grove index`.
- `SRC_ROOT`: the directory that holds your checkouts, grouped by owner (default `~/src`)
- `STATE_ROOT`: the directory for the index and the output of `grove ls` (default `repo-grove` in the platform's data directory)
- `REPO_INDEX_PATH`: the index file (default `repo-index.json` in the state directory)

## Commands

- `grove index`: build or refresh the repository index (discovers repos from GitHub, maps to local paths)
- `grove update`: fetch, pull, and report readiness for local checkouts
- `grove prune`: prune merged branches
- `grove ls prs|ci|issues`: list open Dependabot PRs, failing CI runs, or open issues
- `grove dependabot merge`: auto-merge open Dependabot PRs
- `grove api <endpoint>`: run a `gh api` call against indexed repos

## Development

- `cargo build`: build the project
- `cargo test`: run tests
- `cargo fmt`: format code
- `cargo clippy --all-targets -- -D warnings`: lint
- `cargo install --path .`: install the `grove` binary from source
