## ■ github copilotのsubscription設定
- 有償サービスなので、支払い登録をする
- githubの自分のアカウント setting copilotから利用を開始ボタンを押す
- 接続設定はdevice(PC?)ごとに設定する必要があるようだ

## ■ vim plugin install
- https://github.com/github/copilot.vim
- vim v9の特定ver.から利用できる
- node v16以降が必要になるので、nodebrewを使ってinstall
```
//すでにnodebrewは入っていたが、node v14がセットされていたので、アップ
nodebrew ls-remote
//利用できるver.がリストアップされる
nodebrew install-binary v18.16.0
//node.jsのstable ver.を指定
nodebrew ls
nodebrew use v18.16.0
nodebrew ls
//currentが指定ver.になっていることを確認
node -v
```
- vimを起動してセットアップコマンドを打つと、途中browserを起動して、認証コードを入力する