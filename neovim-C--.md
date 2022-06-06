# Settings

| Category | Name |
| ------------ | -------- |
| LSP | clangd |
| Linter | cppcheck |
| Formatter | clang_fmt |

# Compile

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

# Debug

```bash
vi main.cpp
```

1. F9: Set Breakpoint
2. F5: Start Debug
  1. Input `a.out`
  2. <CR>: Confirm
  3.  Stop at Breakpoint
  4. F10: Step over
  5. F5: Continue
3. Exit Debug

# Linter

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

Show trouble window *(leader x x)*

# Formatter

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

Save or space f