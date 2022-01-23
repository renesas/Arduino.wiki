Welcome to the Arduino wiki!

# ようこそ
* [Arduino](https://www.arduino.cc/) とはハードウェアの「Arduinoボード」、およびソフトウェアの「Arduino IDE」から構成されるシステムです
  * 出展: https://ja.wikipedia.org/wiki/Arduino
* ここではルネサスマイコン各種ボードで動作する Arduinoに関する各種情報をまとめています
* 例えば、Arduino が動作する環境として最も小型・低消費なルネサス製品として、「[RL78/G23](https://www.renesas.com/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rl78g23-new-generation-rl78-general-purpose-microcontrollers-further-refined-low-power-performance-and)」シリーズがあります
* RL78/G23 を搭載しグローバルに入手性が良く廉価で購入できる製品として「[RL78/G23-64p Fast Prototyping Board](https://www.renesas.com/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7rlg230clg000bj-rl78g23-64p-fast-prototyping-board)」を用意しております
* Arduinoライブラリは、今後さまざまなルネサスマイコンボードに展開していきます
* 詳細説明の個別ページでは「ですます調」でなくなります。

# 対応ボード
## RL78/G23-64p Fast Prototyping Board
* [製品](https://www.renesas.com/products/microcontrollers-microprocessors/rl78-low-power-8-16-bit-mcus/rtk7rlg230clg000bj-rl78g23-64p-fast-prototyping-board)
* [マニュアル](https://www.renesas.com/document/man/rl78g23-64p-fast-prototyping-board-users-manual?language=ja&r=1496646)
* [回路図](https://www.renesas.com/document/sch/rl78g23-64p-fast-prototyping-board-schematics?language=en&r=1496646)
* [購入](https://www.renesas.com/buy-sample/check-inventory/result?show_price=1&exact=1&partno=RTK7RLG230CLG000BJ)
* [Arduinoピンリスト](RL78G23-64p_FastPrototypingBoard)

# クイックスタートガイド
* RL78/G23-64p Fast Prototyping Board を用いてすぐにArduino環境をお試しいだだけるよう、[クイックスタートガイド](クイックスタートガイド)を用意しました
* クイックスタートガイドを参照することで、ボード入手後すぐにArduino環境でコーディングし、定期的にLEDを明滅させるサンプルを動作させることができます
* クイックスタートガイドの内容はRL78/G23-64p Fast Prototyping Boardを題材に書いていますが他のボードでも同様にサンプルを動作させることができます（ボード毎の依存情報は適宜注釈を入れます)

# APIリスト
* ArduinoライブラリにはIICバスやA/D変換機能などを制御するコードが含まれており、[APIリスト](APIリスト) にあるAPIをArduino IDEを用いて追加コーディングすることでマイコン周辺機能を簡単に利用することができます
* たとえば、RL78/G23-64p Fast Prototyping Board のIICバスにセンサモジュールを増設しセンサデータを読み取る、といった拡張が簡単に実装できます
* Arduinoのソースコード上はボード上のどの端子を利用するかをArduino端子番号で指定します
  * ボード毎で利用可能なArduino端子番号が異なりますので、[対応ボード](./#%E5%AF%BE%E5%BF%9C%E3%83%9C%E3%83%BC%E3%83%89)の項目にある「Arduinoピンリスト」を参照しながらArduinoスケッチを作成してください
* APIリストは今後さらに拡張してまいります

# Arduinoライブラリ内部を詳細デバッグしたい場合
* e2 studioを用いてArduinoライブラリ内部を詳細デバッグ可能です
  * 実施方法は以下参照ください
    * [工事中]

