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
$bin/solr start
Waiting up to 180 seconds to see Solr running on port 8983 [\]  
Started Solr server on port 8983 (pid=25199). Happy searching!
```

#### 起動後コンソールにアクセス
```
http://localhost:8983/solr/#/
```

![](https://github.com/yusukemisa/MONOKAKI/wiki/image/スクリーンショット 2017-03-04 15.55.28.png)