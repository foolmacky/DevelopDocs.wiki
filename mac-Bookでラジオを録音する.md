## ■ ラジオ英会話
- らじるらじるで聞ける https://www.nhk.or.jp/radio/hensei/
  - 6:45, 12:25, 21:45 1週間分：日曜9:45〜
  - 聞き逃しても、1週間は聞ける https://www.nhk.or.jp/radio/ondemand/detail.html?p=0916_01
  - さらにゴガク番組公式ページで1ヶ月分は聞ける https://www.nhk.or.jp/gogaku/homestudy2023/kaiwa/index.html
  - リアルタイムの放送は途中で音声が切れたりすることもあるので、聞き逃しの方が良いが、たまにアップが失敗したのか、掲載が遅れることがある
  - ニュースで英語を勉強
    - スクリプト https://www.nhk.or.jp/gogaku/gendaieigo/index.html
    - 音声 https://www.nhk.or.jp/radio/ondemand/detail.html?p=7512_01
    - スクリプトはかなり前のものまで掲載されていて、スクリプト内に音声のリンクもあり、音声が聞けるが、これは番組内でケインさんが聞き取りやすく発声してくれたもので、元のニュースそのものの音声ではない。
- 内部のスピーカー音声を入力として得るデバイスをインストールする
  - BlackHole-2chをインストールする
  - https://github.com/ExistentialAudio/BlackHole
```
brew install blackhole-2ch
```
- QuickTimeで録音する
  - 設定->サウンドの出力は、通常内部スピーカーが指定されているが、それを「BlackHole 2ch」に変更する
  - QuickTimeを起動し、ファイル->新規オーディオ収録を選択、すると「オーディオ収録」のUIが出る
  - UI上でマイクをBlackHole 2chに変更し、録音ボタンを押して録音開始。
  - QuickTimeのスピーカーはOFFのままで
  - ダイアログを何度も聴く流れにしたいので、録音中はそれを聞かないようにする。録音できているかは、音量インジケータでわかる
  - 録音しながら、聞く場合はサウンドの出力先を複合出力デバイスを登録する。録音もととしては、複合出力は選択しない（できないが）
  - 録音中はメーラーを立ち上げていると、着信音が入ってしまうので注意
- 複合出力の登録
  - アプリケーション/ユーティリティ/Audio MIDI設定.appを起動して、複合出力装置を追加、macのスピーカーと、BlackHole 2chを設定する
- 録音後は、サウンドの出力先をmacの内蔵スピーカーに戻す
- 何度も聞いて、練習する
  - Melissaプレイヤーが非常に優れている。特定部分をLoopしたり、再生速度を落としたりできる
  - https://github.com/mosynthkey/Melissa
  - このソフトは楽器などの練習用に開発されたものだと思うが、英会話の学習でも最強だ。素晴らしい。開発者に感謝