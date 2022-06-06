# Settings

| Category | Name |
| ------------ | -------- |
| LSP | rust_analyzer |
| Linter | rust_analyzer(clippy) |
| Formatter | rust_analyzer(rustfmt) |

```bash
rustup component add clippy
rustup component add rustfmt
```

# Compile

```bash
cargo new hello-rust
cd hello-rust
```

```bash
# Optional
# Build and Run
cargo run
```

```bash
RUSTFLAGS=-g cargo build
```

# Debug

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

# Linter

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

# Formatter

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

# Additional Information

See Also: [rust-tools.nvim](https://github.com/simrat39/rust-tools.nvim)