All the codes in the [Compiler Construction directory](https://github.com/joejo-joestar/uni-codes/tree/main/Year%203/Compiler%20Construction) can be run on any terminal with [lex](https://www.wikiwand.com/en/articles/Lex_(software)) or [flex](https://github.com/westes/flex).

You can use the commands below to run the compiled `lex` files:

```bash
lex FILENAME.l ; cc lex.yy.c -lfl ; ./a.out
```

You can use the commands below to run the compiled `lex` and `yacc` files:

```bash
yacc -d FILENAME.y ; lex FILENAME.l ; cc lex.yy.c y.tab.c -lfl ; ./a.out
```

## FYIs 📚
- [Regular Expressions](https://github.com/joejo-joestar/uni-codes/wiki/Compiler-Construction:-Regular-Expressions)

## Useful VS Code Extensions 👾
- Code Formatter: [daohong emilio | Yash](https://marketplace.visualstudio.com/items?itemName=daohong-emilio.yash)
