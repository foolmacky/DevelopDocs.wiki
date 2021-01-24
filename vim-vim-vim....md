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
