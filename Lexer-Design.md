# Lexer Design
 
This page records what the lexer does and *why*. The user-facing rules are in the [Lexical Structure](https://github.com/alphafetch/Chasm/blob/master/docs/chasm_spec.md) section of the spec.
 
## How the lexer works
 
- The lexer reads a NUL-terminated buffer and uses **maximal munch**: at each position it takes the longest token that fits. That is why `^^` is checked before `^`, and `<<=` before `<<` and `<`.
- Tokens that have a body (numbers, characters, strings) follow one pattern: **scan first, then validate**. A simple rule decides how far the literal extends, then a separate pure function checks the contents. A malformed literal therefore covers its whole extent, with no half-lexed tokens left behind.
- Keywords are found by scanning a table of word, length and keyword kind (70 entries), checking the length first.
- The lexer stops at the **first fatal error**. Tokens before it have already been printed, because `main` prints each token as it is lexed.
 
## Problems that can occur
 
| Kind | Example | Result |
| --- | --- | --- |
| **Malformed literal** | `1.`, `'ab'`, `"\q"` | One `Invalid` token covering the whole literal. Lexing continues, and the parser decides which error it is. |
| **Fatal source error** | `@`, a NUL byte, an unclosed string | A numbered error (`Error.0016`, `0017`, `0018`, `0000`) and the lexer stops. |
 
The split exists because a malformed literal still has a clear extent, so the parser can report it with good context. A character that can't start any token has no extent to speak of, and the NUL byte would otherwise silently end the file.
 
## Source characters
 
- Outside comments, strings and character literals, source is **ASCII only**. Identifiers are ASCII too.
- **Whitespace** is exactly space, tab, `\r` and `\n`. A line feed ends a line, and a carriage return is just skipped. `\v` and `\f` are *not* whitespace.
- **Comments** may contain any bytes except NUL, so UTF-8 text in a comment is fine.
- A **UTF-8 byte order mark** (`EF BB BF`) at the very start of a file is skipped. Anywhere else, it's a non-ASCII byte and gives `Error.0017`. Only the first one is skipped.
 
### Stray characters: `Error.0017`
 
Anything that cannot start a token is fatal and reported at that character. That covers `@`, `$`, `?`, `\`, the backtick, every control character (including vertical tab and form feed), `#` (until `^^(hashForDoubleCaretDef)` is implemented as defined in the spec) and any non-ASCII byte outside strings and comments.
 
The message shows a printable character as itself, and any other byte as hex (`0x01`, `0x0C`). A multi-byte character like `é` reports its first byte, `0xC3`.
 
### NUL bytes: `Error.0018`
 
The lexer treats NUL as the end of the input, so a NUL in the middle of a file would silently drop everything after it. The check therefore runs when the file is read, in `cmc.c`, before any tokens exist, because that code knows the file size and can report the row and column of the first NUL.
 
## Identifiers and keywords
 
- Letters, digits and `_`, not starting with a digit, case-sensitive.
- The directive words (`get`, `as`, `use`, `define`, `if`, `else`, `end`, `bare`) are **reserved everywhere**, not only on a `^^` line.
- `bare` is written without `^^`, as in `^^get io as bare`.
- `t` and `f` lex as **ordinary identifiers**. Whether they mean `true` and `false` depends on `^^(tfAliasDef)`, which is a later stage's job.
- Raw strings are not part of the language.
 
## Numbers
 
The lexer checks only the **shape** of a number. It never computes a value or checks a range. That belongs to the parser.
 
| Input | Result | Notes |
| --- | --- | --- |
| `42`, `010`, `0x1f`, `0b101`, `0o17` | `Number` | A leading zero does not mean octal. |
| `1.5`, `1.5e-3` | `Number` | A float needs digits on both sides of the dot; the exponent is a lowercase `e`. |
| `1.` | `Invalid` | Not legal; the dot needs digits after it. |
| `.5` | `.` then `5` | The lexer sees a dot and a number. The parser rejects it. |
| `1e5`, `1E5` | `Invalid` | Not legal: the spec requires digits on both sides of the dot, and an uppercase `E` is not an exponent. |
| `123abc` | `Invalid` | Letters can't trail a literal. |
| `5ul` | `Number` | Suffixes `f l s z u` combine in any order. |
| `5uu` | `Number` | A repeated suffix is an error, but **the parser reports it, not the lexer**. |
| `-5` | `-` then `5` | Unary minus belongs to the parser. |
 
The `f` suffix is only for floats, so on hex it is just a digit (`0x1f`). Duplicate or misplaced suffixes are left to the parser so that every suffix rule lives in one place.
 
## Characters
 
- A character literal holds exactly one character or one escape, on one line.
- A malformed one is a **single `Invalid` token** running to the closing `'` or the end of the line.
- `'''` is **two** `Invalid` tokens (`''` and `'`).
- Escapes: `\n \t \r \0 \\ \' \" \xHH \u{H…}`. `\xHH` needs exactly two hex digits, and `\u{…}` needs at least one.
 
## Strings
 
- A string may span lines and ends only at an **unescaped** `"`. `""` is valid.
- Strings use the **same escapes** as characters. Both call one shared helper (`getEscapeLength`), which returns the length of a valid escape, or 0 if it is malformed.
- A string with a bad escape or a non-ASCII byte is **one `Invalid` token for the whole string**. Write non-ASCII characters with `\u{…}`.
- A backslash directly before a line break is **not** an escape.
- Raw line breaks stay exactly as written, so a CRLF file produces a string containing `\r\n`. That's why the test files are byte-exact. `--tokens` prints them as `\r` and `\n`.
- An **unclosed string** is fatal (`Error.0016`), reported at its **opening quote**, not at the end of the file. Since strings can span lines, the opening quote is the only useful place to point at.
 
## Punctuation and directives
 
- `^^` starts a directive or attribute, and the lexer checks for it before `^`.
- `#` is reserved to become a second spelling of `^^` after `^^(hashForDoubleCaretDef)`. The lexer will need a flag for that, so until then `#` is a stray character.
- `=>` is the ternary operator, and `++` / `--` are tokens. The lexer makes no judgement about whether they are prefix or postfix.