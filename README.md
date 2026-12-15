# timer

A simple timer web app written in Rust with [Leptos](https://leptos.dev/). It uses a `setInterval` callback in a client-side rendered (CSR) app that compiles to WebAssembly. It is based on the Leptos `timer` example.

## Requirements

- Rust with the `wasm32-unknown-unknown` target
- [Trunk](https://trunkrs.dev/)

```sh
rustup target add wasm32-unknown-unknown
cargo install trunk
```

## Run

```sh
trunk serve --open
```

The toolchain is pinned in `rust-toolchain.toml`.

## Note on `Makefile.toml`

`Makefile.toml` extends shared task files from `../cargo-make/`, which only exist in the upstream Leptos examples repository. The `cargo make` tasks will not work in this standalone repo. Use `trunk` directly.
