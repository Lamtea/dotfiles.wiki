# Settings

| Category | Name |
| ------------ | -------- |
| Langeage Server | rust_analyzer |
| Debugger | lldb-vscode(lldb) |
| Linter | rust_analyzer(clippy) |
| Formatter | rust_analyzer(rustfmt) |

```bash
rustup component add clippy
rustup component add rustfmt
```

# Compiling

```bash
cargo new hello-rust
cd hello-rust
```

```bash
cargo build
```

```bash
# Optional
# Build and Run
cargo run
```

```bash
# Optional
# Run
./target/debug/hello-rust
```

# Debugging

```bash
vi src/main.rs
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Input `target/debug/hello-rust`
4.  Stop at Breakpoint
5. `F10`: Step over
6. `F5`: Continue
7. Exit Debug

# Linting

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

Show the trouble window *(`leader x x`)*.

```bash
# Optional
# Also runnable on the command line
cargo clippy
# And fix as much as possible
cargo clippy --fix
```

Linter can change settings (e.g. add ` .clippy.toml`).

See Also : **[rust-clippy - Configuration](https://github.com/rust-lang/rust-clippy#configuration)**

# Formatting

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
rustfmt src/main.rs
```

See Also : **[rustfmt - Configuring Rustfmt](https://github.com/rust-lang/rustfmt#configuring-rustfmt)**

# Additional Information

See Also: **[rust-tools.nvim](https://github.com/simrat39/rust-tools.nvim)**