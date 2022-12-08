# neovim React

## Preparation

Please complete the following tasks:

[neovim Chrome TypeScript](https://github.com/Lamtea/dotfiles/wiki/neovim-chrome-typescript).

## Coding

```bash
npx create-react-app hello-react --template typescript
cd hello-react
```

```bash
# Optional
# You can keep the version of asdf.
asdf local nodejs <your version>
```

```bash
npm run build
```

## Debugging

This sample use [nvim-dap-vscode-js](https://github.com/mxsdev/nvim-dap-vscode-js).

```bash
# Terminal 1
npm run start
```

```bash
# Terminal 2
vi src/App.tsx
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Launch chrome (localhost:3000)`
4. Stop at Breakpoint
5. `F10`: Step over
6. `F5`: Continue
7. Close Chrome window
8. Exit Debug
9. `C-c` in Terminal 1.
