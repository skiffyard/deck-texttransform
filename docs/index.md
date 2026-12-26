# @skiffyard/texttransform

Text transformations in the style of `printf`'s modifiers: case
conversions (snake, kebab, camel, pascal, constant, leet, ...), slicing,
truncation, trimming. A spec is a `|`-separated list, applied left to
right, so `"trim|fold|case=kebab"` turns `"  Crème Brûlée  "` into
`"creme-brulee"`.

This deck is part of [Skiffyard](https://github.com/skiffyard), small community decks for [Jennifer](https://jennifer-lang.dev/).

## Why a function and not a printf verb

`printf`'s modifiers shape how a value is *printed* (`%d|base=2` writes
5 as `101`) and never change the value. Transformations that do
(`case=upper`, `slice=0:5`) were deliberately kept out of the format
language. This deck brings them back as `t(text, spec)`, which composes
with the real `io.sprintf`: the format string keeps every verb and
presentation modifier on its typed arguments, and the transformed parts
are plain strings.

```jennifer
import "@skiffyard/texttransform/" as texttransform;

io.printf("%s=%d\n", texttransform.t("max retries", "case=constant"), 3);   # MAX_RETRIES=3
io.printf("[%s]\n", texttransform.t($title, "squash|truncate=30"));
```

A user function cannot take a variable number of arguments of different
types, so a deck cannot offer its own `xprintf`; transforming each value
with `t` before `sprintf` is the composable form.

## Guides

| Page | What it covers |
|---|---|
| [Modifiers](modifiers.md) | every modifier, the case styles, and what counts as a character |
| [Errors](errors.md) | what a malformed spec throws |

## Trademarks

macOS™ is a trademark of Apple Inc., named here only to describe how its file
names write accents. Other product and company names may be trademarks of
their respective owners. This deck is an independent project, not affiliated
with, sponsored or endorsed by Apple Inc.
