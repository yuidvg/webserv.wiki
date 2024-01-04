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

# 課題要件
```
You can get some inspiration from the ’server’ part of NGINX configuration file.
NGINX 設定ファイルの「サーバー」部分からインスピレーションを得ることができます
```

> Choose the port and host of each ’server’.<br>
> 各「サーバー」のポートとホストを選択する。

>Setup the server_names or not.<br>
>サーバー名を設定する、または設定しない。

> The first server for a host:port will be the default for this host:port (that means
it will answer to all the requests that don’t belong to an other server).<br>
>  特定のホスト:ポートに対して最初に定義されたサーバーが、そのホスト:ポートのデフォルトサーバーになります

> Setup default error pages.<br>
> デフォルトのエラーページの設定

> Limit client body size<br>
> クライアントのボディサイズの制限の設定

> Setup routes with one or multiple of the following rules/configuration (routes wont
be using regexp):<br>
>  特定のURIに対するルーティングの設定。
>> Define a list of accepted HTTP methods for the route.<br>
>> ルートに対して許可されるHTTPメソッドのリストを定義。

>> Define HTTP redirections.<br>
>> HTTPリダイレクションを定義。

>> Define the directory or file where files will be searched (for example, if the URL /kapouet is routed to /tmp/www, then the URL /kapouet/pouic/toto/pouet will become /tmp/www/pouic/toto/pouet).<br>
>> ファイルが検索されるディレクトリまたはファイルを定義（例：URL /kapouetが/tmp/wwwにルートされている場合、URL /kapouet/pouic/toto/pouetは/tmp/www/pouic/toto/pouetになります）。

>> Turn on or off directory listing.<br>
>> ディレクトリリスティングをオンまたはオフにする。

>> Set a default file to answer if the request is a directory.<br>
>> リクエストがディレクトリである場合に応答するデフォルトファイルを設定。

>> Execute CGI based on certain file extensions (for example, .php).<br>
>> 特定のファイル拡張子（例：.php）に基づいてCGIを実行。

>> Make it work with POST and GET methods.<br>
>> POSTとGETメソッドで動作するようにする。

>> Make the route able to accept uploaded files and configure where they should be saved.<br>
>> ルートがアップロードされたファイルを受け入れ、それらが保存される場所を設定する。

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