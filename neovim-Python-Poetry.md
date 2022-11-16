# neovim Python Poetry

## Preparation

Please complete the following tasks:

[neovim Python](https://github.com/Lamtea/dotfiles/wiki/neovim-python).

## Create Project

```bash
mkdir hello-poetry
cd hello-poetry
```

```bash
# Optional
# You can keep the version of pyenv.
pyenv local <your version>
```

```bash
poetry init
    Package name [hello-poetry]:
    Version [0.1.0]:
    Description []:
    Author [<your email address>, n to skip]:  n
    License []:
    Compatible Python versions [^3.10]:
    Would you like to define your main dependencies interactively? (yes/no) [yes] no
    # You may select 'yes' and add the following 'pyproject.toml' packages
    Would you like to define your development dependencies interactively? (yes/no) [yes] no
    Do you confirm generation? (yes/no) [yes]
```

```bash
vi pyproject.toml
```

```toml
# Add
# It can be set during 'poetry init'.
[tool.poetry.dev-dependencies]
black = "^<your version>"
debugpy = "^<your version>"
flake8 = "^<your version>"
isort = "^<your version>"
pytest = "^<your version>"

# Optional
# Add
# The following settings are enabled by default(see: plugins/null-ls.lua).
[tool.isort]
profile = "black"
```

```bash
# Optional
# See below.
vi tox.ini
```

```ini
# Optional
# The following settings are enabled by default(see: plugins/null-ls.lua).
[flake8]
# Recommend matching the black line length (default 88),
# rather than using the flake8 default of 79:
max-line-length = 88
extend-ignore =
    # See https://github.com/PyCQA/pycodestyle/issues/373
    E203,
```

```bash
poetry config virtualenvs.in-project true
poetry install
# For python update
# poetry env use <your version>
# poetry run python -V
# For packages update
# poetry update
```

Why create **.venv**?
The reason is the following configurations:

[plugins/null-ls.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/lua/plugins/null-ls.lua).

```lua
-- e.g. black
null_ls.builtins.formatting.black.with({
    prefer_local = ".venv/bin",
}),
```

[plugins/dap.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/lua/plugins/dap.lua).

```lua
pythonPath = function()
    local cwd = vim.fn.getcwd()
    if vim.fn.executable(cwd .. "/.venv/bin/python") == 1 then
        -- poetry
        return cwd .. "/.venv/bin/python"
    else
        …
    end
end,
```

## Coding

```bash
vi main.py
```

```python
print("Hello World.")
```

```bash
# Optional
# Run
poetry run python main.py
```

## Debugging

The same as the following:

[neovim Python -- Debugging](https://github.com/Lamtea/dotfiles/wiki/neovim-Python#debugging).

## Linting & Formatting

```bash
# Use the version installed by poetry on the command line
poetry run flake8 main.py
poetry run black .
poetry run isort .
```
