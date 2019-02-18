main.jsのlexicalAnalysisを修正

```JavaScript
//字句解析---------------------------------------------------------------------------
function lexicalAnalysis(inputStr) {
    const tokenList = [];
    // 文字列の長さが0になるまで切り出し続ける
    while (inputStr.length !== 0) {
        if (addToken(numCut()));
        else if (addToken(opCut()));
        else return null;
    }
    return tokenList;

    //トークンの追加
    function addToken(parseResult) {
        if (parseResult !== null) {
            tokenList.push(parseResult);
            return true;
        }
        return false;
    }

    //数値トークンの切り出し
    //トークンオブジェクトかnullのどちらかを返す
    function numCut() {
        let i = 0;
        let buf = "";
        //isNaNで文字が数字かどうか判定できる
        //数字じゃなくなるまでbufに詰め続ける
        while (isNaN(inputStr[i]) === false) {
            buf += inputStr[i];
            i++;
        }
        if (i > 0) {
            const token = {
                value: Number(buf),
                tokenType: "num"
            };
            //slice(x)で先頭からx個だけ取り除いた文字列を取得できる
            inputStr = inputStr.slice(i);
            return token;
        }
        return null;
    }

    //演算子トークンの切り出し
    //トークンオブジェクトかnullのどちらかを返す
    function opCut() {
        if (
            ["+", "-", "*", "/"].includes(inputStr[0])
        ) {
            const token = {
                value: inputStr[0],
                tokenType: "op"
            };
            //slice(x)で先頭からx個だけ取り除いた文字列を取得できる
            inputStr = inputStr.slice(1);
            return token;
        }
        return null;
    }
}
```
