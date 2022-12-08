# neovim React from scratch

## Preparation

Please complete the following tasks:

[neovim Chrome TypeScript](https://github.com/Lamtea/dotfiles/wiki/neovim-chrome-typescript).

## Coding

```bash
mkdir hello-react-scratch
cd hello-react-scratch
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
npx eslint --init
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
    "jsx": "react",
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

export const SubComponent = (props: IProps) => {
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
import { createRoot } from "react-dom/client";
import { SubComponent } from "./sub-component";

const App = () => (
  <div>
    <h1>Hello React!</h1>
    <SubComponent name="Counter" />
  </div>
);

const container = document.querySelector("#app") as Element;
const root = createRoot(container);
root.render(<App />);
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

This sample use [nvim-dap-vscode-js](https://github.com/mxsdev/nvim-dap-vscode-js).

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
3. Select `Launch chrome (localhost:8080)`
4. Push `Add` button on Chrome
5. Stop at Breakpoint
6. `F10`: Step over
7. `F5`: Continue
8. Close Chrome window
9. Exit Debug
10. `C-c` in Terminal 1.
