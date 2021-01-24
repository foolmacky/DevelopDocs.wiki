## ■vim setup
https://www.vim.org/<br>
sourceから最新版をmake , make installで入れる<br>
cui版でありながら、普通にマウスも使える。gvimはいらないかもしれない。

### vim-plug
vim ver.8からは標準のplugin機能が、実装されたものの、多くのプラグインがこれを使うので、入れる

### jelly beans
https://www.vim.org/scripts/script.php?script_id=2555
一部の設定は上書きする

### vim-lsp
vimのlangage server client<br>
https://github.com/prabirshrestha/vim-lsp

### go-pls
vimのgolang langage server<br>
GO111MODULE=on go get golang.org/x/tools/gopls@latest<br>
https://github.com/golang/tools/blob/master/gopls/README.md

### govim(not vim-go)
vimのlanguage server clientを使ってgolangをハンドリングするplugin<br>
https://github.com/govim/govim<br>
:cw でエラー内容などがcondole windowに表示される。エラーが解消すると、メッセージは消える。<br>
オムニ補完を起動するにはc-x,c-oを打鍵する必要がある。<br>
オムニ補完モードに入ると、自動的にトップにウインドウが開くが、これをしない方法はないのか？<br>
<br>
言語ごとに、その言語をハンドリングするpluginと、言語ごとのlanguage serverが必要になる<br>
プログラムソースを編集開始する前には、今回のソースのlanguage serverに着替えてから編集を開始する（当然か？）
## ■Go Debugg suppoort
### delve
https://github.com/derekparker/delve<br>
go getでintallbr>
xcodeのコマンドラインは、すでにx-codeをインストール済みのため、すでにインストールされているとエラーになる
### vim-delve
https://github.com/sebdah/vim-delve<br>
https://note.com/miyazi777/n/nb2f520f91ed6
## ■vim & mouse
vim側でmouseを使えるようにしてしまうと、vim上では、iTerm2のselection -> clippboardとかの制御が、きかなくなる<br>
mac上では下に書いたclipboard設定をすることで、yancからc+vでブラウザの画面などに貼り付けられる
## ■日本語
入力ソース設定onVim
* ESCをおしたら日本語入力を切る
* google日本語入力の設定で対応 環境設定画面 一般->キー設定の選択で、編集ドロップダウンでエントリーをを追加
* この設定をすると、タスクバーの表示が日本語のまま、入力は英数になったりする。表示の制御がちゃんとできていない
* 日本語をONにしたらinsert modeにする: これはまだ手段が見つかっていない
* https://www.soum.co.jp/misc/vim-no-susume/12/
## ■vim & clipboard
:set clipboard=unnamed<br>
で、pがシステムのクリップボードから貼り付ける形に設定変更した<br>
yはシステムのクリップボードにyancするようになる