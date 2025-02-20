Regular Expressions are used in the Lexical Analyzer phase of the compiler.
We use [Lex](https://www.wikiwand.com/en/articles/Lex_(software)) or [flex](https://github.com/westes/flex) to create the lexical analysis tool that is used later on.

## Some Useful RegEx

|     RegEx (`r`)      | Meaning                                                                       | Example    | Recognized Inputs                  |
| :------------------: | ----------------------------------------------------------------------------- | ---------- | ---------------------------------- |
|         `a`          | The character `a`                                                             | `a`        | `a`                                |
|         `\n`         | The newline                                                                   | `\n`       | `\n`                               |
|       `"test"`       | The string `"test"`                                                           | `"test"`   | `test`                             |
|         `.`          | Any character excluding `\n`                                                  | `.`        | `a`, `b`, `A`, `B`, `0`, `\t`, `+` |
|         `r+`         | One or more occurrences of regex `r`                                           | `a+`       | `a`, `aa`, `aaa`, `aaaaaaaaa`      |
|         `r*`         | Zero or more occurrences of regex `r`                                         | `a*`       | ` `, `a`, `aa`, `aaa`, `aaaaaaaa`  |
|         `r?`         | Zero or one occurrences of regex `r`                                          | `a?`       | ` `, `a`                           |
|         `^r`         | Regex `r` at the start of an input                                            | `^a`       | `a`, `abc`, `abcdef`               |
|         `r$`         | Regex `r` at the end of an input                                              | `a$`       | `a`, `cba`, `fedcba`               |
|       [class]        | Any **character** from the string within the `[]` (Character Class)           | `[aeiou]`  | `a`, `e`, `i`, `o`, `u`            |
|       [^class]       | Any **character** ***not*** from the string within the `[]` (Character Class) | `[^aeiou]` | `b`, `c`, `d`, `f`, `g`            |
|     [start-end]      | Range of ascii characters (separated by hyphen `-`)                           | `[a-z]`    | `a`, `b`, `c`, `d`, `z`            |
| `a{m,n}` or `r{m,n}` | Regex `r` or character `a` at least `m` times and at most `n` times           | `a{2,5}`   | `aa`, `aaaa`, `aaaaa`              |
|        `r1r2`        | Concatenation of regex `r1` and regex `r2`                                    | `ab`       | `ab`                               |
|       `r1\|r2`       | Regex `r1` **or** regex `r2`                                                  | `a\|b`     | `a`, `b`                           |
|        `(r)`         | Higher Precedence (grouping regex)                                            | `(a\|b)?`  | ` `, `a`, `b`                      |
