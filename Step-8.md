main.jsの修正と追加

```JavaScript
//計算ボタンが押された時に呼ばれる関数
function buttonClick() {
    let results = calc(document.getElementById("input").value);
    let tokenResult =
        document.getElementById("tokenResult");
    tokenResult.value = "";
    for (let token of results.tokenList)
        tokenResult.value += token.tokenType + " : " + token.value + "\r\n";
    document.getElementById("calcResult").value = results.calcResult;
}

//文字列を解析して計算結果を返す関数
function calc(inputStr) {
    //トークンリストの取得
    const tokenList = lexicalAnalysis(inputStr);
    //式木の取得
    const exprTree = syntacticAnalysis(tokenList);
    //計算結果を返す
    return { tokenList: tokenList, calcResult: exprTree };
}


//一番下に追加----------------------------------------------------------------

//構文解析をする関数
function syntacticAnalysis(tokenList) {
    return 777;
}


```