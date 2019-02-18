main.jsのbuttonClickを修正

```JavaScript
//計算ボタンが押された時に呼ばれる関数
function buttonClick() {
    // document.getElementById("タグid").value でテキストボックスなどに入力された値を取得できる。
    const tokenList = calc(document.getElementById("input").value);
    document.getElementById("tokenResult").value = tokenListToString(tokenList);
}
```