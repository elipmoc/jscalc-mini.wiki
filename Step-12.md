calcを修正

```JavaScript
//文字列を解析して計算結果を返す関数
function calc(inputStr) {
    let results = {};
    results.tokenList = lexicalAnalysis(inputStr);
    let syntacticResult = syntacticAnalysis(results.tokenList);
    results.calcResult = syntacticResult == null ? "構文解析が失敗しました" : syntacticResult.result();
    console.log(syntacticResult);
    return results;
}
```