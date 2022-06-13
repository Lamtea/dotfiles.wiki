# neovim PHP

## Preparation

Please complete the following tasks:

[nginx and PHP](https://github.com/Lamtea/dotfiles/wiki/nginx-and-php).

## Settings

| Category        | Name                                                                                                           |
| --------------- | -------------------------------------------------------------------------------------------------------------- |
| Language Server | [intelephense](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#intelephense) |
| Debugger        | [vscode-php-debug](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#php)               |
| Linter          | [null-ls(php)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#php)               |
| Formatter       | [null-ls(phpcsfixer)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#phpcsfixer) |

## Coding

```bash
mkdir hello-php
cd hello-php
touch composer.json # root_dir
vi index.php
```

```php
<?php

echo "Hello World！";
```

```bash
# Optional
# Terminal 1 
php -S localhost:8000
```

```bash
# Optional
# Terminal 2
curl 'http://localhost:8000'
```

If you try optional, `C-c` in Terminal 1.

## Debugging

```bash
# Terminal 1
php -S localhost:8000
```

```bash
# Terminal 2
vi index.php
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug

```bash
# Terminal 3
curl 'http://localhost:8000'
```

1. Stop at Breakpoint
2. `F5` : Continue
3. Exit Debug

`C-c` in Terminal 1.

See also: [vscode-php-debug -- Remote Host Debugging](https://github.com/xdebug/vscode-php-debug#remote-host-debugging)

## Formatting

See: [PHP Coding Standards Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer)
