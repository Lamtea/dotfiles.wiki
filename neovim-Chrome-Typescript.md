# neovim Chrome TypeScript

## Preparation

Please complete the following tasks:

[neovim Nodejs TypeScript](https://github.com/Lamtea/dotfiles/wiki/neovim-nodejs-typescript).

## Coding

```bash
mkdir hello-chrome-ts
cd hello-chrome-ts
```

```bash
# Optional
# You can keep the version of asdf.
asdf local nodejs <your version>
```

```bash
npm init
    ...
npm i -D webpack webpack-cli webpack-dev-server typescript ts-loader prettier
npx eslint --init
    ...
    ✔ Does your project use TypeScript? · No / Yes
    ✔ Where does your code run? · browser
    ...
vi package.json
```

```json
"scripts": {
    "build": "webpack",
    "start": "webpack-dev-server",
},
"private": true
```

```bash
vi tsconfig.json
```

```json
{
  "compilerOptions": {
    "strict": true,
    "sourceMap": true,
    "target": "ES5",
    "module": "ES2015",
    "moduleResolution": "node",
    "lib": ["ESNext", "DOM"]
  }
}
```

```bash
vi webpack.config.js
```

```javascript
const webpack = require("webpack");

module.exports = {
  mode: "development",
  devtool: "source-map",
  plugins: [
    new webpack.SourceMapDevToolPlugin({
      moduleFilenameTemplate: "file:///[absolute-resource-path]",
    }),
  ],
  entry: "./src/app.ts",
  output: {
    path: `${__dirname}/public/js`,
    filename: "main.js",
  },
  module: {
    rules: [
      {
        test: /\.ts$/,
        use: "ts-loader",
      },
    ],
  },
  resolve: {
    extensions: [".ts", ".js", ".json"],
  },
  target: ["web", "es5"],
};
```

```bash
mkdir src
mkdir public
```

```bash
vi public/index.html
```

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Hello World!</title>
    <meta charset="utf-8" />
  </head>

  <body>
    <div id="hello"></div>
    <script src="js/app.js"></script>
  </body>
</html>
```

```bash
vi src/app.ts
```

```typescript
const hello = document.querySelector("#hello") as Element;
hello.innerHTML = "Hello World!";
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
vi src/app.ts
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Launch chrome (localhost:8080)`
4. Stop at Breakpoint
5. `F10`: Step over
6. `F5`: Continue
7. Close Chrome window
8. Exit Debug
9. `C-c` in Terminal 1.
