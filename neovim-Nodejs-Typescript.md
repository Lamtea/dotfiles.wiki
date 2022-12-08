# neovim Nodejs TypeScript

## Preparation

Please complete the following tasks:

[neovim Nodejs JavaScript](https://github.com/Lamtea/dotfiles/wiki/neovim-nodejs-javascript).

## Coding

```bash
mkdir hello-nodejs-ts
cd hello-nodejs-ts
```

```bash
# Optional
# You can keep the version of asdf.
asdf local nodejs <your version>
```

```bash
npm init
    …
npx eslint --init
    …
    ✔ Does your project use TypeScript? · Yes
    …
npx tsc --init
vi tsconfig.js
```

```javascript
/* Uncomment and Edit */
souceMap: true;
outDir: "dist";
```

```bash
mkdir src
vi src/main.ts
```

```typescript
const message = "Hello, World!";
function getMessage(): string {
  return message;
}
console.log(getMessage());
```

```bash
# Optional
# Run with javascript
npx tsc
node dist/main.js
# Run with typescript
ts-node src/main.ts
```

## Debugging

This sample use [nvim-dap-vscode-js](https://github.com/mxsdev/nvim-dap-vscode-js).

```bash
vi src/main.ts
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Launch file`
4. Stop at Breakpoint
5. `F10`: Step over
6. `F5`: Continue
7. Exit Debug
