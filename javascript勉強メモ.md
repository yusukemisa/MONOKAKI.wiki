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
古い？書き方
```
process.stdin.resume();
process.stdin.setEncoding('utf8');

process.stdin.on('data', function (chunk) {
  process.stdout.write('data: ' + chunk);
});
```
node公式の記載
```
process.stdin.setEncoding('utf8');

process.stdin.on('readable', () => {
  var chunk = process.stdin.read();
  if (chunk !== null) {
    process.stdout.write(`data: ${chunk}`);
  }
});

process.stdin.on('end', () => {
  process.stdout.write('end');
});
```
## イベント駆動制御
