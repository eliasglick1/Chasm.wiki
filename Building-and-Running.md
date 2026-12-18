# Building and Running

## Prerequisites

| Tool | Needed for | Notes |
| --- | --- | --- |
| C compiler with C11 support (`gcc` recommended) | Building `cmc` | The Makefile uses `gcc` with `-std=c11 -Wall -Wextra` |
| `make` | Running the Makefile | On Windows, use `mingw32-make` |
| NASM | Later stages of the compiler | `cmc` does not yet emit assembly code, so it is not needed as of now |

### Windows
Install MSYS2 and its UCRT64 toolchain (`gcc`, `mingw32-make`). Keep `C:\msys64\usr\bin` on your `PATH`, because `mingw32-make` runs its recipes through MSYS2's `sh`, and `rm` has to be available there.

MSYS2 UCRT64 `gcc` ships no libasan, so **there are no sanitizers on Windows**. Run `make debug` under WSL (or Linux) when you want AddressSanitizer and UndefinedBehaviorSanitizer.

## Make Targets

| Command | Output |
| --- | --- |
| `make check` | Syntax-checks every header and source file with `-fsyntax-only`. This is the default target. |
| `make debug` | Debug build (`-O0 -ggdb`) with the strict warnings. On Linux it also adds `-fsanitize=address,undefined,leak`, and on macOS `address,undefined`. |
| `make release` | Optimized build (`-O2`) |
| `make clean` | Removes `.gch` files and the `cmc` / `cmc.exe` executables |
 
Strict builds use `-Wshadow -Wformat=2 -Wundef`, and `-Werror` is on by default. To turn warnings-as-errors off for one build, pass `USE_WERROR=0`, e.g. `make debug USE_WERROR=0`.
 
The executable is `cmc` on Linux and macOS and `cmc.exe` on Windows.]\

## Running
 
```
cmc [--tokens|-t|--help|-h|--ast|-p] <file>
```
 
| Invocation | Result |
| --- | --- |
| `cmc file.cm` | Lexes the whole file silently. Lexer errors are still reported. On success it prints `Chasm compilation completed successfully (exited with code 0)`. |
| `cmc --tokens file.cm` or `cmc -t file.cm` | Prints every token as it is lexed, then the success line |
| `cmc file.cm --tokens` | Same as above. The flag can come before or after the file name. |
| `cmc` or `cmc --tokens` (no file) | Prints the usage line |
| `cmc --other file.cm` | Any other argument starting with `-` prints the usage line |
| `cmc a.cm b.cm` | The last file name given is the one used |
| `cmc --help` or `cmc -h` | Explicit way to print usage line |
| `cmc --ast` or `cmc -p` | Print the AST of the given file |
 
Because tokens are printed as they are lexed when using `--tokens`, a file with a fatal error prints the tokens *before* the error first. Then the error goes to standard error and the compiler stops. The test files rely on this. See [Test File Format](Test-File-Format).

## Token output format
 
Each token prints on one line:
 
```
Kind: text - row:col (length)
```
 
- `row` and `col` start at 1. The column counts bytes, and a tab counts as one column.
- A keyword also shows its kind name, e.g. `Keyword: get (GET) - 1:3 (3)`.
- A newline prints as `\n`: `Newline: \n - 1:9 (1)`.
- A string prints with any carriage return or line feed inside it written as `\r` and `\n`.
- The last token is `Non-Source`, which marks the end of the file.
 
Token kinds are `Identifier`, `Keyword`, `Number`, `Character`, `String`, `Punctuation`, `Newline`, `Non-Source` and `Invalid`.

## Exit codes
 
| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | General error (unknown or undefined error) |
| 3 | Usage line printed (no file given, or an unknown flag) |
| 4 | Compiler error: `Error.0000`, `Error.0016`, `Error.0017` or `Error.0018` |
| 5 | Out of memory |
| 6 | File or operating-system error |
 
Messages for all of these are listed on [Error Codes](Error-Codes). Errors and the usage line differ in where they print: errors go to standard error, and both the usage line and the success line go to standard output.