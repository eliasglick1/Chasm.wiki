# Error Codes
 
Every error `cmc` reports starts with `Error.NNNN: ` (a four-digit code) and goes to **standard error**. The language spec reserves `Error.0000` to `Error.9999`; the codes below are the ones the compiler produces today.
 
Rows and columns start at 1, and columns count bytes. Exit codes are described on [Building and Running](Building-and-Running#exit-codes).
 
## Source errors (exit code 4)
 
These come from the file's contents.
 
| Code | Message | When it happens |
| --- | --- | --- |
| `Error.0000` | `Unterminated block comment at file:row:col` | A `/*` has no closing `*/`. Reported at the opening `/*`. Block comments don't nest. |
| `Error.0016` | `String unterminated at file:row:col` | A string literal is never closed. Reported at the opening `"`. |
| `Error.0017` | ``Found bad character `X` at file:row:col`` | A character that cannot start a token. `X` is the character itself if it is printable, or hex such as `0x01` for control characters and non-ASCII bytes. |
| `Error.0018` | `Embedded NUL found at file:row:col` | A NUL byte (value 0) appears anywhere in the file. Reported at the first one. |
| `Error.0019` | `Hash found with no definition at file:row:col` | A `#` appears before `^^(hashForDoubleCaretDef)`. Reported at the `#`. After that attribute, `#` may be written in place of `^^`. |
 
Examples:
 
```
x = 1@2;            →  Error.0017: Found bad character `@` at file.cm:1:6
x /* never closed   →  Error.0000: Unterminated block comment at file.cm:1:3
#get io             →  Error.0019: Hash found with no definition at file.cm:1:1
```
 
Malformed number, character and string literals are **not** errors at this stage. They come out as `Invalid` tokens (see [Lexer Design](Lexer-Design)).
 
## File and system errors (exit code 6, except where noted)
 
These come from reading the input file, not from its contents.
 
| Code | Message | Cause |
| --- | --- | --- |
| `Error.0001` | `` `file` has a bad file descriptor `` | The file descriptor became invalid while reading. |
| `Error.0002` | `` `file` was too long to read `` | The file is too large to be measured or read (`EOVERFLOW`). |
| `Error.0003` | `` `file` does not support positioning or seeking `` | The input can't be seeked (for example, a pipe). |
| `Error.0004` | `Invalid argument was passed to ftell` | `ftell` rejected its argument. |
| `Error.0005` | `An unknown error occurred while compiling ...` | An unclassified failure. Exit code **1**. |
| `Error.0006` | `Lexer was given a non-existent file` | An internal error: `createLexer` was handed a null source buffer. Shouldn't happen in normal use. |
| `Error.0007` | `` `file` was not found at the given location `` | The file does not exist. |
| `Error.0008` | `` Permissions were denied for `file` `` | The file can't be read. |
| `Error.0009` | `Compilation was interrupted before it completed` | A system call was interrupted. |
| `Error.0010` | `Too many files are currently open to compile the given file` | The system's open-file limit was hit. |
| `Error.0011` | `` The directory name given is too long: `file` `` | The path exceeds the system's limit. |
| `Error.0012` | `The filesystem is read-only` | Defined, but nothing raises it yet. It is reserved for when `cmc` starts writing output files. |
| `Error.0013` | `An IO error occurred: <system message>` | A low-level read error. |
| `Error.0014` | `The system ran out of memory` | Allocation failed. Exit code **5**. |
| `Error.0015` | `The resource is unavailable` | Memory or the file could not be obtained right now (`EAGAIN`). |
 
Any error number the compiler doesn't recognize prints `An undefined error (#N) occurred while compiling ...` with exit code 1.
 
## Not errors
 
Two outputs use the same exit machinery but are not errors, so they have no `Error.` prefix:
 
| Output | Exit code | Stream |
| --- | --- | --- |
| `Chasm compilation completed successfully (exited with code 0)` | 0 | standard output |
| `Usage: cmc [--tokens|-t|--help|-h] <file>` | 3 | standard output |