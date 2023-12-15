## Directivesの設定と値の組合せ
### サーバーブロック
**`server_name`**: `string` | `int`  
ホスト名 | ドメイン名 | IPアドレス | NULL (これらの組合せ可能)
> 未定義のサーバー名がリクエストされた場合、ステータスコード[444]を返す。<br>
> サーバ名のマッチングに関しての説明 → [issue#19](https://github.com/yuidvg/webserv/issues/19#issuecomment-1857118449)

**`listen`**: `int`  
ポート番号 (オプションで _`default_server`_ `string型` を追加可能) <br>
> 複数のサーバーブロックが同じポートでリッスンしている場合、デフォルトサーバーが明示的に指定されていないと、最初のサーバーブロックがデフォルトサーバーとして扱われる。

**`root`**: `string`<br>
ドキュメントのルートディレクトリのパス

**`location`**: `string`<br>
リクエストURIに対する設定を定義 <br>
> リクエストURIのマッチングに関しての説明 → [issue#19](https://github.com/yuidvg/webserv/issues/19#issuecomment-1855593688)

### ルーティングブロック

**`error_page`**: `int` + `string`  
HTTPエラーコード + カスタムエラーページのパス  
> 特定のHTTPエラーコードが発生した際に表示するカスタムエラーページを指定する。<br>
> 複数のエラーコードに対して同じエラーページを設定することが可能。

**`client_max_body_size`**: `size_t`  
リクエストボディの最大サイズ（バイト単位）  
> クライアントからのリクエストボディのサイズがこの値を超える場合、サーバーはエラーを返す。<br>
> 特に大きなファイルを扱う場合には、この値を適切に設定する必要がある。

**`cgi_path`**: `string`  
CGIスクリプトのファイルパス  
> CGIスクリプトを実行するためのファイルパスを指定する。<br>
> CGIスクリプトはサーバー側で動的なコンテンツを生成するために使用される。

**`autoindex`**: `bool`  
ディレクトリの内容をブラウザ上で表示するか（`on` | `off`）  
> `on`に設定すると、指定したディレクトリの内容を一覧表示する。<br>
> ディレクトリ内のファイル一覧をユーザーに提示したい場合に有効。

<br><br><br>
## 参考サイト
>HTTPステータスコード <br>
> → [IIS での HTTP 状態コード](https://learn.microsoft.com/ja-jp/troubleshoot/developer/webapps/iis/www-administration-management/http-status-code)

> configファイルのsample code、構造体、ファイル構造についての説明<br>
> →[[Lv5] Webservの入り口](https://note.com/syamashi/n/nd215bd541b2e#bfea0ab4-61b5-4886-840f-b2142c09ed2a)

> Nginx公式のconfig設定<br>
> → [How nginx processes a request](https://nginx.org/en/docs/http/request_processing.html)<br>
> → [Server names](https://nginx.org/en/docs/http/server_names.html)