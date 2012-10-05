See [[additions]] for incompatibilities caused by additional features.

## behavior
- `=` to a variable declares it on the _current_ scope. Use `:=` to modify ones on upper scopes.
- `===`/`!==`/`==`/`!=` each compiles as is.
- `super` represents the direct reference to the parent function rather than being a call itself. Use `super ...` (just `super` in Coffee) for full delegation.
- Nested comprehensions return flattened results.
- Within non-triple-quoted strings (`''`/`""`), indentations after newlines are ignored altogether.
- `do` does not specialcase function literals. Use `let` instead.
- `\` does not introduce a pseudo block. It simply cancels following whitespaces.

## keyword
- The roles of `in` and `of` have been swapped to keep the JS semantics.
- _yes_/_no_/_on_/_off_ are unreserved. Define your own or just use `true`/`false`.
- `switch`-`case`-`default` replaces `switch`-_when_-`else`.
- `for ever` replaces _loop_.
- `is not` replaces _isnt_.
- `void` replaces _undefined_.
- `~>` (wavy arrow) replaces _=>_ (fat arrow).
- _when_ is removed. Use `a if b while c` instead of _a while c when b_.
- `it`/`that`/`fallthrough` are semi-reserved. They get special meanings depending on context.
- `eval`/`arguments` are keywords as per ES5.

## grammar
- `()` is always a call; allowing `f ()`, disallowing `() ->`.
- `...` is prefix as per [harmony:spread](http://wiki.ecmascript.org/doku.php?id=harmony:spread).
- `and`/`or` and spaced `.`/`?.` close implicit calls. `f a .g b or h c` means `f(a).g(b) || h(c)`.
- The range syntax (_x..y_) is removed.
- Block comment is `/* */` rather than _### ###_.
- Heregex is `// //` rather than _/// ///_.
- No implicit call against blocks starting with an implicit object. Use `do` instead:
  ```coco
  array.push do
    a: 1
    b: 2
  ```
- `a-b` desugars to `aB` instead of `a - b`
- `"#variable" === '' + variable` instead of `"#variable" === '#variable'`
- in a class constructor, omit `constructor:`.

## other
- CLIs are named __coco__ and __coke__ (to coexist with _coffee_ and _cake_).
- JavaScriptLint support is removed (for being pointless).
