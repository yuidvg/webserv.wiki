## 進め方
* 責任者の異なる2つのbranchesをmergeする際はPRを通して行う。
* PRは対象のbranchesの責任者全員のreviewをpassする必要がある。

## Code
### Naming
| 対象 | 命名規則   |
|------|------------|
| 変数 | camelCase  |
| 関数 | camelCase |
| 型名 | PascalCase |
| ファイル名 | camelCase |
| 定教 | CONSTANT_CASE |

### Format
clang formatを使用
```
BasedOnStyle: Microsoft
InsertNewlineAtEOF: true
```
