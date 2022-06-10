# neovim Checklist

- Is **Language Server** working?

  - Run `:LspInfo` in neovim

    ![image](https://user-images.githubusercontent.com/48638671/172024692-2a6057ca-8e30-4971-a4d5-aeda5f49dce3.png)

    - **Your installed LS** should be working _(works with a specific file type and root pattern)_
      - Please check the root pattern setting carefully. It will work only if one of the following is true.
        - e.g. See: [clangd](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#clangd) `root_dir`
      - See also: [plugins/lsp.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/lua/plugins/lsp.lua)
    - **null-ls** act as local Linter or Formatter _(works with all file types, run specific tools for each file type)_
      - See also: [plugins/null-ls.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/lua/plugins/null-ls.lua)
    - `ESC`: Close

  - Short cut key _(good to look for with WhichKey. e.g. press the `space` or `g` or `leader` key only once)_

    ![image](https://user-images.githubusercontent.com/48638671/172027001-d5ecc721-0f77-42e1-8f8d-6f2824e02fcc.png)

    - `space r`: Rename identifier on cursor _(lspsaga)_
      - `CR`: Confirm
      - `C-c`: Close
    - `gh`: Find definitions and references of symbol on cursor _(lspsaga)_
      - `o`: Open
      - `q`: Close
    - `leader l r`: Find references of symbol on cursor _(telescope)_
      - `CR`: Confirm
      - `ESC`: Close
      - See also: [plugins/fzf.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/lua/plugins/fzf.lua)

- Is **Completion** and **Snippet** working?

  ![image](https://user-images.githubusercontent.com/48638671/172025962-c66a6833-4c65-4395-b522-9521e7a18bff.png)

  - `TAB`, `S-TAB`, `C-n`, `C-p`: Select next/prev item
  - `CR`: Confirm
  - `C-e`: Close
  - See also: [plugins/completion.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/lua/plugins/completion.lua)

- Is **Linter** working?

  - Write bad code

    ![image](https://user-images.githubusercontent.com/48638671/172027289-0861712e-36c3-4814-bbc3-5ed557af0103.png)

  - Show list _(trouble)_

    ![image](https://user-images.githubusercontent.com/48638671/172027333-170d3020-7518-4ff7-a35a-dc22fc4a4a8d.png)

    - `leader x x`: Show trouble window
    - `C-h`, `C-j`, `C-k`, `C-l`: Move window
    - `h`, `j`, `k`, `l`: Select item
    - `q`: Close

- Is **Formatter** working?

  - `:w` or `space f`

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
    - `F4`: Disconnect
    - `F5`: Continue
    - `F9`: Set Breakpoint
    - `F10`: Step over
    - `F11`: Step into
    - `S-F11`: Step out
    - `space u`: Toggle show/close of dapui _(auto opening/closing)_
    - See also: [plugins/dap.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/lua/plugins/dap.lua)

- There may be language settings for each file type
  - See also: [ftplugin](https://github.com/Lamtea/dotfiles/tree/main/.config/nvim/ftplugin)
