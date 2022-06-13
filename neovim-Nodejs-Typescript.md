# neovim Nodejs Typescript

## Preparation

Please complete the following tasks:

[neovim Nodejs Javascript](https://github.com/Lamtea/dotfiles/wiki/neovim-nodejs-javascript).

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
eslint --init
    …
    ✔ Does your project use TypeScript? · Yes
    …
tsc --init
vi tsconfig.js
```

```javascript
/* Uncomment and Edit */
souceMap: true;
outDir: "dst";
```

```bash
mkdir src
vi src/main.ts
```

```typescript
const message = "Hello, World!";
console.log(message);
```

```bash
tsc
```

```bash
# Optional
# Run
node dst/main.js
```

## Debugging

```bash
vi src/main.ts
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Launch(node)`
4. Input `dst/main.js`
5. Stop at Breakpoint
6. `F10`: Step over
7. `F5`: Continue
8. Exit Debug
