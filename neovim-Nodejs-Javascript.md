# neovim Nodejs JavaScript

## Settings

| Category        | Name                                                                                                       |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| Language Server | [tsserver](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#tsserver)     |
| Debugger        | [vscode-js-debug](https://github.com/microsoft/vscode-js-debug)                                            |
| Linter          | [null-ls(eslint)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#eslint-1)   |
| Formatter       | [null-ls(prettier)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#prettier) |

## Coding

```bash
mkdir hello-nodejs-js
cd hello-nodejs-js
```

```bash
# Optional
# You can keep the version of asdf.
asdf local nodejs <your version>
```

```bash
npm init
    npm init
    package name: (hello-nodejs)
    version: (1.0.0)
    description:
    entry point: (index.js)
    test command:
    git repository:
    keywords:
    author:
    license: (ISC)
    Is this OK? (yes)
npx eslint --init
    ✔ How would you like to use ESLint? · problems
    ✔ What type of modules does your project use? · esm
    ✔ Which framework does your project use? · none
    ✔ Does your project use TypeScript? · No
    ✔ Where does your code run? · node
    ✔ What format do you want your config file to be in? · JavaScript
    ✔ Would you like to install them now? · Yes
    ✔ Which package manager do you want to use? · npm
```

```bash
vi main.js
```

```javascript
console.log("Hello World!");
```

```bash
# Optional
# Run
node main.js
```

Node packages can be installed locally or not.
The reason is the following configurations:

[plugins/null-ls.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/lua/plugins/null-ls.lua).

```lua
-- e.g. eslint
null_ls.builtins.diagnostics.eslint.with({
    prefer_local = "node_modules/.bin",
}),
```

## Debugging

This sample use [nvim-dap-vscode-js](https://github.com/mxsdev/nvim-dap-vscode-js).

```bash
vi main.js
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Launch file`
4. Stop at Breakpoint
5. `F10`: Step over
6. Exit Debug

## Linting

```bash
vi main.js
```

```javascript
let hoge = 1;
console.log("Hello World!");
```

Show the trouble window _(`leader x x`)_.

```bash
# Optional
# Also runnable on the command line
npx eslint main.js
# And fix
npx eslint --fix main.js
```

See: [eslint -- Configuration](https://github.com/eslint/eslint#configuration).

## Formatting

```bash
vi .prettierrc.js
```

```javascript
module.exports = {
  singleQuote: true,
};
```

```bash
vi main.js
```

`:w` or `space f`.

```bash
# Optional
# Also runnable on the command line
npx prettier --write main.js
```

See: [prettier -- Configuration](https://github.com/prettier/prettier/blob/main/docs/configuration.md).
