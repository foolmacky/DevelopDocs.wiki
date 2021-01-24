## ■iTerm2を入れる
普通にダウンロードして、導入。<br>
color設定、右クリックにpaste設定

## ■karabinerElement
ダウンロードして導入<br>
設定はcaps lock -> 左ctrl<br>
右option -> command<br>
サイトからテンプレートを導入してctrl+{ -> ESC

## ■symantec norton
ライセンスを拡張更新(無料)して、インストール

## ■ranger
sourceからinstall<br>
.zshrcに設定を入れる
```
PROMPT="%B%F{051}%n > %f%b"
[ -n "$RANGER_LEVEL" ] && PROMPT="%B%F{red}R $PROMPT"
ranger() {
	if [ -z "$RANGER_LEVEL" ]; then
		/usr/local/bin/ranger "$@"
	fi
}

alias rng=ranger
alias ls ='ls -G'

bindkey -v
bindkey '^P' history-beginning-search-backward
bindkey '^N' history-beginning-search-forward

if which plenv > /dev/null; then evel "$(plenv init - zsh)"; fi
```
## ■shiftIt
インストール、keyバインディング設定
## ■golang
brewで最新版がinstallできる。<br>
updateする場合はbrew upgrade go
* goのサイトにはmac用pkgも用意されているが、導入される場所がbrew版と異なる
