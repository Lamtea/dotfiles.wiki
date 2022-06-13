# neovim Python

## Settings

| Category        | Name                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------ |
| Language Server | [pyright](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#pyright)   |
| Debugger        | [debugpy](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#python)             |
| Linter          | [null-ls(flake8)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#flake8) |
| Formatter       | [null-ls(black)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#black)   |
| Formatter       | [null-ls(isort)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#isort)   |

## Coding

```bash
mkdir hello-python
cd hello-python
```

```bash
# Optional
# You can keep the version of pyenv.
pyenv install <your version>
pyenv local <your version>
python -m pip install --upgrade pip
pip install debugpy
```

```bash
vi main.python
```

```python
print("Hello World.")
```

```bash
# Optional
# Run
python main.py
```

## Debugging

This sample use [nvim-dap-python](https://github.com/mfussenegger/nvim-dap-python).

```bash
vi main.py
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Select `Launch file`
4. Stop at Breakpoint
5. `F10`: Step over
6. Exit Debug

## Linting

```bash
vi main.py
```

```python
import os

print("Hello World.")
```

Show the trouble window _(`leader x x`)_.

```bash
# Optional
# Also runnable on the command line
flake8
```

Linter can change settings (e.g. add `tox.ini`).

See: [flake8 -- Configuration Locations](https://flake8.pycqa.org/en/latest/user/configuration.html#configuration-locations).

See also: [flake8-black -- Configuration](https://github.com/peterjc/flake8-black#configuration).

## Formatting

```bash
vi main.py
```

```python
import sys
import os

print(
    "Hello World."
)
```

`:w` or `space f`.

```bash
# Optional
# Also runnable on the command line
black .
isort .
```

Formatter can change settings (e.g. add `pyproject.toml`).

**black** takes the following stance.

> Pro-tip: If you're asking yourself "Do I need to configure anything?" the answer is "No".
> Black is all about sensible defaults.
> Applying those defaults will have your code in compliance with many other Black formatted projects.

See: [black -- Configuration](https://github.com/psf/black#configuration).

See: [isort -- Config Files](https://pycqa.github.io/isort/docs/configuration/config_files.html).

See also: [isort -- Black Compatibility](https://pycqa.github.io/isort/docs/configuration/black_compatibility.html).
