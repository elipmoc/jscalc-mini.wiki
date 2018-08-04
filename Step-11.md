式木の修正

```JavaScript
//数値を返すだけの式木
class NumExpr {
    constructor(num) {
        this.num = num;
    }
    result() {
        return this.num;
    }
}

//2つの式に演算子を適応した結果を返す式木
class OpExpr {
    constructor(leftExpr, rightExpr, op) {
        this.leftExpr = leftExpr;
        this.rightExpr = rightExpr;
        this.op = op;
    }
    result() {
        switch (this.op) {
            case "+":
                return this.leftExpr.result() + this.rightExpr.result();
            case "-":
                return this.leftExpr.result() - this.rightExpr.result();
            case "*":
                return this.leftExpr.result() * this.rightExpr.result();
            case "/":
                return this.leftExpr.result() / this.rightExpr.result();
        }
    }
}
```

calcの修正

```JavaScript
//文字列を解析して計算結果を返す関数
function calc(inputStr) {
    let results = {};
    results.tokenList = lexicalAnalysis(inputStr);
    let syntacticResult = syntacticAnalysis(results.tokenList);
    results.calcResult = syntacticResult.result();
    console.log(syntacticResult);
    return results;
}
```