## plenvの導入
```
brew install plenv
```

## cpanm導入
```
plenv install-cpanm
```

### cpanmコマンドのパスを通す
以下内容の.bash_profileを作成後`source .bash_profile`
```
export PERL_LOCAL_LIB_ROOT="/Users/${ユーザー名}/perl5:$PERL_LOCAL_LIB_ROOT";
export PERL_MB_OPT="--install_base "/Users/${ユーザー名}/perl5"";
export PERL_MM_OPT="INSTALL_BASE=/Users/${ユーザー名}/perl5";
export PERL5LIB="/Users/${ユーザー名}/perl5/lib/perl5:$PERL5LIB";
export PATH="/Users/${ユーザー名}/perl5/bin:$PATH";
```

## App::revealedの導入
```
cpanm App::revealup
```

### なんか足りないらしい
```
! Installing the dependencies failed: Module 'Plack' is not installed, Module 'File::ShareDir' is not installed
! Bailing out the installation for App-revealup-0.21.
```

## 強引に押し通る
```
cpanm --force File::ShareDir::Install
↓
cpanm App::revealup
```
