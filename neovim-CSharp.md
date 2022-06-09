# Settings

| Category | Name |
| ------------ | -------- |
| Language Server | omnisharp |
| Debugger | netcoredbg |
| Linter | omnisharp(roslyn-analyzers) |
| Formatter | omnisharp(dotnet-format) |

```bash
# Optional
# You can keep the version of asdf(if you want to use .net 6, stay with it).
asdf local dotnet-core <your version>
```

# Compiling

```bash
dotnet new console hello-cs
cd hello-cs
dotnet build
```

```bash
# Optional
# Run
dotnet run
```

# Debugging

```bash
vi Program.cs
```

1. `F9`: Set Breakpoint
2. `F5`: Start Debug
3. Input `net6.0/hello-cs.dll`
4.  Stop at Breakpoint
5. `F10`: Step over
6. Exit Debug

# Linting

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

Show the trouble window *(`leader x x`)*.

See: **[omnisharp-roslyn - Configuration](https://github.com/OmniSharp/omnisharp-roslyn#configuration)**.

See  also: **[roslyn-analyzers](https://github.com/dotnet/roslyn-analyzers)**.

See also: **[Microsoft - Overview of .NET source code analysis](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview)**.

# Formatting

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

See: **[Microsoft - editorconfig](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files#editorconfig)**.

See also: **[Roslyn team's editorconfig](https://github.com/dotnet/roslyn/blob/main/.editorconfig)**.

# Additional Information

See: [StyleCopAnalyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers)