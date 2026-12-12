# Test File Format
 
Lexer tests are plain `.cm` files in `tests/chasm/`. Each one has a mirror in `tests/chasm/exp-t/` containing `[stdout]`, `[stderr]`, and `[exitcode]`.
 
There is an automated runner as a Makefile target:
 
```
make test
```
 
## Anatomy of a `.expected` File
 
```cm
[stdout]
<output>
[stderr]
<errors that occur>
[exitcode]
<program exit code>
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