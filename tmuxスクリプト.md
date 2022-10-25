## ■ 基本的なtmuxのコマンド
- デタッチ ctrl+b + d
- アタッチ tmux a
- プロセスが複数ある場合 tmux ls でプロセスがリストアップされる
- プロセス0を指定してアタッチ tmux a -t 0

## ■ 設定ファイル
```
cat .tmux.conf
setw -g mode-mouse on
set -g mouse-select-pane on
set-option -g default-terminal screen-256color
set -g terminal-overrides 'xterm:colors=256'

bind S set-window-option synchronize-panes
```
- ctrl+b S で入力モード(paneすべて同じコマンドか、独立か)切り替えが可能

## ■ 起動スクリプト
- 複数のサーバに接続する場合は、予め接続対象のサーバのリストを作成しておくとその後柔軟にオペレーションできるので、その前提
```
#!/bin/sh

usage() {
}
```