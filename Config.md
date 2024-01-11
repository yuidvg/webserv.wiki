[RustでJSONパーサーをフルスクラッチで実装する
](https://qiita.com/togatoga/items/9d600e20325775f09547#json%E3%83%91%E3%83%BC%E3%82%B5%E3%83%BC%E3%81%AE%E5%AE%9F%E8%A3%85)<br>
↑このサイトを参考にパースを行っていく。


### 各ディレクティブの設定
Defaultの値が設定されている箇所はnginxに合わせている。

### serverコンテキストのみで使用可能
**`server_name`**: `string`<br>
Default: server_name "";
> 受け取れる引数は1つのみ。(それ以外はerror)<br>
> server_nameを必ず設定する必要がある。<br>
> listenディレクティブにIPアドレスとポート番号の組合せは設定出来ない。<br>
> 最初に定義されたサーバーがデフォルトサーバーになる。<br>
> ワイルドカードと正規表現は使用禁止。<br>

**`listen`**: `int` 
ポート番号

Default: listen 80;

> 受け取れる引数は1つのみ。(それ以外はerror)<br>
> IPアドレスとポート番号の組合せは設定出来ない。<br>
> ホスト:ポートは最初に定義されたサーバーがデフォルトサーバーになる。<br>
> 明示的にdefault_serverは設定出来ない。<br>

**`location`**: `string`<br>

リクエストURIに対する設定を定義 <br>
locationは前方一致、location_backの場合は後方一致<br>
> プレフィックスロケーションが最長のものが優先される。<br>
> ネストは使用禁止。<br>
> ワイルドカードと正規表現は使用禁止。<br>

### locationコンテキストのみで使用可能
**`allow_method`**: `string` | `vector<string>`  
許可されるHTTPメソッド（`GET`, `POST`, `DELETE`）
> 特定のルートで許可されるHTTPメソッドを定義する。<br>
> この指定により、特定のルートに対するリクエストメソッドを制限することができる。<br>
> メソッドは最大3つまで指定できる<br>


**`cgi_executor `**: `vector<std::string>`<br>
cgiを実行する拡張子。拡張子には複数の種類が設定できる(例:.php)

**`upload_path`**: `string`  
アップロードされたファイルの保存先パス  

**`return`**: `std::map<int, std::string>`  
リダイレクト<br>
HTTPエラーコード + リダイレクト先のパス
> HTTPリダイレクション


### 両方のコンテキストで使用可能

**`root`**: `string`<br>
ドキュメントのルートディレクトリのパス<br>
**`error_page`**: `std::map<int, std::string>`  
HTTPエラーコード + カスタムエラーページのパス  
> 複数のエラーコードに対して同じエラーページを設定することは出来ない。

**`client_max_body_size`**: `size_t`  
リクエストボディの最大サイズ（バイト単位）<br>
Default: client_max_body_size 1m;<br>
> クライアントからのリクエストボディのサイズがこの値を超える場合、サーバーはエラーを返す。<br>
> 特に大きなファイルを扱う場合には、この値を適切に設定する必要がある。

**`index`**: `string`  
ディレクトリリクエスト時のデフォルトファイル名  <br>
Default: index index.html;<br>
> ディレクトリがリクエストされた際に返すデフォルトのファイルを指定する。<br>

**`autoindex`**: `bool`
ディレクトリの内容をブラウザ上で表示するか（`on` | `off`）<br>
Default: autoindex off;<br>
> `on`に設定すると、指定したディレクトリの内容を一覧表示する。<br>
> デフォルトではoffに設定されている。


<br>

### example
```config
server {
  server_name localhost;
  listen 80;

  location / {
    allow_method GET;

    root /var/www/html;
    index index.html;

    error_page 500 /server_error_page.html;
    error_page 404 /not_found.html;
  }

  location /upload {
    allow_method GET POST DELETE;

    client_max_body_size 1048576;

    root /var/www/user_uploads;
    autoindex on;
  }
}

server {
  listen 8080;
  server_name www.webserv.com;

  location / {
    root /var/www/html;
    cgi_path /bin/bash;
    index index.html;
  }
	
  location /redirect/ {
		return 301 https://42tokyo.jp;
  }
}
```


## 参考
課題PDF<br>
https://github.com/JUNNETWORKS/42-webserv/blob/main/docs/configuration.md
RFC 3986<br>
https://datatracker.ietf.org/doc/html/rfc3986#autoid-69