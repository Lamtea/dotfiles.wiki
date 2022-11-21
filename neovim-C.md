# neovim C

## Settings

| Category        | Name                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| Language Server | [clangd](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#clangd)                   |
| Debugger        | [vscode-lldb(codelldb)](<https://github.com/mfussenegger/nvim-dap/wiki/C-C---Rust-(via--codelldb)>)                  |
| Debugger        | [lldb-vscode(lldb)](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#ccrust-via-lldb-vscode) |
| Linter          | [null-ls(cppcheck)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#cppcheck)           |
| Formatter       | [null-ls(clang-format)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#clang_format)   |

## Compiling

```bash
mkdir hello-c
cd hello-c
vi main.c
```

```bash
vi .clang-format
```

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
```

```bash
vi main.c
```

```c
#include <stdio.h>

int main() {
    printf("Hello World\n");
    return 0;
}
```

```bash
gcc -g -Wall main.c
```

```bash
# Optional
# Run
./a.out
```

## Debugging

```bash
vi main.c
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
vi bad.c
```

```c
void foo(int x) {
    int buf[10];
    buf[x] = 0;
    if (x == 1000) {
    }
}
```

Show the trouble window _(`leader x x`)_.

```bash
# Optional
# Also runnable on the command line
cppcheck --enable=all bad.c
```

Linter can change settings by your own custom .cfg file.

See also: [cppcheck -- using-your-own-custom-cfg-file](https://github.com/danmar/cppcheck/blob/main/man/manual.md#using-your-own-custom-cfg-file).

## Formatting

```bash
vi .clang-format
```

```yaml
BasedOnStyle: LLVM
IndentWidth: 2
```

```bash
vi main.c
```

`:w` or `space f`.

```bash
# Optional
# Also runnable on the command line
clang-format -i main.c
```

See also: [clang -- Clang-Format Style Options](https://clang.llvm.org/docs/ClangFormatStyleOptions.html).
