# Keywords
 
Chasm has **70 keywords**. The lexer finds them in a table (`KEYWORD_LIST` in `src/keywords.c`), and every one comes out as a `Keyword` token. This page lists them with a one-line meaning.
 
## How the lexer treats keywords
 
- **Case-sensitive, whole words.** `NULL` is a keyword, but `null` and `Null` are identifiers. `iff`, `intx` and `_if` are identifiers, since only a complete word that matches the table is a keyword. `int8` is a keyword.
- **A keyword can't be an identifier.** The lexer simply emits a `Keyword` token. It is the parser's job to reject, say, `int int = 5;`.
- **The lexer doesn't know context.** `if` is a keyword whether it starts a statement or follows `^^`. The same goes for `define`.
- **The directive words are reserved everywhere**, not only on a `^^` line (see the last table below).
- **`t` and `f` are not keywords.** They lex as identifiers. With `^^(tfAliasDef)` they mean `true` and `false`, and that is decided in a later stage.
- **`goto` is not a keyword.** It lexes as an identifier. `^^(gotoDef)` lets it be written in place of `travel`, which is also a later stage's job.
- **`--tokens` shows the kind name** in parentheses, e.g. `Keyword: get (GET) - 1:3 (3)`.
 
## Declarations (12)
 
| Keyword | Description |
| --- | --- |
| `var` | Declares a variable whose type is inferred: `var language = "Chasm";` |
| `const` | A typed constant, evaluated at compile time when possible |
| `unsigned` | A prefix that makes an integer type unsigned: `unsigned int64` |
| `define` | Starts a function definition: `define ^int add(int a, int b) { ... }`. Also a directive word. |
| `lambda` | Starts a lambda expression |
| `struct` | Declares a struct (fields and methods, no inheritance) |
| `enum` | Declares an enumeration |
| `error` | Declares an error enum, the values that `attempt` / `reject` handle |
| `interface` | Declares an interface, which constrains generics |
| `public` | Marks a struct member public (the default) |
| `private` | Marks a struct member visible only to the struct's own methods |
| `self` | Inside a method, a pointer to the struct |
 
## Control flow (17)
 
| Keyword | Description |
| --- | --- |
| `if` | Conditional. Also a directive word (`^^if`). |
| `other` | Chasm's `else`: `if (...) { } other { }` |
| `for` | C-style counting loop |
| `foreach` | Loop over an array: `foreach (int x in arr)` |
| `in` | Separates the loop variable from the array in `foreach` |
| `while` | Loop that tests first |
| `do` | Starts a `do { } while (...)` loop |
| `stop` | Leaves the innermost loop (or a `switch`) |
| `continue` | Jumps to the next iteration of the innermost loop |
| `break` | Leaves **all** enclosing loops in the current function |
| `travel` | Jumps to a label in the same function (C's `goto`) |
| `switch` | Multi-way branch with no fallthrough |
| `is` | A `case` label in a `switch` |
| `otherwise` | The `default` branch of a `switch` |
| `return` | Returns from a function |
| `leaveprog` | Exits the whole program immediately, skipping every pending `defer`. It takes no semicolon. |
| `block` | A bare scope block, and the start of `block asm` and `block test` |
 
## Error handling (4)
 
| Keyword | Description |
| --- | --- |
| `attempt` | A block in which functions that may fail (`!`) are called |
| `reject` | Handles an error that happened inside the matching `attempt` |
| `err` | Binds the error value in a `reject`: `reject (err e of FileError)` |
| `of` | Names the error type a `reject` handles |
 
## Memory (4)
 
| Keyword | Description |
| --- | --- |
| `new` | Allocates an object or array (`NULL` on failure) |
| `del` | Frees what `new` made. `del NULL;` does nothing. |
| `defer` | Schedules a statement for the end of the enclosing block |
| `sizeof` | The size in bytes of a type or value |
 
## Values (4)
 
| Keyword | Meaning |
| --- | --- |
| `true` / `false` | The two `bool` values |
| `NULL` | The null pointer |
| `undefined` | Skips initialization on purpose: `int32[4096] buf = undefined;` |
 
## Other (1)
 
| Keyword | Description |
| --- | --- |
| `asm` | Used in `block asm { ... };` for inline assembly |
 
## Built-in types (22)
 
| Keyword | Description |
| --- | --- |
| `void` | No value. Only as a return type or in `void*`. |
| `bool` | Boolean, 1 byte |
| `char` | ASCII character, 1 byte |
| `unichar` | One Unicode code point, 4 bytes |
| `byte` | Unsigned 1 byte (same as `unsigned int8`) |
| `dbyte` | Unsigned 2 bytes (same as `unsigned int16`) |
| `int8` `int16` `int32` `int64` | Signed integers of 1, 2, 4 and 8 bytes |
| `float32` `float64` | IEEE 754 floating point, 4 and 8 bytes |
| `double32` `double64` | The same formats as `float32` / `float64`, under separate names |
| `szt` | 8 bytes, always `unsigned int64`. Chasm's `size_t`. |
| `pszt` | Signed, pointer-sized. For pointer differences. |
 
Aliases, which are separate keywords:
 
| Keyword | Alias to |
| --- | --- |
| `int` | `int32` |
| `short` | `int8` |
| `long` | `int64` |
| `float` | `float64` |
| `double` | `double64` |
| `string` | `char*` |
 
## Directive words (6)
 
These appear after `^^`, and are **reserved everywhere in the file**. Two of the eight directive words, `define` and `if`, are already listed above.
 
| Keyword | Description |
| --- | --- |
| `get` | Imports a module: `^^get io` |
| `as` | Links a name to what it stands for: `^^get math as stdMath`, `^^use int as num`, `^^define MAX as 100` |
| `use` | Declares a type alias: `^^use int as num` |
| `else` | The other branch of `^^if` (not for normal code, which uses `other`) |
| `end` | Closes an `^^if` block |
| `bare` | Imports a module with no prefix: `^^get io as bare`. It is written **without** `^^`. |
 
See [Lexer Design](Lexer-Design) for why keywords are found by table lookup.