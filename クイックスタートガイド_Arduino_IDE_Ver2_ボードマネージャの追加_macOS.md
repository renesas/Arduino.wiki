# Arduino IDE をインストールする
* https://www.arduino.cc/en/software
  * 利用中のPCの種別に応じたArduino IDEをダウンロードする
    * ここでは、「macOS Apple Silicon, 11: “Big Sur” or newer, 64 bits」を例に解説する
      * 本クイックスタートガイド作成時に動作確認に利用したバージョンは「Arduino IDE 2.3.4」である

# Arduino IDEを起動
* ZIPファイルを展開し、アイコンをダブルクリックしてArduino IDEを起動

# ボードマネージャを用いてツールインストール
* 「ボードマネージャアイコン」を選択  


# Fast Prototyping Board用のボードマネージャファイルを指定
* 「ファイル」→「基本設定」を開き、「追加のボードマネージャのURL:」に以下を指定する
  * RL78/F25の場合：https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78f25_fpb_index.json
    ![ver_ボードマネージャ](https://github.com/renesas/Arduino/assets/62982027/ad9103ca-05d9-45df-8205-72ba32007f50)

* ボードマネージャのフォームに「rl78」と入力し検索、「インストール」ボタンを押す
![Mac_1](data/q_013_Quick_start_guide_add_board_Mac_1.png)

* 「コンパイラ」「Fast Prototyping Board用Arduinoライブラリ」「ボード書き込みツール」がダウンロードされArduino IDEにインストールされる

# LEDを1.0秒周期で点滅させるスケッチを書く
* 「ファイル」→「スケッチ例」→「01.Basics」→「Blink」を選択
<img width="335" alt="SelectBlinkSkech" src="./data/q_003_Quick_start_guide.png">

# ハードウェアセットアップ
* PCとFast Prototyping Board をUSB接続する

* Arduino IDEにポート番号を設定する
  * 「ツール」→「ポート」→「/dev/cu.usbserial-XXX」を選択  
<img width="335" alt="SelectPortNumber" src="./data/q_004_Quick_start_guide.png">

* Arduino IDEでボード選択
  * 「ツール」→「ボード」使用するボードを選択。  
![Mac_2](data/q_013_Quick_start_guide_add_board_Mac_2.png)

# コンパイル・ダウンロード・実行
* Arduino IDE上で「スケッチ」→「書き込み」を選択すると、コンパイル・ダウンロードが開始される  
<img width="309" alt="CompileAndUpload" src="./data/q_006_Quick_start_guide.png">

* ダウンロードが完了すると、スケッチが実行され、LEDが1.0秒周期で点滅する

# ビルドエラーが発生する場合
* "bad CPU type in executable" というエラーの場合
  * ターミナルウインドウで次のコマンドを実行する  
  `softwareupdate --install-rosetta`  

* "Library not loaded: /opt/homebrew/opt/zstd/lib/libzstd.1.dylib" というエラーの場合
  * ターミナルウインドウで次のコマンドを実行する  
  `brew install zstd`  
  * brewコマンドを使用できない場合は https://brew.sh/ からHomebrewをインストールしてください。
  