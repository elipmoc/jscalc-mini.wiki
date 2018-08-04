console.logを追加するだけ

```JavaScript
//文字列を解析して計算結果を返す関数
function calc(inputStr) {
    let results = {};
    results.tokenList = lexicalAnalysis(inputStr);
    let syntacticResult = syntacticAnalysis(results.tokenList);
    results.calcResult = syntacticResult;
    console.log(syntacticResult);
    return results;
}
```