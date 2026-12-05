# Chasm Wiki

**Chasm** is a hand-coded compiled language loosely based on C and C++, with its own syntax, manual memory management, no libc, and x86-64 NASM output. **`cmc`** is its compiler, written in C.

For the language itself, read the [language specification](https://github.com/eliasglick1/Chasm/blob/master/docs/chasm_spec.md).

## Project Status

`cmc` is currently only a lexer: it turns a `.cm` file into a list of tokens, with clear errors. Parsing, checking, and code generation will come later.

## Pages

| Page | Contents |
| --- | --- |
| [Building and Running](Building-and-Running) | Prerequisites, `make` targets, Windows and WSL notes, command-line usage, and exit codes |
| [Lexer Design](Lexer-Design) | Rules that the lexer follows |
| [Keywords](Keywords) | All 70 keywords with a description, and how the lexer treats them |
| [Error Codes](Error-Codes) | `Error.0000` and on: message, exit code, and cause |
| [Test File Format](Test-File-Format) | How the `.cm` test files and their expected output blocks work |

## Quick Start

```
make debug
./cmc --tokens tests/chasm/hello_world.cm
```

On Windows, the executable is `cmc.exe`. Details are in [Building and Running](Building-and-Running).

## AI Assistance
 
View the [README](https://github.com/eliasglick1/Chasm#ai-assistance) for the statement on AI assistance, and how AI was used for no source code, only as a tool.