# はじめに
* 本ページではSDカードのへの書き込みと読み出しを行うサンプルスケッチの実行方法を記載します
* Arduino IDEやArduinoライブラリのインストール方法、スケッチをボードに書き込む方法などの基本情報は[クイックスタートガイド](https://github.com/renesas/Arduino/wiki/%E3%82%AF%E3%82%A4%E3%83%83%E3%82%AF%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88%E3%82%AC%E3%82%A4%E3%83%89)をご覧ください
# 動作環境と使用製品
このページでは以下の環境と製品を使用しています
### ハードウェア
* [RL78/G23-128p Fast Prototyping Board](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7rlg230csn000bj-rl78g23-128p-fast-prototyping-board-rl78g23-128p-fpb)
* [Digilent Pmod SD](https://digilent.com/reference/pmod/pmodsd/reference-manual?srsltid=AfmBOookKYBcWyxoUaW8FSmhBGHbueAPiZwi8ycY1z0vrsvYplcf3Yam)
* [SanDisk ultra 32GB](https://shop.sandisk.com/ja-jp/products/memory-cards/microsd-cards/sandisk-ultra-uhs-i-microsd?sku=SDSQUA4-032G-JN3MA)
### ソフトウェア
* Arduino IDE 2.3.6
* RL78/G23-128p FPB Arduino Library v1.2.0
* SdFat by Bill Greiman 2.3.0
# SdFatライブラリのインストール
* ライブラリマネージャーを開く
* ライブラリマネージャーのフォームに「sdfat」と入力し検索、「インストール」ボタンを押す
<img width="960" height="493" alt="sdtfatインストール_edit" src="https://github.com/user-attachments/assets/e5daa407-34be-48e4-8ab1-be831905cfa7" />

# ハードウェアセットアップ
* Digilent Pmod SDカードスロットにSDカードを差し込み、PMOD1に接続する
* PCとRL78/G23-128p Fast Prototyping BoardをUSB接続する
<img width="575" height="139" alt="pmod_connection" src="https://github.com/user-attachments/assets/855b6120-76ca-4a19-9b6d-d72d5ee99b6e" />

# サンプルスケッチの選択
* 「ファイル」→「スケッチ例」→「SdFat」→「exampleV1」→「ReadWrite」の順に選択する
<img width="960" height="511" alt="サンプルスケッチ選択_edit" src="https://github.com/user-attachments/assets/7da0bc5f-2957-4f68-9977-223c68f858df" />

# SDカードへの書き込みが行われたか確認する
* 「ツール」からシリアルモニタを開く、またはctrl+shift+Mでも開くことができる
<img width="960" height="510" alt="シリアルモニタ_edit" src="https://github.com/user-attachments/assets/eefbbcf4-bfb2-4562-8e89-718f615a1f20" />

* ボードへの書き込み後シリアルモニタに以下のように出力される
~~~
Initializing SD card...initialization done.
Writing to test.txt...done.
test.txt:
testing 1, 2, 3.
~~~
* SDカードをPCに接続する
* test.txtが作成され、正しく書き込まれていることを確認する
<img width="589" height="446" alt="test-1" src="https://github.com/user-attachments/assets/542a4510-b227-4883-bbe1-907601bc8e11" />

# SDカードに作成するファイル名と書き込み内容の変更
以下に記載したように変更することで、ファイル名と書き込み内容を好きに変更することができる
## 変更内容
* ファイル名は、"test.txt"から"mytest.txt"に変更
* 書き込み内容は、"testing 1, 2, 3"から"mytest changed"に変更
## 変更箇所
```diff
46行目
-myFile = SD.open("test.txt", FILE_WRITE);
+myFile = SD.open("mytest.txt", FILE_WRITE);
```
```diff
50行目
-Serial.print("Writing to test.txt...");
+Serial.print("Writing to mytest.txt...");
```
```diff
51行目
-myFile.println("testing 1, 2, 3.");
+myFile.println("mytest changed");
```
```diff
61行目
-myFile=SD.open("test.txt);
+myFile=SD.open("mytest.txt");
```
```diff
63行目
-Serial.println("test.txt:");
+Serial.println("mytest.txt:");
```
## SDカードへの書き込みが行われたか確認する
* ボードへの書き込み後シリアルモニタに以下のように出力される
~~~
Initializing SD card...initialization done.
Writing to mytest.txt...done.
mytest.txt:
mytest changed
~~~
* SDカードをPCに接続する
* mytest.txtが作成され、正しく書き込まれていることを確認する
<img width="591" height="445" alt="mytest-1" src="https://github.com/user-attachments/assets/751456c5-a056-4a94-82e2-51d838a57973" />