# neovim Chrome JavaScript

## Preparation

Please complete the following tasks:

[neovim Nodejs JavaScript](https://github.com/Lamtea/dotfiles/wiki/neovim-nodejs-javascript).

## Coding

```bash
mkdir hello-chrome-js
cd hello-chrome-js
```

```bash
# Optional
# You can keep the version of asdf.
asdf local nodejs <your version>
```

```bash
npm init
    ...
npx eslint --init
    ...
    ✔ Where does your code run? · browser
    ...
```

```bash
mkdir public
mkdir public/js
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
vi public/js/app.js
```

```javascript
let hello = document.querySelector("#hello");
hello.innerHTML = "Hello World!";
```

```bash
# Optional
# Run
npx live-server public
```

## Debugging

This sample use [nvim-dap-vscode-js](https://github.com/mxsdev/nvim-dap-vscode-js).

```bash
# Terminal 1
npx live-server public --no-browser
```

```bash
# Terminal 2
cd public # move to webroot
vi js/app.js
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Launch chrome (localhost:8080)`
4. Stop at Breakpoint
5. `F10`: Step over
6. Exit Debug
