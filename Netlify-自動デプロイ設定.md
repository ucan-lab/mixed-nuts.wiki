## 目的

```
$ npm run dep
```

このコマンドで手動デプロイが行えますが、面倒ですよね？
masterブランチにプッシュされたタイミングで自動的に最新の状態にデプロイする設定を行います。

## 手順

https://app.netlify.com/account/sites

<img width="1222" alt="2018-02-03 13 32 44" src="https://user-images.githubusercontent.com/35098175/35763191-ffe9d0f0-08e9-11e8-9c61-6c9fd75514ac.png">

`New site from Git` から選択

<img width="1221" alt="2018-02-03 13 33 02" src="https://user-images.githubusercontent.com/35098175/35763192-0011de2e-08ea-11e8-89c8-a9b3c124e375.png">

連携しているGitサービスを選択する。今回はGitHubを選択。

![image 2018-02-07 21-27-21](https://user-images.githubusercontent.com/35098175/35917526-cf50906c-0c51-11e8-8595-d1ff52401df2.png)

デプロイしたいリポジトリを選択する。今回は mixed-nuts を選択する。

<img width="723" alt="2018-02-03 13 34 38" src="https://user-images.githubusercontent.com/35098175/35763193-003bd0e4-08ea-11e8-8722-126d48a24027.png">

デプロイしたいリポジトリ、ブランチを選択する。
ビルドコマンド： `npm run production`
公開ディレクトリ： `public/`

`Deploy site` ボタンを押下する。

<img width="1232" alt="2018-02-03 13 36 32" src="https://user-images.githubusercontent.com/35098175/35763194-007929ee-08ea-11e8-8e33-7076c9ec4d2f.png">

`Site deploy in progress` のデプロイ中のメッセージが消えるまでしばらく待つ。

<img width="909" alt="2018-02-03 14 09 36" src="https://user-images.githubusercontent.com/35098175/35763279-1272dc38-08ec-11e8-8ba7-1cbbbe0fb187.png">

URLが表示されたらデプロイ完了です。
アクセスして問題なければ自動デプロイの設定は完了です。

以降はmasterブランチにpushされるたびに自動デプロイされます。