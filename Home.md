VIPSのinsight構築手順がよくわからなかったのでメモ

構築環境
Ubuntu 16.04

まず、node v6を使うために準備。
```
git clone https://github.com/creationix/nvm.git ~/.nvm
. ~/.nvm/nvm.sh
nvm install v6
```
まあ真ん中の1行は`.bashrc`に書き込んでおくと楽。
あと、`nvm use v6`も書いておけば起動時からnodeのバージョン指定ができるので楽。

次はbitcoreのビルドかな、まあここは省略。

次に、海野さんのライブラリをインストール
```
npm install -g git://github.com/vips-wallet/vipstarcoincore-node.git
```
そしてフォルダ作成
```
vipstarcoincore-node create mynode
```

とりあえずここまで。