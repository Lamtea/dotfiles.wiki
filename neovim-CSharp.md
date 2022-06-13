# neovim CSharp

## Settings

| Category        | Name                                                                                                     |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| Language Server | [omnisharp](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#omnisharp) |
| Debugger        | [netcoredbg](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#dotnet)            |
| Linter          | omnisharp(roslyn-analyzers)                                                                              |
| Formatter       | omnisharp(dotnet-format)                                                                                 |

## Compiling

```bash
dotnet new console hello-cs
cd hello-cs
```

```bash
# Optional
# You can keep the version of asdf(if you want to use .net 6, stay with it).
asdf local dotnet-core <your version>
```

```bash
dotnet build
```

```bash
# Optional
# Run
dotnet run
```

## Debugging

### Default configuration

```bash
vi Program.cs
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Input `net6.0/hello-cs.dll`
4. Stop at Breakpoint
5. `F10`: Step over
6. Exit Debug

### .vscode/launch.json

**.vscode/launch.json** is possible to make it by opening the project root directory in **VSCode**.

[nvim-dap](https://github.com/mfussenegger/nvim-dap) load **.vscode/launch.json** by default.
And other debug adapters can do the same (need to set up the appropriate **.vscode/launch.json**).

```bash
mkdir .vscode
vi .vscode/launch.json
```

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": ".NET Core Launch (console)",
      "type": "coreclr",
      "request": "launch",
      "preLaunchTask": "build",
      "program": "${workspaceFolder}/bin/Debug/net6.0/hello-cs.dll",
      "args": [],
      "cwd": "${workspaceFolder}",
      "console": "internalConsole",
      "stopAtEntry": false
    }
  ]
}
```

```bash
vi Program.cs
```

1. `F9`: Set Breakpoint
2. `leader d c`: Show configurations
3. Input `coreclr: .NET Core Launch (console)`
4. Stop at Breakpoint
5. `F10`: Step over
6. Exit Debug

(`F6` : Run with the last configuration)

## Linting

Unlike **VSCode**, Linter and Formatter will not work without this setting.

```bash
vi omnisharp.json
```

```json
{
  "RoslynExtensionsOptions": {
    "enableAnalyzersSupport": true
  },
  "FormattingOptions": {
    "enableEditorConfigSupport": true
  }
}
```

```bash
vi Bad.cs
```

```cs
public class Bad
{
    public int GetNum()
    {
        return 1;
    }
}
```

Show the troule window _(`leader x x`)_.

See: [omnisharp-roslyn -- Configuration](https://githu.com/OmniSharp/omnisharp-roslyn#configuration).

See also: [roslyn-analyzers](https://github.com/dotnet/roslyn-analyzers).

See also: [Microsoft -- Overview of .NET source code analysis](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview).

## Formatting

```bash
vi .editorconfig
```

```editorconfig
[*.cs]
indent_size = 2
indent_style = space
```

```bash
vi Bad.cs
```

`:w` or `space f`.

```bash
# Option
# Also runnable on the command line
dotnet format
```

See: [Microsoft -- editorconfig](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files#editorconfig).

See also: [Roslyn team's editorconfig](https://github.com/dotnet/roslyn/blob/main/.editorconfig).

## Additional Information

See: [StyleCopAnalyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers).
