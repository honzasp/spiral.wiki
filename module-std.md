This module reexports the most frequently used identifiers from other standard
modules.

- all identifiers from [[module std.core]]
- `neg` from [[module std.math]]
- `not` from [[module std.bool]]
- `cons`, `cons?`, `car`, `cdr`, `null` from [[module std.cons]]
- `tuple?`, `tuple-0` to `tuple-4`, `tuple-0?` to `tuple-4?` and `get-0` to
  `get-3` from [[module std.tuple]].
- `str-cat-0` to `str-cat-4` from [[module std.string]].
- `sym-new`, `sym?` and `sym-get` from [[module std.sym]].

It also defines a function `(TRACE!!! what x)` that prints the string `what`
followed by the value of `x` and returns `x`. This function is useful for
debugging (its distinct appearance should ensure that no debug prints will be
forgotten in the code).
