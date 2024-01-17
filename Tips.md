## Debugger
### bind()が失敗する問題。
Debuugerのプロセスが使用後にも残っている場合がある。<br>
次のコマンドで探すことができる。<br>
`ps aux | grep lldb-mi`<br>
debuggerのプロセスをkillすることによって問題解決ができる。