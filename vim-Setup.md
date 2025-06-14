## ■vimを使う難しさ
vimはそれぞれの用途と好みに合わせてカストマイズして使うことが大前提のエディタ<br>
ただ、そのカストマイズについて構造的に解説してくれているドキュメントが殆どないのが、初心者にとって辛い<br>
単にTIPSの集積となってしまっていて、どうアプローチし、どの部分をどのやり方でカストマイズすべきなのか、構造的に説明した文章が無いので、モヤモヤした状態のままに妥協して使っている感じになっている

## ■カストマイズの方向性
* カストマイズは.vimrcで行う<br>
* vimエディター自体の画面の設定、option設定を「:set」記述で行う<br>
* エディターのキーアサインの変更、設定を「nnormap」「onormap」記述で行う<br>
* 表示職の設定、カーソルの色設定などを記述<br>
* plugin管理ツールの設定をし、.vimrcファイルに読み込むべきpluginの設定を記述<br>
* 開発者として必要なLanguageServer、及びそのclientの設定を記述<br>
* 開発をサポートするpluginのカストマイズ設定の追加

## ■cui版vimをmac上でアプリのように起動する
* https://qiita.com/evistream/items/fbda12bbc1742dcb3bdb<br>
* apple-scriptとして設定し、アイコンも設定(アイコンは画像自体を開いてコピー&情報を表示でアイコンを選択して貼り付け)<br>
```
on run{input}
    if input is {} then
        set cmd to "vim"
    else
        set the_path to POSIX path of input
        set cmd to "vim " & quoted form of the_path
    end if

    tell application "iTerm"
        activate
        create window with profile "Vim Launcher Profile" command cmd
    end tell
end run
```
* この設定でvimを起動する場合、govimなどのように起動時に非同期でディレクトリを走査するようなPluginが設定されていると、なぜか非同期に実行されるのではなくて、起動時の初期化が終了するまで、待たされることがわかった。
* 普通にiTermを起動して、その中から実行するときには問題ないのだが。。。

