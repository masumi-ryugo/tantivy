<!-- SPDX-License-Identifier: MIT -->
# `masumi-ryugo/tantivy-ferroflow` — FerroFlow fork line

This repository is the **FerroFlow** customisation line for
[Tantivy](https://github.com/quickwit-oss/tantivy). It is deliberately
independent from `masumi-ryugo/tantivy`, which is the customisation
line for [FerroSearch](https://github.com/abyo-software/ferrosearch).
The two forks share no commits, no branch names, and no feature
flags.

## Which fork are you looking at?

| Property                      | This fork (`tantivy-ferroflow`) | Sibling fork (`tantivy`)                     |
|-------------------------------|----------------------------------|-----------------------------------------------|
| Consumer                      | FerroFlow (Flink-SQL-compatible stream processor) | FerroSearch (Elasticsearch-style search engine) |
| Consumer path dep             | `ferro-flow/vendor/tantivy-local/` | `ferrosearch/vendor/tantivy-local/`         |
| Primary branch                | `ferroflow/main`                | `main` (upstream mirror) + `0.13.x` / `0.15.x` / `0.19.x` |
| Base version                  | Upstream `main` HEAD (currently `tantivy v0.26.0`) | Older stable release tags                 |
| Feature flags added           | **None** — default features only | `ferro-compress`, `quickwit`, `lz4-compression`, ... |
| Wrapper crate                 | `ferro-flow-tantivy-smoke` (probe only) | `crates/ferro-tantivy` (production wrapper) |

If you are considering opening a PR here, it should apply only to
FerroFlow's use of Tantivy. PRs that would benefit both FerroFlow and
FerroSearch should go to the upstream `quickwit-oss/tantivy` repository
instead.

## Branch layout

- `ferroflow/main` — the FerroFlow customisation branch. Currently a
  byte-identical copy of an upstream `main` commit
  (`4480cf0a987eabd56d94889342f6d6dbce81dda3`); customisations will
  land here once concrete FerroFlow connectors that need them are
  designed.
- `main` — upstream mirror. GitHub keeps this in sync with
  `quickwit-oss/tantivy`. **Do not commit here.** Sync into
  `ferroflow/main` via merge or rebase.

Other branches inherited from the upstream fork ancestor (`0.13.x`,
`0.15.x`, `0.19.x`, etc.) are historical and unused by FerroFlow.

## Contribution scope

FerroFlow accepts Tantivy's default features (`mmap`, `stopwords`,
`lz4-compression`, `columnar-zstd-compression`, `stemmer`) as-is. The
following flags are intentionally NOT consumed by FerroFlow, so PRs
that only touch them should target the upstream repository, not this
fork:

- `ferro-compress` — FerroSearch-specific.
- `quickwit` — Quickwit-specific.
- `compare_hash_only` — indexing-speed optimisation with a documented
  correctness risk that FerroFlow cannot defend.
- `failpoints` — test infrastructure.

For any customisation that goes onto `ferroflow/main`, please add a
short justification (link to the FerroFlow issue / commit that drives
the change) in the commit message so future syncs know why the
divergence exists.

## Sync workflow

The consumer (`ferro-flow/vendor/tantivy-local/`) tracks
`ferroflow/main` via git submodule. See
`ferro-flow/docs/tantivy-fork.md` for the sync steps FerroFlow uses
when it bumps to a newer `ferroflow/main` commit.

## Provenance

- **Fork created**: 2026-06-30
- **Created via**: `gh api -X POST /repos/quickwit-oss/tantivy/forks -f name=tantivy-ferroflow`
- **Initial `ferroflow/main` HEAD**: `4480cf0a987eabd56d94889342f6d6dbce81dda3` (upstream `main` at fork time, `tantivy v0.26.0`)
- **License**: MIT (inherited from upstream)
