# Arduino IDE をインストールする
* https://www.arduino.cc/en/software
  * 利用中のPCの種別に応じたArduino IDEをダウンロードする
    * ここでは、「Windows Win 7 and newer」を例に解説する
      * 本クイックスタートガイド作成時に動作確認に利用したバージョンは「Arduino IDE 1.8.19」である

# Arduino IDEを起動
* デスクトップにあるアイコンをダブルクリックし、Arduino IDEを起動

# RL78/G15 Fast Prototyping Board用のボードマネージャファイルを指定
* 「ファイル」→「環境設定」を開き、「追加のボードマネージャのURL:」に以下を指定する
  * https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_index_rl78g15_fpb_p20_bundled.json
   ![RL78G15FPB用のボードマネージャファイルを指定](https://github.com/renesas/Arduino/assets/62982027/b1ce0d33-b616-46c2-96a0-792cf8847121)

# ボードマネージャを用いてツールインストール
* 「ツール」→「ボード: "Arduino Uno"」→「ボードマネージャ」を選択
  * <a href="https://github.com/renesas/Arduino/wiki/data/002_arduino_ide_board_manager.png" target="_blank"><img src="https://github.com/renesas/Arduino/wiki/data/002_arduino_ide_board_manager.png" width="480px" target="_blank"></a>
    * タイプ「全て」の右側のフォームに「RL78」と入力し検索、「インストール」ボタンを押す
      * ![en_ボードマネージャRL78G15](https://github.com/renesas/Arduino/assets/62982027/6e3a0abf-b46a-4237-8488-9ee4f43748d0)
* 「コンパイラ」「RL78/G15 Fast Prototyping Board用Arduinoライブラリ」「ボード書き込みツール」がダウンロードされArduino IDEにインストールされる

# LEDを1.0秒周期で点滅させるスケッチを書く
* Arduino IDE 上のソースコードエディタ(「sketch_日付」のタブ)に以下ソースコードを入力する
```*.c
void setup() {
  // put your setup code here, to run once:
  pinMode(4,OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(4,HIGH);
  delay(1000);
  digitalWrite(4,LOW);
  delay(1000);
}
```

# ハードウェアセットアップ
* PCとRL78/G15 Fast Prototyping Board をUSB接続する

* COMポート番号が何番で認識されたかデバイスマネージャで確認する
  * COMポートが表示されない場合、J13をオープンにして再度USB接続を行う
  * <a href="https://github.com/renesas/Arduino/wiki/data/005_windows_device_manager.png" target="_blank"><img src="https://github.com/renesas/Arduino/wiki/data/005_windows_device_manager.png" width="480px" target="_blank"></a>
* Arduino IDEにCOMポート番号を設定する
  * <a href="https://github.com/renesas/Arduino/wiki/data/006_arduino_ide_serial_port.png" target="_blank"><img src="https://github.com/renesas/Arduino/wiki/data/006_arduino_ide_serial_port.png" width="480px" target="_blank"></a>
* Arduino IDEでボード選択
  * 「ツール」→「ボード: "Arduino Uno"」→「Renesas RL78/G15」→「RL78-G15 Fast Prototyping Board」
    * ![RL78G15使用ボード](https://github.com/renesas/Arduino/assets/62982027/cf564df2-8b37-43a9-a310-f46aceda3d27)

# コンパイル・ダウンロード・実行
* Arduino IDE上で「スケッチ」→「マイコンボードに書き込む」を選択すると、コンパイル・ダウンロードが開始される
  * <a href="https://github.com/renesas/Arduino/wiki/data/007_arduino_ide_compile_download.png" target="_blank"><img src="https://github.com/renesas/Arduino/wiki/data/007_arduino_ide_compile_download.png" width="480px" target="_blank"></a>
* ダウンロードが完了すると、スケッチが実行され、LEDが1.0秒周期で点滅する


