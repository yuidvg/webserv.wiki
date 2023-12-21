例
```POST /cgi-bin/submit_form.cgi HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36
Content-Type: application/x-www-form-urlencoded
Content-Length: 36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Connection: keep-alive

name=John+Doe&email=john@example.com
```

### 構成要素
1. リクエストライン
2. ヘッダー
3. ボディ

### 1. リクエストライン
`POST /cgi-bin/submit_form.cgi HTTP/1.1`

[method] [target] [version] "\r\n"

**method**
> 実行するアクションを表わす動詞 ([GET](https://developer.mozilla.org/ja/docs/Web/HTTP/Methods/GET)、[PUT](https://developer.mozilla.org/ja/docs/Web/HTTP/Methods/PUT)、[POST](https://developer.mozilla.org/ja/docs/Web/HTTP/Methods/POST) など) または名詞 (HEAD、OPTIONS)。例えば GET はリソースを取り込むこと、POST はデータをサーバーへ送信すること (リソースを作成または変更する、あるいは返送する一時的なドキュメントを生成する) ことを示します。

> ※今回は、GET, POST, DELETEのみ。

**target**
> 通常は URLですが、プロトコル、ポート番号、ドメインの絶対パスは通常、リクエストの状況から明らかにされます。リクエスト対象の形式は、HTTP メソッドにより異なります。

**version**


### 2. ヘッダー
```Host: www.example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36
Content-Type: application/x-www-form-urlencoded
Content-Length: 36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
```


### 3. ボディ
`name=John+Doe&email=john@example.com`



### 参考
* [HTTP メッセージ](https://developer.mozilla.org/ja/docs/Web/HTTP/Messages)