## ■vim setup
https://www.vim.org/<br>
sourceから最新版をmake , sudo make installで入れる<br>
詳細はREADMEdir/* src/INSTALL src/INSTALLmac.txt を参照のこと<br>
cui版でありながら、普通にマウスも使える。gvimはいらないかもしれない。<br>
macでcompileする際には make, make test, sudo make installで入れるが、make testでエラーが出るかもしれない
```
glibtool: command not found
```
glibtoolはhomebrewを使っていれるのが楽だ。vimのINSTALL.macにstack-overflowで検索しろ、と書いてあるのは笑った
```
glibtool is "GNU Libtool". It is typically installed as libtool on most systems, 
but because macOS has its own libtool that has completely different functionality, 
it is usually installed as glibtool on macOS.

If you can't directly use homebrew to install it, 
you can duplicate the steps in its recipe, 
which you can find here: https://github.com/Homebrew/homebrew-core/blob/master/Formula/libtool.rb

For the sake of keeping this answer "working" even if homebrew goes away, 
the homepage for libtool is https://www.gnu.org/software/libtool/ 
and you can follow the instructions there for information on how to build and install it.
```
```
brew install libtool
```

### vim-plug
vim ver.8からは標準のplugin機能が、実装されたものの、多くのプラグインがこれを使うので、入れる

### jelly beans
https://www.vim.org/scripts/script.php?script_id=2555
一部の設定は上書きする

### vim-lsp
vimのlangage server client<br>
https://github.com/prabirshrestha/vim-lsp<br>
多分lspはlanguage server protocolの略で、golangのlanguage serverの名前がgo-plsだったり、pとlとsがやたら出るので混乱してしまう

## ■ 参考になるページ
* https://budougumi0617.github.io/2020/07/24/make_vimrc_with_lsp/
* https://qiita.com/kitagry/items/216c2cf0066ff046d200
* https://kitagry.github.io/blog/programmings/2020/10/vim-golang-dev/
* https://mattn.kaoriya.net/software/vim/20200106103137.htm
## ■ golang系
### go-pls
vimのgolang langage server<br>
GO111MODULE=on go get golang.org/x/tools/gopls@latest<br>
https://github.com/golang/tools/blob/master/gopls/README.md<br>
* goplsにはPATHを通していないと起動できないので、shellの設定に入れる

### govim(not vim-go) 設定からはずした
vimのlanguage server clientを使ってgolangをハンドリングするplugin<br>
https://github.com/govim/govim<br>
:cw でエラー内容などがconsole windowに表示される。エラーが解消すると、メッセージは消える。<br>
オムニ補完を起動するにはc-x,c-oを打鍵する必要がある。<br>
オムニ補完モードに入ると、自動的にトップにウインドウが開くが、これをしない方法はないのか？<br>
<br>
言語ごとに、その言語をハンドリングするpluginと、言語ごとのlanguage serverが必要になる<br>
プログラムソースを編集開始する前には、今回のソースのlanguage serverに着替えてから編集を開始する（当然か？）<br>
なぜかgovimを設定すると、vimの起動時の動作が非常に遅くなる現象が発生した。雰囲気的にはライブラリが読み込まれるのを待っている印象<br>
しばらくそのままの状態で放置していたら、何故か改善された。何かローカルでコンパイルしていたのか？
## Goのソースのpathについて
 language serverはGoのソースの定義元にジャンプしたりするときにGoのソースをリポジトリツリーに従ってサーチする。なので、mac上のソースの場所が実際のリポジトリに準拠していないと定義を探すことができず、ジャンプできない。<br>
~/go/src/github.com/hogehoge/などにcloneすること
## ■Go Imports
fmt, importsの自動設定などのために入れる
## ■Go Debugg suppoort
### delve
https://github.com/derekparker/delve<br>
go getでintall<br>
xcodeのコマンドラインは、すでにx-codeをインストール済みのため、すでにインストールされているとエラーになる
### vim-delve
https://github.com/sebdah/vim-delve<br>
https://note.com/miyazi777/n/nb2f520f91ed6
## ■vim & mouse
vim側でmouseを使えるようにしてしまうと、vim上では、iTerm2のselection -> clippboardとかの制御が、きかなくなる<br>
mac上では下に書いたclipboard設定をすることで、yancからc+vでブラウザの画面などに貼り付けられる
## ■日本語
入力ソース設定onVim
* ESCをおしたら日本語入力を切る<br>
この設定は.vimrcではなく、Google日本語入力の設定でおこなう<br>
「キー設定の選択」の「カスタム」ボタンを押し、リストの最後に設定を追加する。<br>
設定内容は「入力文字なし」「Escape」「キャンセル後IMEを無効化」<br>
ただし、「Ctrl + \[」でのエスケープは動作しない。また、キー設定で「Ctrl + \[」を入れようとするとEscapeになってしまうので設定できない<br>
と思ったら、HappyHackingだとキー設定できるみたいだ。。でも実際に設定しても、動作してないっぽい。。<br>
この設定をすると、タスクバーの表示が日本語のまま、入力は英数になったりする。表示の制御がちゃんとできていない
* 日本語をONにしたらinsert modeにする: これはまだ手段が見つかっていない
* https://www.soum.co.jp/misc/vim-no-susume/12/

## ■vim & clipboard
:set clipboard=unnamed<br>
で、pがシステムのクリップボードから貼り付ける形に設定変更した<br>
yはシステムのクリップボードにyancするようになる

## ■register 0 paste
pで上書き貼り付けを行うと、元の文字列がregister 0に入ってしまうので、次にうっかりpで貼り付けてしまう。
面倒くさいので、ちょっとダサいがCtrl+pで常にregister 0を貼り付けるようにマップした
```
inoremap <C-p> <C-r>0
noremap <C-p> "0p
```

## ■ ChatGPTをvimから使う
- ChatGPTのAPIを使うために、アカウント作成をして、API KEYを取得する
  - loginした状態で、この画面を表示させると、Keyを作成するボタンが表示されるはず
  - https://platform.openai.com/docs/quickstart/build-your-application
- mattnさんのpluginをありがたく使わせてもらう
  - [mattnさんの説明ページ](https://zenn.dev/vim_jp/articles/26eb77fea1e9a4)

## ■Multi画面の操作コマンド
* cursorの画面移動 左画面へ:\<C-w\>h 同様に j, k, l
* 画面自体を移動する 縦分割して左に:\<C-w\>H 同様に J, K, L

## ■ java Jtd-lsが使っている途中で死ぬ
* Javaの開発をすることになって、jtd-lsを使っているのだが、javaのバージョンが古いため、最新のlsだと必要条件を満たさない
* ls-settingの機能を使って最新版を入れた後、jdtの旧バージョンで上書きして使用しているが、何かの拍子で度々起動しなくなってしまう。
* 現状は別ディレクトリにバックアップしておいて、それを上書きして復旧しているが、なんだろうか。。。時間があるときにちゃんと調べる

## ■ colorschemeの変更
* 長らくJerrybeansを使っていたが、doome-oneに切り替えた。
* vim-plugの設定で導入可能
* 背景色の透明化など、いくつかの設定を追加した

## ■ 現在の.vimrc
```
call plug#begin('~/.vim/plugged')
Plug 'lifepillar/vim-colortemplate'
Plug 'nanotech/jellybeans.vim', { 'tag': 'v1.7' }
Plug 'romgrk/doom-one.vim'
Plug 'rust-lang/rust.vim'
Plug 'sebdah/vim-delve', {'for': ['go'] }
Plug 'prabirshrestha/vim-lsp'
Plug 'mattn/vim-lsp-settings'
Plug 'prabirshrestha/asyncomplete.vim'
Plug 'prabirshrestha/asyncomplete-lsp.vim'
Plug 'Shougo/vimproc.vim', {'do' : 'make'}
Plug 'Shougo/vimshell.vim'
Plug 'mattn/vim-lexiv'
Plug 'mattn/vim-goimports'
Plug 'hrsh7th/vim-vsnip'
Plug 'hrsh7th/vim-vsnip-integ'
Plug 'mattn/vim-chatgpt'
Plug 'sheerun/vim-polyglot'
Plug 'mattn/vim-treesitter'
Plug 'tpope/vim-markdown'
Plug 'previm/previm'
call plug#end()

let g:jellybeans_overrides = {
\ 'background': { 'ctermbg': 'none', '256ctermbg': 'none', 'guibg': 'none', 'guigb': 'none' },
\ 'CursorLine': { 'ctermbg': 'none', '256ctermbg': 'none', 'guibg': 'none', 'guigb': 'none' },
\ 'String': { 'guifg': '99cc66' },
\ 'Statement': { 'ctermfg': 'Blue', '256ctermfg': 'Blue' },
\}
"colorscheme jellybeans
autocmd colorscheme * highlight Normal guibg=NONE
autocmd colorscheme * highlight EndOfBuffer guibg=NONE
colorscheme doom-one

syntax enable
hi Comment	term=underline ctermfg=12 guifg=#5f9ea0
hi CursorColumn	term=reverse ctermbg=240 guibg=#483d8b
hi CursorLine	term=underline cterm=underline gui=underline ctermul=244 guisp=#696969 guibg=NONE

let g:netrw_liststyle=3
let g:netrw_altv=1
let g:netrw_alto=1

function! s:on_lsp_buffer_enabled() abort
    setlocal omnifunc=lsp#complete
    setlocal signcolumn=yes
    if exists('+tagfunc') | setlocal tagfunc=lsp#tagfunc | endif
    nmap <buffer> gd <plug>(lsp-definition)
    nmap <buffer> gt <plug>(lsp-type-definition)
    nmap <buffer> K <plug>(lsp-hover)

    let g:lsp_format_sync_timeout = 1000
    autocmd! BufWritePre *.rs,*.go call execute('LspDocumentFormatSync')
endfunction

augroup lsp_install
    au!
    " call s:on_lsp_buffer_enabled only for languages that has the server registered.
    autocmd User lsp_buffer_enabled call s:on_lsp_buffer_enabled()
augroup END

let g:lsp_async_completion = 1
let g:lsp_diagnostics_enabled = 1
let g:lsp_diagnostics_echo_cursor = 1
let g:lsp_text_edit_enabled = 0
let g:lsp_highlight_references_enabled = 1
let g:lsp_settings = {
  \   'gopls': {
  \     'initialization_options': {
  \       'usePlaceholders': v:true,
  \     },
  \   },
  \ }
let g:goimports_simplify = 1

let g:asyncomplete_auto_popup = 1
let g:asyncomplete_auto_completeopt = 0
set completeopt=menuone,noinsert,noselect,preview
autocmd! CompleteDone * if pumvisible() == 0 | pclose | endif
"let g:asyncomplete_popup_delay = 200
let g:rustfmt_autosave = 1

let g:previm_open_cmd = 'open -a Firefox'

"vim-vsnip
"imap <expr> <C-j>   vsnip#expandable()  ? '<Plug>(vsnip-expand)'         : '<C-j>'
smap <expr> <C-j>   vsnip#expandable()  ? '<Plug>(vsnip-expand)'         : '<C-j>'

" Expand or jump
imap <expr> <C-l>   vsnip#available(1)  ? '<Plug>(vsnip-expand-or-jump)' : '<C-l>'
smap <expr> <C-l>   vsnip#available(1)  ? '<Plug>(vsnip-expand-or-jump)' : '<C-l>'

" Jump forward or backward
imap <expr> <Tab>   vsnip#jumpable(1)   ? '<Plug>(vsnip-jump-next)'      : '<Tab>'
smap <expr> <Tab>   vsnip#jumpable(1)   ? '<Plug>(vsnip-jump-next)'      : '<Tab>'
imap <expr> <S-Tab> vsnip#jumpable(-1)  ? '<Plug>(vsnip-jump-prev)'      : '<S-Tab>'
smap <expr> <S-Tab> vsnip#jumpable(-1)  ? '<Plug>(vsnip-jump-prev)'      : '<S-Tab>'

" Select or cut text to use as $TM_SELECTED_TEXT in the next snippet.
" See https://github.com/hrsh7th/vim-vsnip/pull/50
nmap        s   <Plug>(vsnip-select-text)
xmap        s   <Plug>(vsnip-select-text)
nmap        S   <Plug>(vsnip-cut-text)
xmap        S   <Plug>(vsnip-cut-text)

"quickfix
"autocmd QuickfixCmdPost make,grep,vimgrep if len(getqflist()) != 0 | copen | endif
autocmd QuickfixCmdPost *grep* cwindow
"nnoremap <silent> <C-n> :<C-n>cnext<CR>
"nnoremap <silent> <C-p> :<C-p>cprev<CR>
"inoremap <C-p> <C-r>0
noremap <C-p> "0p

set nu
set encoding=utf-8
set fileencodings=utf-8,iso-2022-jp,cp932,sjis,euc-jp
set listchars=tab:»-,trail:-,eol:↲,extends:»,precedes:«,nbsp:%
set fileformats=unix,dos,mac

set tabstop=4
set shiftwidth=4
set noswapfile
set nocompatible
set nowritebackup
set nobackup
set autoread
set hidden
set showcmd
set showmatch
set cursorline
set cursorcolumn
set laststatus=2
set wildmode=list:longest
set ignorecase
set smartcase
set wrapscan
set hlsearch
set mouse=a
set ttymouse=xterm2
set ttymouse=sgr
set updatetime=500
set balloondelay=250
set autoindent
set smartindent
set backspace=2
set clipboard=unnamed
set statusline=%f\ [%l/%02v]\ %m
set scrolloff=999
set termguicolors

filetype indent on
filetype plugin on

nmap <Esc><Esc> :nohlsearch<CR><Esc>

if executable('rg')
    let &grepprg = 'rg --vimgrep --hidden'
    set grepformat=%f:%l:%c:%m
endif
```