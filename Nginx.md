[公式ドキュメント](https://nginx.org/en/docs/)<br><br>


### Install方法
環境:M1mac

**brew経由でnginxのinstall**<br>
`brew install nginx`

## Nginxの使い方
**brew経由**<br>
> 起動<br>
> `brew services start nginx`
> 
> 停止<br>
> `brew services stop nginx`
<br><br>

直接起動<br>
`sudo <nginxのpath>`

直接停止<br>
`sudo <nginxのpath> -s stop`

使用中のconfigのパスを表示<br>
`nginx -t`

### アクセス方法
`curl http://localhost:80`

# Config

### nginx.conf
```

#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;

    server {
        listen       8080;
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        location / {
            root   html;
            index  index.html index.htm;
        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        #location ~ \.php$ {
        #    root           html;
        #    fastcgi_pass   127.0.0.1:9000;
        #    fastcgi_index  index.php;
        #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        #    include        fastcgi_params;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}
    include servers/*;
}

```


### 参考サイト
> Nginx公式のconfig設定<br>
> → [How nginx processes a request](https://nginx.org/en/docs/http/request_processing.html)<br>
> → [Server names](https://nginx.org/en/docs/http/server_names.html)<br>
> → [格ディレクティブの説明(context含む)](https://nginx.org/en/docs/http/ngx_http_core_module.html#error_page)<br>
> → nginxのconfigのパース方法[#19](https://github.com/yuidvg/webserv/issues/19)

> webサーバーのアーキテクチャ<br>
> [2015年Webサーバアーキテクチャ序論](https://blog.yuuk.io/entry/2015-webserver-architecture)

> 非同期I/Oの良さを「マルチスレッド」「マルチプロセス」と比較し解説している。<br>
> [Webサーバーアーキテクチャ進化論2023](https://blog.ojisan.io/server-architecture-2023/)

<br><br>

## [Config] Directivesの設定と値の組合せ

### serverコンテキストのみで使用可能
**`server_name`**: `string` 
ホスト名 | ドメイン名 | NULL (これらの組合せ可能)
> listenディレクティブにIPアドレスとポート番号を設定する事でサーバー名を省略できる。<br>
> 未定義のサーバー名がリクエストされた場合、ステータスコード[444]を返す。<br>
> 正規表現とワイルドカードを使用できる。<br>
> サーバー名のサンプルコードや詳細　→ https://nginx.org/en/docs/http/ngx_http_core_module.html#error_page<br>
> サーバ名のマッチングに関しての説明 → [issue#19](https://github.com/yuidvg/webserv/issues/19#issuecomment-1857118449)

**`listen`**: `int`  
ポート番号 | IPアドレス (オプションで _`default_server`_ `string型` を追加可能) <br>
> 複数のサーバーブロックが同じポートでリッスンしている場合、デフォルトサーバーが明示的に指定されていないと、最初のサーバーブロックがデフォルトサーバーとして扱われる。

### locationコンテキストのみで使用可能
**`allow_method`**: `string` | `vector<string>`  
許可されるHTTPメソッド（`GET`, `POST`, `DELETE`）  
> 特定のルートで許可されるHTTPメソッドを定義する。<br>
> この指定により、特定のルートに対するリクエストメソッドを制限することができる。

**`cgi_path`**: `string`  
CGIスクリプトのファイルパス  
> CGIスクリプトを実行するためのファイルパスを指定する。<br>
> CGIスクリプトはサーバー側で動的なコンテンツを生成するために使用される。

**`upload_path`**: `string`  
アップロードされたファイルの保存先パス  
> ファイルアップロードを受け入れるルートで、アップロードされたファイルが保存される場所を指定する。<br>
> アップロードされたファイルを適切なディレクトリに保存するために使用する。

### 両方のコンテキストで使用可能
**`location`**: `string`<br>
リクエストURIに対する設定を定義 <br>
> リクエストURIのマッチングに関しての説明 → [issue#19](https://github.com/yuidvg/webserv/issues/19#issuecomment-1855593688)

**`root`**: `string`<br>
ドキュメントのルートディレクトリのパス

**`error_page`**: `int` + `string`  
HTTPエラーコード + カスタムエラーページのパス  
> 特定のHTTPエラーコードが発生した際に表示するカスタムエラーページを指定する。<br>
> 複数のエラーコードに対して同じエラーページを設定することが可能。

**`client_max_body_size`**: `size_t`  
リクエストボディの最大サイズ（バイト単位）  
> クライアントからのリクエストボディのサイズがこの値を超える場合、サーバーはエラーを返す。<br>
> 特に大きなファイルを扱う場合には、この値を適切に設定する必要がある。

**`index`**: `string`  
ディレクトリリクエスト時のデフォルトファイル名  
> ディレクトリがリクエストされた際に返すデフォルトのファイルを指定する。<br>
> nginxのindexに関しての説明 → [公式Document](https://nginx.org/en/docs/http/ngx_http_index_module.html)

**`autoindex`**: `bool`  
ディレクトリの内容をブラウザ上で表示するか（`on` | `off`）  
> `on`に設定すると、指定したディレクトリの内容を一覧表示する。<br>
> ディレクトリ内のファイル一覧をユーザーに提示したい場合に有効。
> https://nginx.org/en/docs/http/ngx_http_autoindex_module.html
