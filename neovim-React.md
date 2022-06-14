# neovim React

## Preparation

Please complete the following tasks:

[neovim Nodejs Javascript](https://github.com/Lamtea/dotfiles/wiki/neovim-nodejs-javascript).

[neovim Nodejs Typescript](https://github.com/Lamtea/dotfiles/wiki/neovim-nodejs-typescript).

## Settings

| Category        | Name                                                                                                              |
| --------------- | ----------------------------------------------------------------------------------------------------------------- |
| Language Server | [tsserver](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#tsserver)            |
| Debugger        | [vscode-chrome-debug](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#javascript-chrome) |
| Linter          | [null-ls(eslint)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#eslint-1)          |
| Formatter       | [null-ls(prettier)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#prettier)        |

## Coding

```bash
mkdir hello-react
cd hello-react
```

```bash
# Optional
# You can keep the version of asdf.
asdf local nodejs <your version>
```

```bash
npm init
  …
npm i -D webpack webpack-cli webpack-dev-server typescript ts-loader prettier
npm i -S react react-dom @types/react @types/react-dom
eslint --init
  …
  ✔ Which framework does your project use? · react
  ✔ Does your project use TypeScript? · Yes
  ✔ Where does your code run? · browser
  …
  ✔ Would you like to install them now? · Yes
  …
vi package.json
```

Add

```json
"scripts": {
    "build": "webpack",
    "start": "webpack-dev-server"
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
    "jsx": "react",
    "moduleResolution": "node",
    "lib": ["ES2021", "DOM"]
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
  entry: "./src/main.tsx",
  output: {
    path: `${__dirname}/public`,
    filename: "main.js",
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: "ts-loader",
      },
    ],
  },
  resolve: {
    extensions: [".ts", ".tsx", ".js", ".json"],
  },
  target: ["web", "es5"],
};
```

```bash
mkdir src
```

```bash
vi src/sub-component.tsx
```

```typescript
import * as React from "react";
import { useCallback, useState } from "react";

interface IProps {
  name: string;
}

export const SubComponent: React.VFC<IProps> = (props) => {
  const [count, setCount] = useState(0);
  const handleClick = useCallback(() => {
    console.log("Clicked");
    setCount(count + 1);
  }, [count]);

  return (
    <div>
      <h2>{props.name}</h2>
      <div>{count}</div>
      <button onClick={handleClick}>Add</button>
    </div>
  );
};
```

```bash
vi src/main.tsx
```

```typescript
import * as React from "react";
import * as ReactDOM from "react-dom";
import { SubComponent } from "./sub-component";

const App = () => (
  <div>
    <h1>Hello React!</h1>
    <SubComponent name="Counter" />
  </div>
);

ReactDOM.render(<App />, document.querySelector("#app"));
```

```bash
mkdir public
vi public/index.html
```

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Hello world</title>
    <style>
      body {
        background: #eee;
      }

      #app {
        display: flex;
        justify-content: center;
        align-items: center;
        text-align: center;
      }
    </style>
    <script defer src="main.js"></script>
  </head>

  <body>
    <div id="app"></div>
  </body>
</html>
```

```bash
npm run build
```

## Debugging

```bash
# Terminal 1
npm run start
```

```bash
# Terminal 2
vi src/sub-component.tsx
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug

Open `http://localhost:8080` in your browser then click the add button.

1. Stop at Breakpoint
2. `F10`: Step over
3. `F5`: Continue

`C-c` in Terminal 1.

1. Exit Debug
