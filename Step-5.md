main.jsのbuttonClickを修正
calcの返り値tokenListをtokenListToStringという関数に渡しその返り値を表示するように修正。

tokenListToStringはtokenListをわかりやすい文字列へと変換する関数。

```JavaScript
//計算ボタンが押された時に呼ばれる関数
function buttonClick() {
    // document.getElementById("タグid").value でテキストボックスなどに入力された値を取得できる。
    const tokenList = calc(document.getElementById("input").value);
    //トークンリストを字句解析結果テキストエリアに表示させる
    document.getElementById("tokenResult").value = tokenListToString(tokenList);
}

//tokenListを文字列に結合して返す
function tokenListToString(tokenList) {
    let str = "";
    for (const token of tokenList)
        //JavaScriptのテンプレートリテラルという機能を使用「`」はバッククォートと読む
        str += `${token.tokenType} : ${token.value}\r\n`;
    return str;

    /*別解

    たった一行で書けるスマートな方法
    return tokenList.reduce((acc, token) => acc + `${token.tokenType} : ${token.value}\r\n`, "");

    */
}
```