## 前提
* yarnが導入済み
* gitクライアントとしてsourceTreeを使用する
* エディターはatomを使用

## 手順
### create-react-app 導入
```
$yarn install create-react-app
```

### 新規プロジェクト作成
```
$create-react-app my-app

いろいろ出力し・・・以下が出れば完了
:
:
Success! Created my-app5 at /Users/yusukemisawa/dev/js/my-app5
Inside that directory, you can run several commands:

  yarn start
    Starts the development server.

  yarn run build
    Bundles the app into static files for production.

  yarn test
    Starts the test runner.

  yarn run eject
    Removes this tool and copies build dependencies, configuration files
    and scripts into the app directory. If you do this, you can’t go back!

We suggest that you begin by typing:

  cd my-app
  yarn start

Happy hacking!
```

### リポジトリ作成
作成手段はなんでも良いが使い慣れているSouceTreeでやる。（GHEアカウントは設定済とする）

1. リポジトリブラウザの「＋新規リポジトリ」ボタン押下し、「ローカルリポジトリを作成」を選択。
2. 作成したmy-appを保存先にし、「リモートリポジトリも作成」にチェックを入れて「作成」ボタン押下
3. リモートリポジトリ作成画面では「プライベートリポジトリです」チェックは外す（GHEはプライベートリポジトリは有料）
4. 作成後GHE上にリポジトリができていることを確認する。

### プロジェクトのpackage.jsonの設定
#### 初期化
ターミナルに戻り
```
$cd my-app 
$yarn init
# github連携のため必要
$yarn add --dev gh-pages
```
全部Enter押してるだけで良い。package.jsonが更新される

#### package.jsonの編集
以下3行を追記する
```
+ "homepage": "http://yusukemisa.github.io/my-app5"

  "scripts": {
    :
+   "predeploy": "npm run build",
+　　　　　　"deploy": "gh-pages -d build"
  },

```

### もうデプロイ
```
$yarn run deploy
```

#### デプロイ結果確認
```
open http://yusukemisa.github.io/my-app5
```
