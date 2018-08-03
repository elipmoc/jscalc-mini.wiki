構文解析を修正

```JavaScript
//構文解析をする関数
function syntacticAnalysis(tokenList) {
    let index = 0;
    return exprParser();

    function exprParser() {

        let expr = termParser();
        if (expr == null) return null;
        while (index < tokenList.length) {
            let op = tokenList[index];
            if (op.value != "+" && op.value != "-") return expr;
            index++;
            let expr2 = termParser();
            if (expr2 == null) return null;
            expr = new OpExpr(expr, expr2, op.value);
        }
        return expr;
    }

    function termParser() {
        let expr = numParser();
        if (expr == null) return null;
        while (index < tokenList.length) {
            let op = tokenList[index];
            if (op.value != "*" && op.value != "/") return expr;
            index++;
            let expr2 = numParser();
            if (expr2 == null) return null;
            expr = new OpExpr(expr, expr2, op.value);
        }
        return expr;
    }

    function numParser() {
        if (tokenList.length > index && tokenList[index].tokenType == "num") {
            let numExpr = new NumExpr(tokenList[index].value);
            index++;
            return numExpr;
        }
        return null;
    }
}
```