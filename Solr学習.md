## Apache Solrとは
全文検索ライブラリApache Lucene(Java製)を用いた検索エンジンサーバー

> 全文検索とは、複数のテキストデータの中から指定したキーワードを含むテキストデータを検索する技術のこと

Luceneは結局のところ単なるライブラリに過ぎず、提供する機能を用いて全文検索の仕組みを実装できるというものである。
Solrはその実装をパッケージ化し、外部からhttpでのアクセスに対し、結果をXMLで返却するサービスを提供する
検索エンジンサーバーなのである。

IFがhttpであるため、Javaに限らずどんな言語でも扱うことができる。
（といってもSolrのクエリ作成などのライブラリを持ってる言語じゃないとキツイ）



## Solrを始める

#### 下記本家サイトよりダウンロード
http://lucene.apache.org/solr/


#### ダウンロード後展開

```
$ tar xzf solr-6.4.1.tgz
```

#### ディレクトリ構成

```
$ls
CHANGES.txt		NOTICE.txt		contrib			example
LICENSE.txt		README.txt		dist			licenses
LUCENE_CHANGES.txt	bin			docs			server
```

#### Solr起動
```
bin/solr start -e cloud -noprompt
Waiting up to 180 seconds to see Solr running on port 8983 [\]  
Started Solr server on port 8983 (pid=25199). Happy searching!
:
```

#### 起動後コンソールにアクセス
```
http://localhost:8983/solr/#/
```

![](https://github.com/yusukemisa/MONOKAKI/wiki/image/solr01.png)

#### Solr停止方法
```Bash
$bin/solr stop

Found 2 Solr nodes running! Must either specify a port using -p or -all to stop all Solr nodes on this host.
```
stopだけだと複数起動してる場合どれか指定しろと怒られる

```Bash
$bin/solr stop -all
Sending stop command to Solr running on port 7574 ... waiting up to 180 seconds to allow Jetty process 25043 to stop gracefully.
Sending stop command to Solr running on port 8983 ... waiting up to 180 seconds to allow Jetty process 25199 to stop gracefully.
$ 
```
若干時間が掛かる（1分くらい）

#### 各コマンドに-helpオプションで使い方確認が可能
```Bash
$bin/solr stop -help

Usage: solr stop [-k key] [-p port] [-V]

  -k <key>      Stop key; default is solrrocks

  -p <port>     Specify the port the Solr HTTP listener is bound to

  -all          Find and stop all running Solr servers on this host

  NOTE: To see if any Solr servers are running, do: solr status
```

#### サーバーの状態確認コマンド
```Bash
$bin/solr status

No Solr nodes are running.

$bin/solr start
Archiving 1 old GC log files to /Users/misawa/dev/solr-6.4.1/server/logs/archived
Archiving 1 console log files to /Users/misawa/dev/solr-6.4.1/server/logs/archived
Rotating solr logs, keeping a max of 9 generations
Waiting up to 180 seconds to see Solr running on port 8983 [\]  
Started Solr server on port 8983 (pid=26918). Happy searching!

$bin/solr status

Found 1 Solr nodes: 

Solr process 26918 running on port 8983
{
  "solr_home":"/Users/misawa/dev/solr-6.4.1/server/solr",
  "version":"6.4.1 72f75b2503fa0aa4f0aff76d439874feb923bb0e - jpountz - 2017-02-01 14:49:06",
  "startTime":"2017-03-04T07:21:48.272Z",
  "uptime":"0 days, 0 hours, 0 minutes, 5 seconds",
  "memory":"28 MB (%5.7) of 490.7 MB"}

$
```

### サンプルデータの登録
```
$bin/post -c gettingstarted docs/
java -classpath /Users/misawa/dev/solr-6.4.1/dist/solr-core-6.4.1.jar -Dauto=yes -Dc=gettingstarted -Ddata=files -Drecursive=yes org.apache.solr.util.SimplePostTool docs/
SimplePostTool version 5.0.0
Posting files to [base] url http://localhost:8983/solr/gettingstarted/update...
:
POSTing file SolrVelocityResourceLoader.html (text/html) to [base]/extract
POSTing file VelocityResponseWriter.html (text/html) to [base]/extract
4653 files indexed.
COMMITting Solr index changes to http://localhost:8983/solr/gettingstarted/update...
Time spent: 0:01:29.433
$
```