# Patches

This fork of [pglite-rs](https://github.com/Midwess/pglite-rs) carries the changes MailCraft needs
on top of a released version, one commit each, until they're upstream. MailCraft pins this branch
by commit in its `[patch.crates-io]`.

Base: `0.2.7` (`f1bf157`).

1. **Build with ruzstd 0.9.1.** The build scripts of `pglite-rs` and `pglite-rs-sys` unpack the
   engine and runtime archives with ruzstd `0.8`, every release of which RUSTSEC-2026-0344 covers;
   `0.9.1` is the first fixed one. It needs Rust 1.87, so the declared minimum moves from 1.85.

Two more commits make the branch usable as a git dependency. They are for this fork only and are
not proposed upstream:

2. **The engine's source submodule is left out.** Cargo fetches a git dependency's submodules,
   and this one is the whole PostgreSQL source at an SSH address. Only `native/build-*.sh` use it.
3. **The prebuilt engine crates come from crates.io.** In the repository the `pglite-rs-lib-*`
   crates hold no engine, so a build from git downloaded one in a build script. Depending on the
   published `0.2.7` crates by version gives the same engine a release build has.
