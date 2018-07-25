main.jsの下に次のものを追加

```JavaScript
/*

BNF記法

<num> ::= (0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9)+
<expr>::= <term> { ('+' | '-') <term> }
<term>::= <num> { ('*' | '/') <num> }

*/
```