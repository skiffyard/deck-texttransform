# Errors

A spec is strict: an empty spec, an unknown modifier (names are case
sensitive), a value on a modifier that takes none or none where one is
needed, a malformed number, or a slice outside the text throws
`Error{kind: "texttransform"}`. Nothing is guessed.
