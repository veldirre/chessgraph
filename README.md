# ChessGraph

ChessGraph is a standalone Rust library project for standard chess and
Chess960. Its intended users include chess workspaces and analysis tools.

**Status:** build environment only. The crate has no public API, chess
implementation, tests or third-party dependencies yet. It is not published.

## Scope

The planned library covers positions, move legality, lines, variations,
notation and observable chess facts. Applications own files, user data,
engine sessions and evaluations. Using the library should not require a
running application, a database or Python.

## Local checks

Use rustup with the toolchain specified in `rust-toolchain.toml`.
From the repository root:

```sh
cargo fmt --all -- --check
cargo build --locked
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --locked --no-deps
```

Open `target/doc/chessgraph/index.html` for the generated crate documentation.
At this stage a test run checks the harness only.

## License

[MIT](LICENSE)
