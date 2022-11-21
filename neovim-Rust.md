# neovim Rust

## Settings

| Category        | Name                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| Language Server | [rust_analyzer](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#rust_analyzer)     |
| Debugger        | [vscode-lldb(codelldb)](<https://github.com/mfussenegger/nvim-dap/wiki/C-C---Rust-(via--codelldb)>)                  |
| Debugger        | [lldb-vscode(lldb)](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#ccrust-via-lldb-vscode) |
| Linter          | rust_analyzer(clippy)                                                                                                |
| Formatter       | rust_analyzer(rustfmt)                                                                                               |

```bash
rustup component add clippy
rustup component add rustfmt
```

## Compiling

```bash
cargo new hello-rust
cd hello-rust
```

```bash
cargo build
```

```bash
# Optional
# Run
./target/debug/hello-rust
```

```bash
# Optional
# Build and Run
cargo run
```

## Debugging

```bash
vi src/main.rs
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Debug (codelldb)` or `Debug (lldb)`
4. Input `a.out`
5. Stop at Breakpoint
6. `F10`: Step over
7. `F5`: Continue
8. Exit Debug

## Linting

```bash
vi src/main.rs
```

```rust
fn main() {
    let x = 3.1415;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

Show the trouble window _(`leader x x`)_.

```bash
# Optional
# Also runnable on the command line
cargo clippy
# And fix as much as possible
cargo clippy --fix
```

Linter can change settings (e.g. add `.clippy.toml`).

See also: [rust-clippy -- Configuration](https://github.com/rust-lang/rust-clippy#configuration).

## Formatting

```bash
vi .rustfmt.toml
```

```toml
tab_spaces = 2
```

```bash
vi src/main.rs
```

`:w` or `space f`.

```bash
# Optional
# Also runnable on the command line
cargo fmt
```

See also: [rustfmt -- Configuring Rustfmt](https://github.com/rust-lang/rustfmt#configuring-rustfmt).

## Additional Information

See also: [rust-tools.nvim](https://github.com/simrat39/rust-tools.nvim).
