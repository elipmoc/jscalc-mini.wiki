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
    let results = {};
    results.tokenList = lexicalAnalysis(inputStr);
    let syntacticResult = syntacticAnalysis(results.tokenList);
    results.calcResult = syntacticResult;
    return results;
}


//一番下に追加----------------------------------------------------------------

//構文解析をする関数
function syntacticAnalysis(tokenList) {
    return 777;
}


```