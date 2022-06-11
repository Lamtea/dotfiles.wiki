# neovim Ruby on Rails

## Preparation

Please complete the following tasks:

[neovim Ruby](https://github.com/Lamtea/dotfiles/wiki/neovim-ruby).

## How to execute

```bash
mkdir hello-rails
cd hello-rails
```

```bash
# Optional
# You can keep the version of asdf.
asdf local ruby <your version>
```

```bash
bundle init
bundle config --local path vendor/bundle
vi GemFile
```

```gemfile
gem 'rails' # Uncomment
```

```bash
bundle install
```

```bash
bundle exec rails new . # say 'Y'
```

```bash
# Terminal 1
bundle exec rails s
```

```bash
# Terminal 2
curl 'http://localhost:3000'
```

`C-c` in Terminal 1.

## Coding

```bash
# Add controller
bundle exec rails g controller hello
vi app/controllers/hello_controller.rb
```

```ruby
def index
@hello = "Hello World"
render template: "hello/index"
end
```

```bash
# Add view
vi app/views/hello/index.html.erb
```

```html
<h1><%= @hello %></h1>
```

```bash
# Add routing
vi config/routes.rb
```

```ruby
get "hello", to: "hello#index"
```

```bash
# Terminal 1
bundle exec rails s
```

```bash
# Terminal 2
curl 'http://localhost:3000/hello'
```

`C-c` in Terminal 1.

## Debugging

[nvim-dap-ruby](https://github.com/suketa/nvim-dap-ruby) rais Not Supported Yet.

## Linting and Formatting

### Ruby

The same as the following:

See: [neovim Ruby -- Linting and Formatting](https://github.com/Lamtea/dotfiles/wiki/neovim-ruby#linting-and-formatting).

### eRuby

There are many settings:

See: [erb-lint](https://github.com/Shopify/erb-lint).

See also: [better-html](https://github.com/Shopify/better-html).
