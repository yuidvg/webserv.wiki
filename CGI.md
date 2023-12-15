**概要**
受信したHTTPリクエストをパースして、リクエストライン、ヘッダー、ボディに分ける。メソッドに応じて、レスポンスメッセージを作成する。

# パース

1. リクエストライン

2. ヘッダー

3. ボディ

# レスポンス作成




<br><br><br><br>
# 課題要件
> Do you wonder what a [CGI](https://en.wikipedia.org/wiki/Common_Gateway_Interface) is?<br>
> CGIが何か疑問に思いますか？

> Because you won’t call the CGI directly, use the full path as PATH_INFO.<br>
> CGIを直接呼び出さないため、完全なパスをPATH_INFOとして使用します。

> Just remember that, for chunked request, your server needs to unchunk it, the CGI will expect EOF as end of the body.<br>
> チャンクされたリクエストの場合、サーバーはそれをアンチャンクする必要があり、CGIは本文の終わりとしてEOFを期待することを覚えておいてください。

> Same things for the output of the CGI. If no content_length is returned from the CGI, EOF will mark the end of the returned data.<br>
> CGIの出力についても同様です。CGIからcontent_lengthが返されない場合、EOFが返されたデータの終わりを示します。

> Your program should call the CGI with the file requested as first argument.<br>
> プログラムは、最初の引数として要求されたファイルでCGIを呼び出すべきです。

> The CGI should be run in the correct directory for relative path file access.<br>
> CGIは相対パスファイルアクセスのために正しいディレクトリで実行されるべきです。

> Your server should work with one CGI (php-CGI, Python, and so forth).<br>
> サーバーは1つのCGI（php-CGI、Pythonなど）で動作するようにすべきです。

> You must provide some configuration files and default basic files to test and demonstrate every feature works during evaluation.<br>
> 評価中に各機能が動作することをテストし、示すために、いくつかの設定ファイルとデフォルトの基本ファイルを提供する必要があります。
