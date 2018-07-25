main.jsのlexicalAnalysisを修正

```JavaScript
//字句解析---------------------------------------------------------------------------
function lexicalAnalysis(inputStr) {
    let tokenList = new Array();
    // 文字列の長さが0になるまで切り出し続ける
    while (inputStr.length != 0) {
        if (addToken(numParser()));
        else if (addToken(opParser()));
        else {
            tokenList.push({ tokenType: "error", value: "字句解析が失敗しました" });
            return tokenList;
        }
    }
    return tokenList;

    //トークンの登録
    function addToken(parseResult) {
        if (parseResult != null) {
            tokenList.push({
                value: parseResult.value,
                tokenType: parseResult.tokenType
            });
            return true;
        }
        return false;
    }

    //数値トークンの切り出し
    function numParser() {
        let i = 0;
        let buf = "";
        //isNaNで文字が数字かどうか判定できる
        while (isNaN(inputStr[i]) == false) {
            buf += inputStr[i];
            i++;
        }
        if (i > 0) {
            let result = {
                value: Number(buf),
                tokenType: "num"
            };
            //slice(x)で先頭からx個だけ取り除いた文字列を取得できる
            inputStr = inputStr.slice(i);
            return result;
        }
        return null;
    }

    //演算子トークンの切り出し
    function opParser() {
        if (
            inputStr[0] == "+" ||
            inputStr[0] == "-" ||
            inputStr[0] == "*" ||
            inputStr[0] == "/"
        ) {
            let result = {
                value: inputStr[0],
                tokenType: "op"
            };
            //slice(x)で先頭からx個だけ取り除いた文字列を取得できる
            inputStr = inputStr.slice(1);
            return result;
        }
        return null;
    }
}
```
