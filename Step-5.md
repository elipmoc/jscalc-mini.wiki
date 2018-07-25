main.jsのbuttonClickを修正

```JavaScript
//計算ボタンが押された時に呼ばれる関数
function buttonClick() {

    let result = calc(document.getElementById("input").value);

    let tokenResult =
        document.getElementById("tokenResult");
    tokenResult.value = "";

    for (let token of result)
        tokenResult.value += token.tokenType + " : " + token.value + "\r\n";
}
```