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
- 複数のサーバに接続する場合は、予め接続対象のサーバのリストを作成しておくとその後柔軟にオペレーションできるので、その前提でスクリプトを作成してみた
```
#!/bin/zsh

mtx() {
		cmd=`basename $0`
		cat << _EOT_
usege : $cmd [-s <server list file>] [-i] [-w <layout type>]
	-s text file of HOST_NAME in each lines
		if line begins '#', it is comment line.
		default is ./target
	-i each pane accept independent command input. default is NO.
	-w window split layout select : default tiled
		t : tiled
		v : even-vertical
		h : even-horizontal
		e : main-vertical
		o : main-horizontal
	-h show this message
_EOT_
	exit 1
}

INDEPEND=0
LAYOUT="t"
TARGET="./target"

while getopts "s:iw:h" ops
do
	case $ops in
		s)
			TARGET=$OPTARG
			;;
		w)
			LAYOUT=$OPTARG
			;;
		i)
			INDEPEND=1
			;;
		h)
			mtx
			;;
	esac
done

tmux start-server
tmux new-session -d -n tmux-ssh-window -s tmux-ssh

while read line;
do
	echo $line | grep '^#'
	if [ $? -eq 1 ]; then
		tmux split-window -v -t tmux-ssh-window
		tmux send-keys "ssh $line" C-m
		tmux select-layout -t tmux-ssh-window tiled
	fi
done < $TARGET

tmux kill-pane -t 0

tmux select-window -t tmux-ssh-window
tmux select-pane -t 0

if [ $LAYOUT = 't' ]; then
	tmux select-layout -t tmux-ssh-window tiled
elif [ $LAYOUT = 'v' ]; then
	tmux select-layout -t tmux-ssh-window even-vertical
elif [ $LAYOUT = 'h' ]; then
	tmux select-layout -t tmux-ssh-window even-horizontal
elif [ $LAYOUT = 'e' ]; then
	tmux select-layout -t tmux-ssh-window main-vertical
elif [ $LAYOUT = 'o' ]; then
	tmux select-layout -t tmux-ssh-window main-horizontal
fi
if [ $INDEPEND -eq 0 ]; then
	tmux set-window-option synchronize-panes on
fi

tmux attach-session -t tmux-ssh
```