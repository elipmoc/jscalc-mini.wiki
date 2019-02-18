
main.jsを書き換えます

```JavaScript

//計算ボタンが押された時にbuttonClickが呼ばれるようにする
document.getElementById("button").onclick = buttonClick;

//計算ボタンが押された時に呼ばれる関数
function buttonClick() {
   // document.getElementById("タグid").value でテキストボックスなどに入力された値を取得できる。
   let result = calc(document.getElementById("input").value);
   // resultの値を字句解析結果テキストエリアに表示させる
   document.getElementById("tokenResult").value = result;
}

//文字列を解析して計算結果を返す関数
function calc(inputStr) {
    let result = lexicalAnalysis(inputStr);
    return result;
}

//字句解析---------------------------------------------------------------------------
function lexicalAnalysis(inputStr) {
    return "hogehoge";
}


```
