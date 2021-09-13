## ■node.jsでhttp proxyを立ててみた
* http->httpsなので、proxy自体には認証のセットアップはいらない
* https->httpsの場合は、proxy自体に認証のセットアップが必要
  * 秘密鍵、certファイル
```
CentOSなのでyumでnode.jsをインストール
npmコマンドでhttp-proxyモジュールをインストール
8行程度でhttp-proxyを記述
動作確認
```
