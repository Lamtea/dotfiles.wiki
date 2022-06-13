# neovim Ruby

## Settings

| Category           | Name                                                                                                       |
| ------------------ | ---------------------------------------------------------------------------------------------------------- |
| Language Server    | [solargraph](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#solargraph) |
| Debugger           | [debug.rb](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#ruby)                  |
| Linter & Formatter | solargraph(rubocop)                                                                                        |
| Linter & Formatter | [null-ls(erb_lint)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#erb_lint) |

## Coding

```bash
mkdir hello-ruby
cd hello-ruby
```

```bash
# Optional
# You can keep the version of asdf.
asdf local ruby <your version>
```

```bash
# The root pattern for solargraph is 'Gemfile' or '.git'.
# 'git init' is also available.
bundle init
```

```bash
# Optional
# If you would like to run the test (this sample doesn't explain testing...).
bundle config --local path vendor/bundle
vi GemFile
```

```gemfile
# Optional
# 'nvim-dap-ruby' can use `bundle exec rspec`
gem 'rspec' # Add
```

```ruby
# frozen_string_literal: true

puts 'Hello World'
```

```bash
# Optional
# Run
ruby main.rb
```

## Debugging

This sample use [nvim-dap-ruby](https://github.com/suketa/nvim-dap-ruby).

```bash
vi main.rb
```

```ruby
# frozen_string_literal: true

binding.break # Add
puts 'Hello World'
```

1. `F5`: Start Debug
2. Select `debug current file`
3. Stop at Breakpoint
4. `F10`: Step over
5. `F5` : Continue
6. Exit Debug

## Linting and Formatting

```bash
vi main.rb
```

```ruby
    puts 'Hello World'
```

`:w` or `space f`.

Show the trouble window _(`leader x x`)_.

```bash
# Optional
# Also runnable on the command line
# Linting and Formatting
rubocop
# And safe fix
rubocop -a
# And unsafe fix
rubocop -A
```

Linter and Formatter can change settings (e.g. add `.rubocop.yaml`).

See: [RuboCop -- Configuration](https://docs.rubocop.org/rubocop/configuration.html).
