# Keyword cache for the fast-edn parser

Every keyword the parser reads goes through new `String`s, a new `Symbol` and `Keyword.intern`, also when the
same keyword was read a moment ago. In typical EDN the same keys repeat in every map, so most of that work
produces a `Keyword` the parser has already seen. The idea: remember recently read keywords by their
characters and return the remembered `Keyword` when the same characters come again; on a miss, run the old
code and remember the result.

## Before and after

The diagram compares reading one keyword in the current parser (left) and with the cache (right). Scanning the
token is unchanged. Before, every keyword builds two `String`s and a `Symbol` and looks them up in Clojure's
global keyword table. After, a cheap hash of the token's characters is checked against the cache first; a hit
returns the `Keyword` with no allocation and no table lookup. A miss runs exactly the old code and then stores
the result. With the option `:keyword-cache false` the parser skips the cache completely and behaves as before.

![Reading a keyword before and after](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/kw1-overview.png)

## Cache layout

The cache is one fixed table shared by all parsers in the JVM: 4096 slots, grouped into sets of two (the
diagram shows a toy size of four sets). The hash of a keyword's characters decides its set, so a lookup only
ever checks two slots. A keyword seen for the first time is stored as the `Keyword` object itself, which costs
nothing extra. When it is read again, the slot is upgraded to an entry with its own copy of the characters,
because comparing a token against that copy is much faster than going through the `Keyword`'s strings.

![Cache layout](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/kw2-layout.png)

## Looking up a keyword

The lookup for one token: hash a few of its characters, find the set, and check whether one of its two slots
holds the same characters. On a hit the cached `Keyword` is returned and nothing is written. On a miss the old
code produces the `Keyword` (and throws for invalid tokens, so they never reach the cache), and the new keyword
goes into slot 1 of the set, pushing the previous slot 1 into slot 2.

![Looking up a keyword](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/kw3-lookup.png)

## One set over time

The same set followed through five reads, with three keywords that happen to share it. It shows the three
rules that decide what stays in the cache: a new keyword enters slot 1 and pushes the older one down; a hit
never moves anything (only the one-time upgrade to an entry writes to the slot); and when a third keyword
arrives, the oldest one is dropped. Because hits don't write, parsers on many threads can read the same
popular keywords without competing for the same memory.

![One set over time](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/kw4-lifecycle.png)

## Threads

The cache has no locks. While one thread stores a keyword, another thread may read the same slot and see the
old content, a half-written slot or the new keyword. The diagram shows why every case still ends with the
correct `Keyword`: a hit requires all characters to match the object actually read from the slot, and every
cached `Keyword` came from `Keyword.intern`, so the slow path returns the very same object. A race can only
turn a hit into a miss.

![Two threads](https://raw.githubusercontent.com/wiki/aadrian/fast-edn/images/kw5-concurrency.png)

## Result

On documents with repeated keywords, parsing is 15–39% faster and allocates 30–93% less; documents without
keywords are unchanged. The cost is about 10 ns for each keyword the cache has not seen yet, which shows only
when almost every keyword is new (about +9% on a test file of randomly generated keys with an empty cache).
For such data, `{:keyword-cache false}` switches the cache off and gives the old speed.
