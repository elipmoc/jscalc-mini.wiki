main.jsの下に追加

```JavaScript
//数値を返すだけの式木
class NumExpr {
    constructor(num) {
        this.num = num;
    }
}

//2つの式に演算子を適応した結果を返す式木
class OpExpr {
    constructor(leftExpr, rightExpr, opChar) {
        this.leftExpr = leftExpr;
        this.rightExpr = rightExpr;
        this.opChar = opChar;
    }
}