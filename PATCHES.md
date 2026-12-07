# Patches

This fork of [pglite-rs](https://github.com/Midwess/pglite-rs) carries the changes MailCraft needs
on top of a released version, one commit each, until they're upstream. MailCraft pins this branch
by commit in its `[patch.crates-io]`.

Base: `0.2.7` (`f1bf157`).

1. **Build with ruzstd 0.9.1.** The build scripts of `pglite-rs` and `pglite-rs-sys` unpack the
   engine and runtime archives with ruzstd `0.8`, every release of which RUSTSEC-2026-0344 covers;
   `0.9.1` is the first fixed one. It needs Rust 1.87, so the declared minimum moves from 1.85.
