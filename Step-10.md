console.logを追加するだけ

```JavaScript
//文字列を解析して計算結果を返す関数
function calc(inputStr) {
   //トークンリストの取得
    const tokenList = lexicalAnalysis(inputStr);
    //式木の取得
    const exprTree = syntacticAnalysis(tokenList);
    console.log(exprTree);
    //計算結果を返す
    return { tokenList: tokenList, calcResult: exprTree};
}
```