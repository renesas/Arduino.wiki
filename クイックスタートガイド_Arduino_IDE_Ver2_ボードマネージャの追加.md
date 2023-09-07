# Arduino IDE をインストールする
* https://www.arduino.cc/en/software
  * 利用中のPCの種別に応じたArduino IDEをダウンロードする
    * ここでは、「Windows Win 10 and newer, 64 bits」を例に解説する
      * 本クイックスタートガイド作成時に動作確認に利用したバージョンは「Arduino IDE 2.1.0」である

# Arduino IDEを起動
* デスクトップにあるアイコンをダブルクリックし、Arduino IDEを起動
# ボードマネージャを用いてツールインストール
* 「ツール」→「ボード」→「ボードマネージャ」を選択
  * ![ボードマネージャ](https://github.com/renesas/Arduino/assets/62982027/42608870-3d1d-4914-a90b-0bef12e71308)

# Fast Prototyping Board用のボードマネージャファイルを指定
* 「ファイル」→「環境設定」を開き、「追加のボードマネージャのURL:」に以下を指定する
  * RL78/G24の場合：https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78g24_fpb_index.json
  * RL78/G16の場合：https://raw.githubusercontent.com/renesas/Arduino/master/hardware/package_renesas_rl78g16_fpb_index.json
   ![ver_ボードマネージャ](https://github.com/renesas/Arduino/assets/62982027/ad9103ca-05d9-45df-8205-72ba32007f50)
 
* ボードマネージャのフォームに「RL78」と入力し検索、「インストール」ボタンを押す
  * ![ボード選択](https://github.com/renesas/Arduino/assets/62982027/98626944-b432-4867-b018-e54b404c69b1)
* 「コンパイラ」「Fast Prototyping Board用Arduinoライブラリ」「ボード書き込みツール」がダウンロードされArduino IDEにインストールされる

# LEDを1.0秒周期で点滅させるスケッチを書く
* 「ファイル」→「スケッチ例」→「01.Basics」→「Blink」を選択。以下のコードが出力される。
![スケッチ_LED](https://github.com/renesas/Arduino/assets/62982027/7d7ce2c3-9539-461c-8b03-1c3522e1b3b7)
```*.c
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}
```

# ハードウェアセットアップ
* PCとFast Prototyping Board をUSB接続する

* COMポート番号が何番で認識されたかデバイスマネージャで確認する
  * ![デバイスマネージャー](https://github.com/renesas/Arduino/assets/62982027/df30a876-3116-47f3-88a8-dbce445b34fb)
* Arduino IDEにCOMポート番号を設定する
  * ![使用ポート](https://github.com/renesas/Arduino/assets/62982027/a6274356-3d14-4410-bef1-42b42035cd50)
* Arduino IDEでボード選択
  * 「ツール」→「ボード」使用するボードを選択。
    * ![使用ボード](https://github.com/renesas/Arduino/assets/62982027/0b71c79e-d4c7-422c-93fe-0e2222bca1ce)

# コンパイル・ダウンロード・実行
* Arduino IDE上で「スケッチ」→「マイコンボードに書き込む」を選択すると、コンパイル・ダウンロードが開始される
  * ![書き込み](https://github.com/renesas/Arduino/assets/62982027/ab2531c6-28be-432c-b7a1-136e5944088b)
* ダウンロードが完了すると、スケッチが実行され、LEDが1.0秒周期で点滅する
