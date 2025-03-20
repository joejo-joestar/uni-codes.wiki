All the codes in the [Compiler Construction directory](https://github.com/joejo-joestar/uni-codes/tree/main/Year%203/Compiler%20Construction) can be run on any terminal with [lex](https://www.wikiwand.com/en/articles/Lex_(software)) or [flex](https://github.com/westes/flex).

You can add the below bash functions to your `.bashrc` file

```bash
# ----------------------------------------

# -- lex compile function ----------------
function lcompile {
    lex -o "$1.yy.c" "$1.l" ;
    gcc "$1.yy.c" -o "$1"
}

# -- yacc and lex compile function -------
function yycompile {
    yacc -dv "$1.y" -o "$1.tab.c" ;
    lex -o "$1.yy.c" "$1.l" ;
    gcc "$1.yy.c" "$1.tab.c" -lm -o "$1"
}

# ----------------------------------------

```

These functions can be used like so:

```bash
# -- lex compile ----------------------
lcompile name_of_file

# -- yacc and lex compile -------------
yycompile name_of_file

```


And finally the compiled files can be run simply by using `./name_of_file` or `name_of_file`.

## FYIs 📚
- [Regular Expressions](https://github.com/joejo-joestar/uni-codes/wiki/Compiler-Construction:-Regular-Expressions)

## Useful VS Code Extensions 👾
- Code Formatter: [daohong emilio | Yash](https://marketplace.visualstudio.com/items?itemName=daohong-emilio.yash)
