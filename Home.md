**命名規則**
| 名前 | 命名規則   |
|------|------------|
| 変数 | camelCase  |
| 関数 | snake_case |
| クラス | PascalCase |
| ファイル | snake_case |
| 定教 | CONSTANT_CASE |

**実装の流れ**
> 1. **configファイルを読み込む**<br>
> configファイルの解析<br>
> 構造体に代入<br>
> 2. **socket間通信**<br>
> NonBlockingI/O多重化<br>
> HTTPリクエストの解析<br>
> [後]CGI<br>
> HTTPレスポンスを作成&送信<br>
> 
> 3. **CGI**

### 1. configファイルを読み込む

### 2. socket間通信

[クラスで実装した記事](https://qiita.com/hayashier/items/73168c08451896914da5#%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88)

### 3. HTTPリクエストのパース
HTTPリクエストは3つに分割する。1.リクエストライン、2.ヘッド、3.ボディ。

### 4. CGIリクエストを送信する。
CGIリクエストを作成する。

### 5. CGIレスポンスを受け取る。
CGIレスポンスを受け取る。

### 6. HTTPレスポンスを送信する。