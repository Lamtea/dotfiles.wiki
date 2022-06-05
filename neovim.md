# Hello world

| Item | Wiki |
|-------|--------|
| checklist | [neovim-checklist](https://github.com/Lamtea/dotfiles/wiki/neovim-checklist) |

## C

### Settings

| Category | Name |
| ------------- | ------------- |
| LSP | clangd |
| Linter | cppcheck |
| Formatter | clang_fmt |

### Compile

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

### Debug

```bash
vi main.c
```

1. F9: Set Breakpoint
2. F5: Start Debug
  1. Input `a.out`
  2. <CR>: Confirm
  3.  Stop at Breakpoint
  4. F10: Step over
  5. F5: Continue
3. Exit Debug

### Linter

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

Show trouble window *(leader x x)*

### Formatter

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

Save or space f
