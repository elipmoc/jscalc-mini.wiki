構文解析を修正

```JavaScript
//構文解析をする関数
function syntacticAnalysis(tokenList) {
    let index = 0;
    return exprParser();

    //<expr>の構文解析
    //OpExprかnullのどちらかを返す
    function exprParser() {
        let expr = termParser();
        if (expr === null) return null;
        while (index < tokenList.length) {
            const opChar = tokenList[index].value;
            if (["+", "-"].includes(opChar) === false) return expr;
            index++;
            const expr2 = termParser();
            if (expr2 === null) return null;
            expr = new OpExpr(expr, expr2, opChar);
        }
        return expr;
    }

    //<term>の構文解析
    //OpExprかnullのどちらかを返す
    function termParser() {
        let expr = numParser();
        if (expr === null) return null;
        while (index < tokenList.length) {
            const opChar = tokenList[index].value;
            if (["*", "/"].includes(opChar) === false) return expr;
            index++;
            const expr2 = numParser();
            if (expr2 === null) return null;
            expr = new OpExpr(expr, expr2, opChar);
        }
        return expr;
    }

    //<num>の構文解析
    //NumExprかnullのどちらかを返す
    function numParser() {
        const token = tokenList[index];
        if (tokenList.length > index && token.tokenType === "num") {
            index++;
            return new NumExpr(token.value);
        }
        return null;
    }
}
```