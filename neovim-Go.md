# neovim Go

## Settings

| Category        | Name                                                                                                                   |
| --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Language Server | [gopls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#gopls)                       |
| Debugger        | [vscode-go](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#go)                               |
| Debugger        | [delve](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#go-using-delve-directly)              |
| Linter          | [golangci_lint_ls](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#golangci_lint_ls) |
| Formatter       | gopls(gofmt)                                                                                                           |

## Compiling

```bash
mkdir hello-go
cd hello-go
```

```bash
# Optional
# You can keep the version of asdf.
asdf local golang <your version>
asdf local golangci-lint <your version>
```

```bash
go mod init hello-go
vi main.go
```

```go
package main

import "fmt"

func main() {
    fmt.Printf("Hello World.\n")
}
```

```bash
# Optional
# Build
go build
# Run
./hello-go
```

```bash
# Optional
# Build and Run (build files aren't output)
go run ./main.go
```

## Debugging

This sample use [nvim-dap-go](https://github.com/leoluz/nvim-dap-go).

```bash
vi main.go
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Debug` or `Debug (vscode-go)`
4. Stop at Breakpoint
5. `F10`: Step over
6. `F5`: Continue
7. Exit Debug

## Linting

```bash
vi main.go
```

```go
package main

import "fmt"

func hoge() {
    return
}

func main() {
    fmt.Printf("Hello World.\n")
}
```

Show the trouble window _(`leader x x`)_.

```bash
# Optional
# Also runnable on the command line
golangci-lint run
```

Linter can change settings (e.g. add `.golangci.yaml`).

See also: [golangcl-lint -- Configuration](https://golangci-lint.run/usage/configuration/).

## Formatting

**gofmt** is no configuration options.

See: [GitHub -- go issue](https://github.com/golang/go/issues/40028).

## Additional Information

See also: [go.nvim](https://github.com/ray-x/go.nvim).
