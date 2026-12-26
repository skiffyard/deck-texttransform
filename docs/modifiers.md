# Modifiers

| Modifier | Does |
|---|---|
| `case=STYLE` | one of the case styles below |
| `slice=START:END` | characters START to END, half-open; either side may be empty, negative counts from the end |
| `truncate=N` | at most N characters, ending in `...` when cut |
| `trim` | leading and trailing whitespace removed; `trim=left` only leading, `trim=right` only trailing |
| `squash` | every whitespace run one space, trimmed |
| `fold` | Latin diacritics and ligatures folded (`é` to `e`, `æ` to `ae`) |
| `reverse` | the characters in reverse order |
| `rot13` | ASCII letters moved 13 places, case kept; applied twice it gives the text back. A letter with a mark (`é`, `ü`) is kept |

## Case styles

For `"jenniferDecks parseJSONFiles v2Fast"`:

| Style | Result |
|---|---|
| `upper` | `JENNIFERDECKS PARSEJSONFILES V2FAST` |
| `lower` | `jenniferdecks parsejsonfiles v2fast` |
| `title` | `Jenniferdecks Parsejsonfiles V2fast` |
| `sentence` | `Jenniferdecks parsejsonfiles v2fast` |
| `snake` | `jennifer_decks_parse_json_files_v2_fast` |
| `kebab` | `jennifer-decks-parse-json-files-v2-fast` |
| `camel` | `jenniferDecksParseJsonFilesV2Fast` |
| `pascal` | `JenniferDecksParseJsonFilesV2Fast` |
| `constant` | `JENNIFER_DECKS_PARSE_JSON_FILES_V2_FAST` |
| `dot` | `jennifer.decks.parse.json.files.v2.fast` |
| `path` | `jennifer/decks/parse/json/files/v2/fast` |
| `swap` | `JENNIFERdECKS PARSEjsonfILES V2fAST` |
| `leet` | `j3nn1f3rD3ck5 p4r53J50NF1l35 v2F457` |

`upper`, `lower`, `title`, `sentence`, `swap` and `leet` keep the text's
characters and spacing. The joined styles (`snake` to `path`) rebuild
the text from its words, which `words` shows: anything that is neither a
letter nor a digit separates words, and a word also ends where a lower-case
letter or a digit meets an upper-case one (`fooBar`, `v2Go`) and where an
upper-case run meets a capitalised word (`HTTPServer` is `HTTP` and
`Server`). Digits stay with the word before them. Letters of any script
count; a script without case (`漢字`) is one word per run.

`title` starts a word at a letter or digit after any other character, with
one exception: an apostrophe (`'` or U+2019) right after a letter or digit
belongs to the word. `sentence` raises the first letter of the text, unless a
digit comes before it.

| Text | `title` | `sentence` |
|---|---|---|
| `don't stop` | `Don't Stop` | `Don't stop` |
| `2nd item` | `2nd Item` | `2nd item` |
| `2 items` | `2 Items` | `2 items` |
| `'hello' world` | `'Hello' World` | `'Hello' world` |
| `rock 'n' roll` | `Rock 'N' Roll` | `Rock 'n' roll` |
| `O'Brien` | `O'brien` | `O'brien` |

`O'Brien` has the form of `don't`, so the name loses its second capital;
restore such names after the conversion.

`leet` replaces a, b, e, g, i, o, s, t and z (either case) with 4, 8, 3,
6, 1, 0, 5, 7 and 2.

## Characters

A character is what a reader sees as one: a letter or digit together with
the combining marks after it. `cafe\u0301` (an `e` followed by a combining
acute accent, as macOS™ file names and some keyboards write `é`) is four
characters, so `slice`, `truncate` and `reverse` never strip the accent
from its letter, and `words` keeps it in its word. This is not Unicode's
full grapheme clustering: an emoji sequence or a flag is still several
characters.
