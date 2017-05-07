## process
* process はグローバルオブジェクトで、どこからでもアクセスすることができます。
* EventEmitter のインスタンスです。

consoleもグルーバルオブジェクト

### processのラインナップ
* process.argv
```
argv[0]:node本体のパス
argv[1]:実行ファイルパス
argv[2以降]:引数
```

* process.stdin
```
process.stdin.resume();
process.stdin.setEncoding('utf8');

process.stdin.on('data', function (chunk) {
  process.stdout.write('data: ' + chunk);
});
```
## イベント駆動制御
