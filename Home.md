Welcome to the telex-tui wiki!

  How to Do a Release

  Pre-Release

  1. Update version numbers in Cargo.toml (workspace version) and crates/telex/Cargo.toml (telex-macro dependency version)
  2. Run checks:
  cargo test --all
  cargo clippy --all-targets --all-features -- -D warnings
  cargo build --release --examples
  3. Verify package contents:
  cargo package --list -p telex-macro
  cargo package --list -p telex-tui
  4. Commit and push:
  git add -A
  git commit -m "Bump version to X.Y.Z"
  git push origin main

  Publish

  Publish telex-macro first (it's a dependency of telex-tui):

  cargo publish -p telex-macro
  # Wait ~30s for crates.io to index it
  cargo publish -p telex-tui

  Tag the Release

  git tag vX.Y.Z
  git push origin vX.Y.Z

  Optionally create a GitHub release from the tag: Releases → Draft a new release → Choose the tag → Add release notes.

  Verify

  - https://crates.io/crates/telex-tui — shows new version
  - https://docs.rs/telex-tui — builds successfully (5-10 min)
  - Test fresh install:
  cargo new test-telex && cd test-telex
  cargo add telex-tui

  If Something Goes Wrong
  ┌────────────────────────────────┬────────────────────────────────────────────────────────────┐
  │            Problem             │                            Fix                             │
  ├────────────────────────────────┼────────────────────────────────────────────────────────────┤
  │ Publish fails                  │ Check deps resolve, package < 10MB                         │
  ├────────────────────────────────┼────────────────────────────────────────────────────────────┤
  │ "crate not found: telex-macro" │ Wait 30s for indexing, retry                               │
  ├────────────────────────────────┼────────────────────────────────────────────────────────────┤
  │ docs.rs build fails            │ Check build log at https://docs.rs/crates/telex-tui/builds │
  ├────────────────────────────────┼────────────────────────────────────────────────────────────┤
  │ Critical bug published         │ cargo yank --vers X.Y.Z -p telex-tui, publish X.Y.(Z+1)    │
  └────────────────────────────────┴────────────────────────────────────────────────────────────┘
