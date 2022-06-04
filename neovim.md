# Hello world by neovim

## Checklist

- Is **LSP** working?
  - Run `:LspInfo` on neovim

    ![image](https://user-images.githubusercontent.com/48638671/172024692-2a6057ca-8e30-4971-a4d5-aeda5f49dce3.png)

    - **Your installed LS** should be working *(works with a specific file type)*
      - See also: plugins/lsp.lua
    - **null-ls** act as local Linter or Formatter *(works with all file types)*
      - See also: plugins/null-ls.lua
    - ESC: Close
  - Short cut key *(good to look for with WhichKey. press the space or g or leader key only once)*

    ![image](https://user-images.githubusercontent.com/48638671/172027001-d5ecc721-0f77-42e1-8f8d-6f2824e02fcc.png)

    - space r: Rename  identifier on cursor *(lspsaga)*
      - CR: Confirm
      - C-c: Close
    - gh: Find definitions and references of symbol on cursor *(lspsaga)*
      - o: Open
      - q: Close
    - leader l r: Find references of symbol on cursor *(telescope)*
      - CR: Confirm
      - ESC: Close
      - See also: plugins/fzf.lua
- Is **Completion** and **Snipet** working?

  ![image](https://user-images.githubusercontent.com/48638671/172025962-c66a6833-4c65-4395-b522-9521e7a18bff.png)

  - TAB, S-TAB, C-n, C-p: Select next/prev item
  - CR: Confirm
  - C-e: Close
  - See also: plugins/completion.lua
- Is **Linter** working?
  - Write bad code

    ![image](https://user-images.githubusercontent.com/48638671/172027289-0861712e-36c3-4814-bbc3-5ed557af0103.png)

  - Show list *(trouble)*

    ![image](https://user-images.githubusercontent.com/48638671/172027333-170d3020-7518-4ff7-a35a-dc22fc4a4a8d.png)

    - leader x x: Show trouble window
    - C-h, C-j,C-k, C-l: Move window
    - h, j, k, l: Select item
    - q: Close
- Is **Formatter** working?
  - Save or space f
    - Before

      ![image](https://user-images.githubusercontent.com/48638671/172027514-3780cf1f-b034-408b-bf67-de3f20641bdb.png)

    - After

      ![image](https://user-images.githubusercontent.com/48638671/172027526-92ec1fca-b8e5-4c0f-b977-dcd61ff47fad.png)

- Is **Debugger** working?
  - Set Breakpoint

    ![image](https://user-images.githubusercontent.com/48638671/172028708-b153ff1f-ff68-47d5-a418-7f3b3839bbcb.png)

  - Stop at Breakpoint

    ![image](https://user-images.githubusercontent.com/48638671/172028734-b20d6911-9873-43a8-9663-e64cbe9138fc.png)

  - Shortcut Key
    - F4: Disconnect
    - F5: Continue
    - F9: Set Breakpoint
    - F10: Step over
    - F11: Step into
    - S-F11: Step out
    - space u: Toggle show/close of dapui *(auto opening/closing)*
    - See also: plugins/dap.lua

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
