main.jsにイベントの実装


```js:main.js

//計算ボタンが押された時にbuttonClickが呼ばれるようにする
document.getElementById("button").onclick = buttonClick;

//計算ボタンが押された時に呼ばれる関数
function buttonClick() {
// document.getElementById("タグid").value でテキストボックスなどに入力された値を取得できる。
    alert(document.getElementById("input").value);
}

```