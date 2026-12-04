# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.4](https://github.com/rust-lang/rustc-hash/compare/v2.1.3...v2.1.4) - 2026-12-04

### Other

- Xor the hash with its 15-bit rotation in the 32-bit finalizer
- Match the bytes test to the multiply_mix switch
- Restrict GitHub Actions token permissions
- Replace `dtolnay/rust-toolchain` with `rustup`
- Pin `actions/checkout` to 4.4.0 hash
- Fix pin comment for `release-plz/action`
- Check GitHub org to avoid failing on forks
- Add publish environment
- Configure trusted publishing via release-plz
# 2.1.3

- [Use derive_const to fix `feature = "nightly"` build](https://github.com/rust-lang/rustc-hash/pull/77)
- [Internally update to rand 0.9](https://github.com/rust-lang/rustc-hash/pull/64)

# 2.1.2

- [Refactor byte hashing to remove unreachable panic](https://github.com/rust-lang/rustc-hash/pull/65)

# 2.1.1

- Change the internal algorithm to better accomodate large hashmaps.
  This mitigates a [regression with 2.0 in rustc](https://github.com/rust-lang/rust/issues/135477).
  See [PR#55](https://github.com/rust-lang/rustc-hash/pull/55) for more details on the change (this PR was not merged).
  This problem might be improved with changes to hashbrown in the future.

## 2.1.0

- Implement `Clone` for `FxRandomState`
- Implement `Clone` for `FxSeededState`
- Use SPDX license expression in license field

## 2.0.0

- Replace hash with faster and better finalized hash.
  This replaces the previous "fxhash" algorithm originating in Firefox
  with a custom hasher designed and implemented by Orson Peters ([`@orlp`](https://github.com/orlp)).
  It was measured to have slightly better performance for rustc, has better theoretical properties
  and also includes a significantly better string hasher.
- Fix `no_std` builds

## 1.2.0 (**YANKED**)

**Note: This version has been yanked due to issues with the `no_std` feature!**

- Add a `FxBuildHasher` unit struct
- Improve documentation
- Add seed API for supplying custom seeds other than 0
- Add `FxRandomState` based on `rand` (behind the `rand` feature) for random seeds
- Make many functions `const fn`
- Implement `Clone` for `FxHasher` struct
