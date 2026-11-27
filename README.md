# neoterm

The Terminal for [NeoSymbian](https://github.com/NeoSymbian): `NEOTERM.EXE`, a neoui app that is also the Symbian
text console server (`!E32WindowServer`), so ESHELL and the 2010 text programs run in a window of the Rust UI (R6b).
Keys come from the system keyboard in its terminal mode (Esc, Tab and the arrows above the letters). Moved out of
NeoSymbian/neoui on 2026-11-27 (its history kept).

| Path | What | Licence |
|---|---|---|
| `crates/neoui-term` | `#![no_std]` text console model: the grid, cursor and control characters of a Symbian console window (the stock text window server's rules), host-tested | Apache-2.0 |
| `symbian/term` | `NEOTERM.EXE` 0xE0002003: the console server, ESHELL, the window (Slint, the neoui kit) | GPL-3.0 (links Slint) |

## Build

```sh
cargo fmt --all --check && cargo clippy --all-targets -- -D warnings && cargo test   # host
cargo build -p neoui-term --target thumbv7em-none-eabihf                             # the no_std check
cd symbian && cargo fmt --all --check && cargo arm --workspace && cargo clippy-arm --workspace -- -D warnings
```

For a ROM, copy `symbian/exes.txt`'s line and `symbian/target/armv8a-neosymbian-eabi/release/libneoterm.a` into
NeoSymbian/build's `rust/`. The pins (e32, Slint, neoui) must match neoui's `symbian/Cargo.toml`: one e32 and one
Slint per ROM. The UI server starts it by its key, `terminal` (neoui-proto `apps`); its UID stays in neoui's block.
