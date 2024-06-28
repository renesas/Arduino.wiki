# はじめに
* 本ページでは[SSD1309](https://www.hpinfotech.ro/SSD1309.pdf)を例としてOLEDに文字列を表示させるサンプルの動作方法を記載します
* Arduino IDEやArduinoライブラリのインストール方法、スケッチをボードに書き込む方法などの基本情報は[クイックスタートガイド](https://github.com/renesas/Arduino/wiki/%E3%82%AF%E3%82%A4%E3%83%83%E3%82%AF%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88%E3%82%AC%E3%82%A4%E3%83%89)をご覧ください。

# 動作環境と使用製品

* このページでは以下の環境と製品を使用して説明を行います
  * Arduino IDE 2.3.2
  * Arduino Library v2.3.1
  * U8g2 2.34.22 
  * [RL78/G23-64p Fast Prototyping Board](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7rlg230clg000bj-rl78g23-64p-fast-prototyping-board-rl78g23-64p-fpb)
  * [SSD1309](https://www.hpinfotech.ro/SSD1309.pdf) (動作電圧：5V)
    * 動作電圧が3.3Vの物を使用する場合、駆動電圧を変更する必要があります
    * 駆動電圧を変更する方法については  以下をご参照ください。  
  [[ボードのポート出力を3.3V駆動にする方法]]  

# U8g2をインストール

* Arduino IDEを起動しライブラリアイコンを選択
![image](https://github.com/renesas/Arduino/assets/99001808/8c218c99-8907-46bf-b494-c0d9b3b79b78)

* ライブラリマネージャのフォームに「U8g2」と入力し検索、「インストール」ボタンを押す
![image](https://github.com/renesas/Arduino/assets/99001808/8c218c99-8907-46bf-b494-c0d9b3b79b78)

* 「U8g2」ライブラリがダウンロードされArduino IDEにインストールされる

# スケッチを書く
* 「ファイル」→「スケッチ例」→「U8g2」→「full_buffer」→「HelloWorld」を選択
![image](https://github.com/renesas/Arduino/assets/99001808/182c7d9b-73fe-4f60-ba1a-a08b2267eb20)

* 以下箇所のスケッチを変更する
  * 159行目「//U8G2_SSD1309_128X64_NONAME0_F_4W_SW_SPI u8g2(U8G2_R0, /* clock=*/ 13, /* data=*/ 11, /* cs=*/ 10, /* dc=*/ 9, /* reset=*/ 8);」先頭の「//」部分を削除し、コメントアウトを外す
![image](https://github.com/renesas/Arduino/assets/99001808/358760e1-ff33-4143-a257-9c928834e95d)

  * 371行目「u8g2.drawStr(0,10,"Hello World!"); 」内の「"Hello World!"」→「"RL78/G23 and SSD1309"」に変更。
  * 次の行に「u8g2.drawStr(0,20,"RENESAS!");」を入力
![image](https://github.com/renesas/Arduino/assets/99001808/a4ecbf85-aa19-47b8-946f-7e3c0c8323dd)

# ピン接続

* RL78/G23-64p FPBとSSD1309のピンを以下のように接続する
  * 動作電圧が3.3VのSSD1309を使用する場合、VCCはFPBの3V3ピンに接続する

■SSD1309とRL78/G23-64p FPBのピン対応表

| SSD1309ピン | 接続先のRL78/G23-64p FPBピン |
| ----------- | ---------------------------- |
| CS          | 10                           |
| DC          | 9                            |
| RES         | 8                            |
| SDA         | 11                           |
| SCL         | 13                           |
| VCC         | 5V                           |
| GND         | GND                          |
  
■SSD1309とRL78/G23-64p FPBの接続図  
![image](https://github.com/renesas/Arduino/assets/99001808/3971631f-6342-4f08-b99e-29e0014e54e0)

# コンパイル・書き込み・文字列表示
* コンパイルと書き込みを行います。
  * Arduino IDE上で「書き込み」を選択すると、コンパイルと書き込みが開始されます。
![image](https://github.com/renesas/Arduino/assets/99001808/81b28dec-c908-4da8-8dc9-cdc16c8316f6)

* 以下の通りOLEDの文字列が表示されます
![image](https://github.com/renesas/Arduino/assets/99001808/06ced49d-be5f-456c-bd93-775942857e8e)
