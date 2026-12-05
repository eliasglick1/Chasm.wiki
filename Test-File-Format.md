# Test File Format
 
Lexer tests are plain `.cm` files in `tests/chasm/`. Each one carries its own expected output comment block at the bottom, so a test is one file with no separate fixture.
 
There is **no automated runner yet** (it is a tracked issue). For now you run a file by hand and compare:
 
```
cmc --tokens tests/chasm/hello_world.cm
```
 
## Anatomy of a test
 
```
define ^int main() {
    return 0 @;
}
 
/*
    Expected output:
    define Keyword
    ^ Punctuation
    int Keyword
    main Identifier
    ( Punctuation
    ) Punctuation
    { Punctuation
    NEWLINE Newline
    return Keyword
    0 Number
    Error.0017
*/
```
 
The source comes first, then a block comment that begins with `Expected output:`.
 
## The expected-output lines
 
One line per token, in order, written as:
 
```
text Kind
```
 
- **`text`** is the token's text exactly as it appears in the source.
- **`Kind`** is the last word on the line: `Identifier`, `Keyword`, `Number`, `Character`, `String`, `Punctuation`, `Invalid`, `Newline` or `Non-Source`.
- Because token text can itself contain spaces (a string like `"hello there"`), split each line on the **last** space. Everything before it is the text, and the last word is the kind.
- A newline is written `NEWLINE Newline`, and the end of the file is written `EOF Non-Source`.
- An annotation in parentheses after the kind (such as `(macro)` or `(will error in parser)`) is a note for the reader, not part of the expected output.
 
## Error tests
 
If the file should end in a fatal error, list every token the lexer prints **before** the error, then the error code on its own line:
 
```
    0 Number
    Error.0017
```
 
The tokens come first because `cmc` prints each token as it is lexed. The error itself goes to standard error, and the test only checks the code.
 
### Unclosed block comments
 
An unclosed `/*` swallows the rest of the file, including a normal `/* Expected output */` block. Those tests put the expected lines in `//` comments *inside* the unterminated comment, so the lexer never sees them:
 
```
/* unclosed
 
// Expected output:
// Error.0000
```
 
## The files are byte-exact
 
Several tests depend on exact bytes: raw CRLF line endings inside a string, a UTF-8 byte order mark, a NUL byte, a control character. The `tests/chasm/*.cm` files are marked `-text` in `.gitattributes`, so Git never converts their line endings and a clone gets exactly the bytes that were committed. All of them use CRLF line endings.
 
## What the tests cover
 
| Area | Files |
| --- | --- |
| Whole programs | `hello_world.cm`, `sample_file.cm` |
| Identifiers and keywords | `identifiers_keywords.cm` |
| Numbers | `numbers.cm`, `prefix_test.cm`, `suffix_test.cm`, `hex_to_float_suffix.cm`, `test_octal_notation_0o.cm` |
| Characters and strings | `characters.cm`, `strings.cm`, `strings_multiline.cm` |
| Comments | `comments.cm`, `comment_utf8.cm`, `unclosed_comment.cm`, `unclosed_comment_after_closed.cm` |
| Directives | `double_caret_to_caret.cm` |
| Unterminated string (`Error.0016`) | `broken_string.cm` |
| Stray characters (`Error.0017`) | `bad_char_at.cm`, `bad_char_dollar.cm`, `bad_char_question.cm`, `bad_char_backslash.cm`, `bad_char_backtick.cm`, `bad_char_hash.cm`, `bad_char_control.cm`, `bad_char_form_feed.cm`, `bad_char_non_ascii.cm`, `bad_char_later_line.cm` |
| Byte order mark | `bom_at_start.cm` (skipped), `bom_not_at_start.cm` (`Error.0017`) |
| NUL byte (`Error.0018`) | `embedded_nul.cm` |
 
See also: [Lexer Design](Lexer-Design) for the rules the tests encode and [Error Codes](Error-Codes) for the codes they expect.