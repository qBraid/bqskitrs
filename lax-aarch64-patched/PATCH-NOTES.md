# Vendored lax 0.16.0 (aarch64 patch)

Source: the `lax` crate v0.16.0 from crates.io, part of the
[rust-ndarray/ndarray-linalg](https://github.com/rust-ndarray/ndarray-linalg)
workspace. License: MIT OR Apache-2.0 (see `license` in `Cargo.toml`;
copyright the ndarray-linalg developers).

## Why it is vendored

Upstream `lax` 0.16.0 fails to compile on linux-aarch64: the six
`as_ptr(&self)` helpers in `src/flags.rs` returned `*const i8`, assuming
`c_char` is signed. On aarch64 Linux `c_char` is unsigned, producing ~92
E0308 type mismatches against the LAPACK FFI signatures.

## Changes from the crates.io release

- `src/flags.rs`: six `as_ptr` return types changed from `*const i8` to
  `*const core::ffi::c_char` (portable on every target).

Wired in via `[patch.crates-io]` in the repository root `Cargo.toml`.
Drop this directory and the patch entry once upstream ships the fix.
