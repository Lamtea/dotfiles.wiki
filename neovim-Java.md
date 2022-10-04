# neovim Java

## Settings

This sample use [nvim-jdtls](https://github.com/mfussenegger/nvim-jdtls).

| Category        | Name                                                                                                                              |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Language Server | eclipse.jdt.ls (see: `root_dir` [ftplugin/java.lua](https://github.com/Lamtea/dotfiles/blob/main/.config/nvim/ftplugin/java.lua)) |
| Library         | lombok                                                                                                                            |
| Debugger        | eclipse.jdt.ls                                                                                                                    |
| Linter          | gradle-errorprone-plugin                                                                                                          |
| Formatter       | [null-ls(google-java-format)](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md#google_java_format)    |

```bash
# Optional
sudo archlinux-java set <your version>
```

## Compiling

```bash
mkdir hello-java
cd hello-java
```

```bash
gradle init
    Select type of project to generate:
    1: basic
    2: application
    3: library
    4: Gradle plugin
    Enter selection (default: basic) [1..4] 2

    Select implementation language:
    1: C++
    2: Groovy
    3: Java
    4: Kotlin
    5: Scala
    6: Swift
    Enter selection (default: Java) [1..6] 3

    Split functionality across multiple subprojects?:
    1: no - only one application project
    2: yes - application and library projects
    Enter selection (default: no - only one application project) [1..2]

    Select build script DSL:
    1: Groovy
    2: Kotlin
    Enter selection (default: Groovy) [1..2]

    Generate build using new APIs and behavior (some features may change in the next minor release)?
    (default: no) [yes, no]
    Select test framework:
    1: JUnit 4
    2: TestNG
    3: Spock
    4: JUnit Jupiter
    Enter selection (default: JUnit Jupiter) [1..4]

    Project name (default: hello-java):
    Source package (default: hello.java):
```

```bash
# Optional
# Build
gradle build
# Run
gradle run
```

## Debugging

```bash
vi app/src/main/java/hello/java/App.java
```

1. `space C`: Run **JdtRefreshDebugConfig** command
2. `F9`: Set Breakpoint
3. `F5`: Start Debug
4. Select `Launch hello.java.App`
5. Stop at Breakpoint
6. `F10`: Step over
7. `F5`: Continue
8. Exit Debug

## Formatting

**google-java-format** performs formatting in [Google Java Style Guilde](https://google.github.io/styleguide/javaguide.html).

AOSP style can also be used.

See: [google-java-format](https://github.com/google/google-java-format).

```bash
# Optional
# Also runnable on the command line
google-java-format -i app/src/main/java/hello/java/App.java
# AOSP style
google-java-format -i -a app/src/main/java/hello/java/App.java
```

## Linting

```bash
vi app/build.gradle
```

```groovy
plugins {
  …
  id("net.ltgt.errorprone") version "<your version>" /* Add */
}
dependencies {
  …
  errorprone("com.google.errorprone:error_prone_core:<your version>")  /* Add */
}
```

```bash
vi app/src/main/java/hello/java/ShortSet.java
```

```java
package hello.java;

import java.util.HashSet;
import java.util.Set;

public class ShortSet {
  public static void main(String[] args) {
    Set<Short> s = new HashSet<>();
    for (short i = 0; i < 100; i++) {
      s.add(i);
      s.remove(i - 1);
    }
    System.out.println(s.size());
  }
}
```

```bash
gradle build
  ShortSet.java:11: Error: [CollectionIncompatibleType] Argument 'i - 1' should not be passed to this method;
  its type int is not compatible with its collection's type argument Short
```

See: [gradle-errorprone-plugin](https://github.com/tbroyer/gradle-errorprone-plugin).

See also: [error-prone](https://github.com/google/error-prone).
