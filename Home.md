[Abstruct](https://www.icloud.com/freeform/020r0oJjYvgoj6yth9fZhmEvg#webserv)
![image](https://github.com/yuidvg/webserv/assets/27997221/b9669e22-00c5-43d2-81a7-487094f4b61a)
<img width="2941" alt="image" src="https://github.com/yuidvg/webserv/assets/27997221/9bee19fc-40d3-4505-8849-6e9bf7c47478">


**実装の流れ**
> 1. **configファイルを読み込む**<br>
> configファイルの解析<br>
> 構造体に代入<br>
> 2. **socket間通信**<br>
> NonBlockingI/O多重化<br>
> HTTPリクエストの解析<br>
> CGIリクエストを送信する。<br>
> CGIレスポンスを受け取る。<br>
> HTTPレスポンスを作成&送信<br>
> 
> 3. **CGI**

### 1. configファイルを読み込む

### 2. socket間通信

[クラスで実装した記事](https://qiita.com/hayashier/items/73168c08451896914da5#%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88)

### 3. HTTPリクエストのパース
HTTPリクエストは3つに分割する。1.リクエストライン、2.ヘッド、3.ボディ。

### 4. CGIリクエストを送信する。

### 5. CGIレスポンスを受け取る。

### 6. HTTPレスポンスを送信する。