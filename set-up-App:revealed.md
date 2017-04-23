## plenvの導入
```
brew install plenv
```
___
## cpanm導入
```
plenv install-cpanm
```
___
### cpanmコマンドのパスを通す
以下内容の.bash_profileを作成後`source .bash_profile`
```
export PERL_LOCAL_LIB_ROOT="/Users/${ユーザー名}/perl5:$PERL_LOCAL_LIB_ROOT";
export PERL_MB_OPT="--install_base "/Users/${ユーザー名}/perl5"";
export PERL_MM_OPT="INSTALL_BASE=/Users/${ユーザー名}/perl5";
export PERL5LIB="/Users/${ユーザー名}/perl5/lib/perl5:$PERL5LIB";
export PATH="/Users/${ユーザー名}/perl5/bin:$PATH";
```
___
## App::revealedの導入
```
cpanm App::revealup
```
___
### なんか足りないらしい
```
! Installing the dependencies failed: Module 'Plack' is not installed, Module 'File::ShareDir' is not installed
! Bailing out the installation for App-revealup-0.21.
```
___
## 強引に押し通る
```
cpanm --force File::ShareDir::Install
↓
cpanm App::revealup
```
うまくいったっぽい
___
## スライドを試す
以下のようなスライドをつくる`https://metacpan.org/pod/App::revealup`のサンプルを使用

```
## This is an H2 Title
 
Description... The horizontal slide separator characters are '---'
 
---
 
## This is second title
 
The vertical slide separator characters are '___'
 
___
 
## This is a third title
 
---
 
## This is a forth title
<!-- .slide: data-background="#f70000" data-transition="page" -->
 
You can add slide attributes like above.
```

### 実行コマンド
```
revealup server slide001.md
```

---
## 表示結果

ブラウザいっぱいに表示されるためプレゼン時はブラウザを見せるだけで良い。

スライドの操作は上下左右の矢印ででき、さらにescキーでスライドの一覧表示、選択ができる。

![](https://github.com/yusukemisa/MONOKAKI/wiki/image/slideImage001.png)

---
## スライドを作るには

#### スライドの単位
H2ヘッダ内のコンテンツが一枚のスライドとして扱われる。

#### スライドの操作

* 水平方向に動かしたいスライドの場合は　'---'　（ハイフン３つ）
* 垂直方向に動かしたいスライドは　'___' (アンダースコア３つ)

---

## よくないところ
ソース中のH2ヘッダは無視されずスライドの区切りとして認識される模様。。

このページ自体もスライドにできるようにしているが、` ``` `で囲んでいるサンプルのスライドも独立したスライドとして認識される。

## 試行錯誤
スライドが真ん中寄せになるのは気持ち悪い。

タイトルはセンタリング、本文は左寄せとしたいが、、、
