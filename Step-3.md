
main.jsのbuttonClick関数を書き換えます。

```JavaScript

//計算ボタンが押された時に呼ばれる関数
function buttonClick() {
   // document.getElementById("タグid").value でテキストボックスなどに入力された値を取得できる。
   const tokenList = calc(document.getElementById("input").value);
    //トークンリストを字句解析結果テキストエリアに表示させる
   document.getElementById("tokenResult").value = tokenList;
}

//文字列を解析して計算結果を返す関数
function calc(inputStr) {
    const tokenList = lexicalAnalysis(inputStr);
    return tokenList;
}

//字句解析---------------------------------------------------------------------------
function lexicalAnalysis(inputStr) {
    return "hogehoge";
}


```

calcという計算式を処理して結果を返す関数を定義して、
buttonClick関数でそれを呼び出すようにします。
先ほど、alertで表示していたものをcalc関数に引数として渡しています。

さらにcalc関数はlexicalAnalysis関数を呼び出します。
lexicalAnalysisは字句解析処理をする関数になります。
字句解析の処理は複雑なのでとりあえず"hogehoge"と返すだけにしておきます。

calc関数は計算結果を返すことを期待していますが、まだそこまで実装できないのでとりあえずlexicalAnalysisの結果をそのまま返します。
