# neovim C++

## Settings

| Category        | Name                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| Language Server | [clangd](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#clangd)                   |
| Debugger        | [lldb-vscode(lldb)](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#ccrust-via-lldb-vscode) |
| Linter          | [null-ls(cppcheck)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#cppcheck)           |
| Formatter       | [null-ls(clang-format)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#clang_format)   |

## Compiling

```bash
mkdir hello-cpp
cd hello-cpp
vi main.cpp
```

```bash
vi .clang-format
```

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
```

```bash
vi main.cpp
```

```cpp
#include <iostream>

using namespace std;

int main() {
    cout << "Hello world." << endl;
    return 0;
}
```

```bash
g++ -g -Wall main.cpp
```

```bash
# Optional
# Run
./a.out
```

## Debugging

```bash
vi main.cpp
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Input `a.out`
4. Stop at Breakpoint
5. `F10`: Step over
6. `F5`: Continue
7. Exit Debug

## Linting

```bash
vi bad.cpp
```

```cpp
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
cppcheck --enable=all bad.cpp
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
vi main.cpp
```

`:w` or `space f`.

```bash
# Optional
# Also runnable on the command line
clang-format -i main.cpp
```

See also: [clang -- Clang-Format Style Options](https://clang.llvm.org/docs/ClangFormatStyleOptions.html).
