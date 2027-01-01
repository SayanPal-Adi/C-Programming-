# C Programming

A small collection of C programs for learning and practicing the C language.


## Requirements

- macOS with Apple Clang available (install the Xcode Command Line Tools if needed)
- A terminal, such as the VS Code integrated terminal

Check that Clang is available:

```sh
clang --version
```

## Build and run

From the project directory, compile the program:

```sh
clang -Wall -Wextra -std=c11 1.hello.c -o 1.hello
```

Run the compiled program:

```sh
./1.hello
```

Expected output:

```text
Hello, World!
```

In VS Code, you can also build the active C file with **⌘⇧B** when the C/C++ build task is configured, then run the executable from the integrated terminal with `./1.hello`.

## Project files

| File | Purpose |
| --- | --- |
| `1.hello.c` | C source code for the Hello World program |
| `.gitignore` | Excludes compiled output and local/macOS build artifacts from Git |

## Contributing

Add new `.c` source files as you practice. Compile each program into an executable, then run it from the project directory using `./<executable-name>`.
