# neovim Haskell

## Settings

| Category        | Name                                                                                                                             |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Language Server | [hls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#hls)                                     |
| Debugger        | [haskell-debug-adapter, haskell-dap, ghci-dap](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#haskell) |
| Linter          | hls(hlint), hlint(apply-refact)                                                                                                  |
| Formatter       | hls(fourmolu)                                                                                                                    |

**ghc** and **hls** must match the version that works.

You check version of **hls** installed by **nvim-lsp-installer** _(run `:LspInstallInfo` in nvim)_.

```bash
ghcup set ghc <your version>
ghcup set hls <the same version as nvim-lsp-installer> # if ghc is latest, you may get a warning
ghcup set stack <your version> # usually the latest is fine
stack install haskell-dap ghci-dap haskell-debug-adapter hlint apply-refact fourmolu
```

## Compiling

```bash
mkdir hello-haskell
cd hello-haskell
vi main.hs
```

```haskell
main = putStrLn "Hello World"
```

```bash
# Optional
# Build
ghc main.hs
# Run
./main
```

```bash
# Optional
# Build and Run (build files aren't output)
runghc main.hs
```

## Debugging

```bash
vi main.hs
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Stop at Breakpoint
4. `F10`: Step over
5. Exit Debug

## Linting

```bash
vi bad.hs
```

```haskell
hoge = do
    let x1 = concat (map toUpper ['a' .. 'z'])
        x2 = maybe "" id "abc"
    putStrLn "hoge"
```

Show the trouble window _(`leader x x`)_.

```bash
# Optional
# Also runnable on the command line
hlint bad.hs
# And fix
hlint --refactor --refactor-options='-i' bad.hs
```

Linter can change settings (e.g. add `.hlint.yaml`).

See also: [hlint -- Customizing the hints](https://github.com/ndmitchell/hlint/blob/master/README.md#customizing-the-hints).

## Formatting

```bash
vi fourmolu.yaml
```

```yaml
---
indentation: 2
```

```bash
vi bad.hs
```

`:w` or `space f`.

```bash
# Optional
# Also runnable on the command line
fourmolu -i bad.hs
```

See also: [fourmolu -- Configuration](https://github.com/fourmolu/fourmolu#configuration).
