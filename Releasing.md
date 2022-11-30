# Prerequisites

- [RubyGems](https://wiki.openstack.org/wiki/RubyGems)
  - [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator) - try `gem --user install github_changelog_generator`
- [The Rust toolchain](https://rustup.rs/)

# Releasing

Assuming you want to release the `1.0.0` version:

1. Set the version in `Cargo.toml` and `macros/Cargo.toml`
2. `github_changelog_generator --token YOUR_TOKEN_HERE -u CosmWasm -p cw-storage-plus --base CHANGELOG.md --future-release v1.0.0`
3. Commit the changes.
4. `(cd macros && cargo publish)`
5. Wait a few seconds after the publishing completed
6. `cargo publish`
4. `git tag v1.0.0`
5. `git push && git push --tags` (or create a PR instead of pushing directly to `main`)