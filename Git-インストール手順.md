公式サイトからインストーラをダウンロードしてインストールする方法とhomebrewを使ってインストールする方法の2通りあります。

## Gitのバージョン確認

Gitのインストールが完了しているとgitコマンドが使用できるようになります。
次のコマンドでGitのバージョンが表示されれば正常にインストールされています。

```
$ git --version
git version 2.15.1
```

## Gitのインストール手順（Windows, Mac）

https://git-scm.com/downloads

ここからインストーラを入手してインストールします。

## homebrewでgitをインストールする(Mac)

```
$ brew install git
```

### homebrewをインストールする

そもそもhomebrewを入れてない場合はhomebrewをインストールしましょう。

```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
