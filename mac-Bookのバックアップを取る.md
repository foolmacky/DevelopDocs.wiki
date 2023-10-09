## ■ TimeMachineでバックアップを取る
* macOS sonomaの導入に際して、念のためにmacBookのフルバックアップをTime Machineで取ることにした。
* 基本的な手順は、appleの公式ページ通りにやれば良い
  * https://support.apple.com/ja-jp/HT201250
  * メディアとしてはmercoの2TのUSB SSDメモリを購入した。このSSDは初期状態でNTFSでフォーマットされているので、macで使えるようにフォーマットしないと、バックアップ対象メディアとして認識されない
  * バックアップメディアは、バックアップ専用となり、他の用途と兼用はできない。
  * フォーマットはAPFS(Apple File System)を使うのだが、暗号化するかどうかのオプションが有る。
  * https://support.apple.com/ja-jp/guide/disk-utility/dsku19ed921c/22.0/mac/13.0
  * https://support.apple.com/ja-jp/guide/mac-help/mh15139/mac
  * フォーマットの選択によって、バックアップ時間が変わったりすると思うのだが、一旦暗号化なしで行った。
