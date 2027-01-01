# cppalliance/.github

Shared GitHub Actions workflows and composite actions scoped to the Runvil repositories.

## Reusable workflow

- `.github/workflows/runvil-supply-chain.yml` — runs `cargo deny check`, shallow-fetched `cargo audit --no-fetch`, and an optional single-`rustls`-backend check (`aws-lc-rs` only).

```yaml
jobs:
  supply-chain:
    uses: cppalliance/.github/.github/workflows/runvil-supply-chain.yml@<sha>
    with:
      check-single-rustls: true
```

## Composite actions

- `.github/actions/runvil-ensure-cargo-tool` — checks whether a Cargo subcommand (and optional exact `--version`) is already on `PATH` before invoking `taiki-e/install-action`.
- `.github/actions/runvil-rust-audit` — maintains a shallow `RustSec/advisory-db` checkout (refetching only when `FETCH_HEAD` is older than `max-age-minutes`, default 60) and runs `cargo audit --no-fetch`.
- `.github/actions/runvil-detect-changes` — lists changed files using `gh api --paginate` on pull requests and a shallow `git fetch --depth=1` on pushes, avoiding `fetch-depth: 0`.
