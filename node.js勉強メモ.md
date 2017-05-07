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

標準入力に対する Readable Stream。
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
## イベント
#### イベントを生成するオブジェクトはEventEmitterのインスタンス
例）
* net.Server
* fs.readStream

EventEmitterは全てのイベント処理の大元。
```
このonの定義クラス
xxx.on('date', function(){
   // onは指定されたイベント（第一引数）に対するリスナー配列の最後にリスナー（第二引数）を追加します。
   何かの処理（リスナー）
});
```
> 関数をオブジェクトにア
タッチすることができ、それはイベントが生成された時に実行されます。 
> これらの関数はリスナと呼ばれます。

## ストリーム
ストリームは全てEventEmitterのインスタンス


## module

## prototype
こちらの記事参照
http://qiita.com/takeharu/items/809114f943208aaf55b3