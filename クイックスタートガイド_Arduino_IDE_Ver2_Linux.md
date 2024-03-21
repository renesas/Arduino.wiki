# Renesas RL78 ボードの udev ルールを設定する

* udev ルールを設定するために、root として post_install.sh を実行する

* 次の手順を実行する:

  * [[GitHub](https://github.com/renesas/Arduino)](https://github.com/renesas/Arduino)に移動する
  * post_install.shをダウンロードする  
    ![The "Download raw file" button on github.com](https://support.arduino.cc/hc/article_attachments/9005017123484)

  * 端末でダウンロード フォルダーを開く

   - **Ubuntu の場合:** ファイル アプリケーションを開き、ダウンロード フォルダーに移動する  
     フォルダー内の空の領域 (ファイル上ではない) を右クリックし、[ターミナルで開く] を選択する
   - 端末を開き、ダウンロード フォルダーに移動する  
     `cd ~/Downloads`

  * 次のコマンドを実行する:  
    `chmod +x post_install.sh`  
    `sudo ./post_install.sh`
  * プロンプトが表示されたら、パスワードを入力し、もう一度 Enter キーを押す

# Arduino IDE をインストールする

* https://www.arduino.cc/en/software
  * 利用中のPCの種別に応じたArduino IDEをダウンロードする
    * ここでは、「Linux ZIP file 64 bits (x86-64)」を例に解説する
      * 本クイックスタートガイド作成時に動作確認に利用したバージョンは「Arduino IDE 2.3.2」である

# Arduino IDEを起動

* ZIPファイルを展開し、アイコンをダブルクリックしてArduino IDEを起動

# ボードマネージャを用いてツールインストール

* 「ボードマネージャアイコン」を選択  
<img width="298" alt="OpenBoardManeger" src="https://github.com/renesas/Arduino/assets/99001808/01d1d843-d36e-40aa-bd6f-52580c6444bc">

* ボードマネージャのフォームに「rl78」と入力し検索、「インストール」ボタンを押す
<img width="297" alt="InputBoardManeger" src="https://github.com/renesas/Arduino/assets/99001808/47021c56-7417-4cf8-ae10-934e78ac28e7">

* 「コンパイラ」「Fast Prototyping Board用Arduinoライブラリ」「ボード書き込みツール」がダウンロードされArduino IDEにインストールされる

# LEDを1.0秒周期で点滅させるスケッチを書く

* 「ファイル」→「スケッチ例」→「01.Basics」→「Blink」を選択
<img width="335" alt="SelectBlinkSkech" src="https://github.com/renesas/Arduino/assets/99001808/cdee3548-f986-48ca-84c1-6083edaaf64e">

# ハードウェアセットアップ

* PCとFast Prototyping Board をUSB接続する

* Arduino IDEにポート番号を設定する
  * 「ツール」→「ポート」→「/dev/ttyUSB0」を選択  
<img width="335" alt="SelectPortNumber" src="https://github.com/renesas/Arduino/assets/99001808/a2651ac5-67f7-48fc-aa4d-c3631ae6759f">

* Arduino IDEでボード選択
  * 「ツール」→「ボード」使用するボードを選択。  
<img width="594" alt="SelectBoard" src="https://github.com/renesas/Arduino/assets/99001808/16bae70d-545f-431a-8f43-cdc631a5bfcc">

# コンパイル・ダウンロード・実行

* Arduino IDE上で「スケッチ」→「書き込み」を選択すると、コンパイル・ダウンロードが開始される  
<img width="309" alt="CompileAndUpload" src="https://github.com/renesas/Arduino/assets/99001808/ea297eba-e494-4a6b-acb4-1df54940b1e5">

* ダウンロードが完了すると、スケッチが実行され、LEDが1.0秒周期で点滅する