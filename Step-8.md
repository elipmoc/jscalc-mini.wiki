main.jsの修正と追加

```JavaScript
//計算ボタンが押された時に呼ばれる関数
function buttonClick() {
    // document.getElementById("タグid").value でテキストボックスなどに入力された値を取得できる。
    const result = calc(document.getElementById("input").value);
    //トークンリストを字句解析結果テキストエリアに表示させる
    document.getElementById("tokenResult").value = tokenListToString(result.tokenList);
    //計算結果を表示させる
    document.getElementById("calcResult").value = result.calcResult;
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