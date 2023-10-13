## ■ gpgコマンドのあれこれ
秘密鍵と公開鍵を扱うコマンドが別れているので、manを参考にすること
```
//passphraseなしの鍵を作成することもできる
gpg --quick-gen-key --batch --passphrase '' hogehoge@hoge.jp

//text形式へのexport
gpg --export --armor --recipient hogehoge@hoge.jp

//公開鍵取り込み
gpg --import 鍵ファイル名
cat 鍵ファイル名 | gpg --import

//復号化
gpg --decrypt --output 出力ファイル名 <暗号化ファイル名>

//暗号化
gpg --encrypt --recipient hogehoge@hoge.jp --trust-model always --output <出力ファイル名> <元ファイル名>

//鍵リスト
gpg --list-keys

//鍵削除
gpg --delete-keys XXXXXXXX(list-keysで表示される長ーいID
```