calcを修正

```JavaScript
//文字列を解析して計算結果を返す関数
function calc(inputStr) {
    //トークンリストの取得
    const tokenList = lexicalAnalysis(inputStr);
    if (tokenList === null)
        return { tokenList: [], calcResult: "字句解析が失敗しました" };
    //式木の取得
    const exprTree = syntacticAnalysis(tokenList);
    if (exprTree === null)
        return { tokenList: tokenList, calcResult: "構文解析が失敗しました" };
    //計算結果を返す
    return { tokenList: tokenList, calcResult: exprTree.result() };
    // return { tokenList, calcResult: exprTree.result() };でもOK(キーと変数名が一緒なら省略できる)
}
```