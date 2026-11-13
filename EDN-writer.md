# EDN writer for fast-edn

Writing EDN in Clojure usually means `pr-str`. It can print any value and can be extended for any type, and it
pays for that flexibility on every value: each one goes through the `print-method` multimethod, reads the print
vars and is written into a `StringWriter`, strings one char at a time. For plain EDN data most of that work is
not needed. The idea: write Clojure's own types directly into one reused buffer, with output identical to
`pr-str`, and hand every other value (records, custom types) to `print-method`, writing into the same buffer.

## A. Optimizations

| # | optimization | replaces (in `pr-str`) |
| ---: | :--- | :--- |
| 1 | one `char[]` buffer, reused per thread | a `StringWriter`: locked on every write, grows by copying |
| 2 | a class check for the 9 most common classes, then a kind per class, looked up once and cached | the `print-method` multimethod dispatch per value |
| 3 | print vars bound once per call, and only when a value needs `print-method` | reading the print vars per value, a `binding` per collection |
| 4 | strings: all chars copied at once, scanned in place, escaped from the first char that needs it | a map lookup and a one-char write per char |
| 5 | maps walked with `kvreduce` | a `MapEntry` and a seq node per entry |
| 6 | vectors walked by their internal 32-element arrays | a seq over the vector |
| 7 | long digits written straight into the buffer, two at a time | `Long.toString`, then a copy |
| 8 | `#inst` and `#uuid` formatted directly | `SimpleDateFormat` and `print-method` |

## B. Writing a string

The diagram follows the string `"Ann"` on its way into the output. With `pr-str` (left) it goes through the
multimethod dispatch, then every char is checked for escaping and written on its own into a `StringWriter`, which
locks on every write. With `write-string` (right) a class check finds the `String`, all chars are copied at once
and scanned in place; with nothing to escape, that is all.

![Writing the string "Ann"](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/w1-overview.png)

## C. Which path a value takes

Three example values. A check against the 9 most common classes (String, Keyword, Long, Double, Boolean, nil,
vector and the two map classes) costs a few pointer compares and covers most of typical data. Any other class is
looked up once, its kind is cached, and from then on that class is as cheap: a set or a symbol is written
directly, a record goes to its `print-method`. With `{:strict true}` values without an EDN form throw instead.

![Which path a value takes](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/w2-dispatch.png)

## D. Strings

The buffer, one cell per char, after each step. For `Ann` (the common case) the chars are copied in one step and
scanned; nothing needs escaping, so the closing quote ends it. For `say "hi"` the scan stops at the first `"`,
and only from there on the string is written again with escapes.

![Writing a string into the buffer](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/w3-strings.png)

## E. One buffer per thread

The buffer of one thread over three calls. Each call writes from the start; the buffer is not cleared, so leftover
chars from an earlier call (grey) stay but are not part of the output. When a value's `print-method` calls
`write-string` itself (steps 6–8), the thread's buffer is in use, so the inner call gets a temporary one, and its
result is written into the outer buffer. A buffer that grew very large (over 1M chars) is not kept.

![One buffer per thread](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/w4-buffer.png)

## F. Result

Output identical to `pr-str` on all tested data. 6–60 times faster than `pr-str` on the project's benchmark files
(at least 24 times on `basic_*`), with 84–99% less allocation.

## G. Also tried

A few more ideas looked promising, but in a quick test they made some files faster and others slower. They are
listed here with what was measured, in case someone wants to pick them up again.

| # | idea | measured |
| ---: | :--- | :--- |
| 1 | `StringBuilder` as the buffer, to keep 1 byte per char while the output is Latin-1 | slower on all files but one: the checks on every append cost more than the saved conversions |
| 2 | `write-bytes` (UTF-8 `byte[]`) by encoding the buffer with the JDK's UTF-8 encoder | 3–12% faster than `(.getBytes (write-string x) "UTF-8")` on most files, slower on others: the JDK encodes char by char after the first non-ASCII char |
| 3 | `write-bytes` with an own UTF-8 loop and the JDK's bulk copy for ASCII runs | up to 49% faster on documents with some non-ASCII text, slower on tiny output and on text that mixes scripts often |
