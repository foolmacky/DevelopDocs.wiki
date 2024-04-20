## ■ 基本スタンス
- CPUアーキテクチャが異なるため、移行ツールなどで移行するには無理がある。時間をかけて、手動で必要なものを順次導入する。
## ■ 新PCの起動と基本設定
- wifiを設定して、起動する
- FireFoxブラウザの導入。ツールバーなどの設定はFireFoxアカウントにログインすることで、自動的に同期される
- ただし、vimプラグインについてはactivateが必要だった。
- caps lock -> controlキー変更 https://support.apple.com/ja-jp/guide/mac-help/mchlp1011/mac
- google日本語入力の導入
  - このアプリはuniversalバイナリじゃなく、intel用しか存在しないため、同時にRosettaのインストールが必要。
  - 設定から入力ソースの編集：デフォルトの英数入力と、google日本語を残して、ほかを削除
  - 入力ソースの切り替えのキーアサインを「command」+「スペース」に変更。もともとこのキーアサインはSpotRightに割り当てられているので、そちらの設定を無効にする
  - google日本語入力の設定を入力ソースアイコンをクリック->環境設定から行う。
- バッテリーの%表示の設定を行う
- サウンドボリュームのアイコンのメニューバー表示設定
- 画面ウインドウ制御 Rectangleのインストール
- ドックの整理
- Cicaフォントのインストール https://github.com/miiton/Cica
## ■ アプリケーションの導入
- iTerm2のインストール。profileの移行については、現行PCで「環境設定」「General」「Preference」で「Road preference from a custom folder」を指定し、「save now」ボタンを押して、現在の設定をファイル出力、それを新PCに持っていって設置
- zshの設定ファイルの移行
- Homebrewのインストール
- Blackhole loopbackドライバのインストール。なぜかberewコマンドではエラーになってしまうので、dmgパッケージをダウンロードしてインストール
- Melissaのインストール
## ■ ここでなぜかOSを最新版にアップデート