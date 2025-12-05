# 概要
* Arduino IDEではステップ実行や任意の変数の値を確認するなどのデバッガ機能を使用できませんが、e<sup>2</sup> studioに移行することでデバッガ機能を使用可能です。
* 本ガイドではArduino IDEからe<sup>2</sup> studioに移行し、デバッガを起動する方法を解説します。

# 動作環境
* 本ガイド作成時の動作環境を以下に示す。
  * e<sup>2</sup> studio : 2024-10
  * Arduino IDE : v2.3.3
  * LLVMコンパイラ : 17.0.1.202406
  * RL78/G23 Arduinoライブラリ : v2.4.0
  * SdFatライブラリ : v2.2.2
  * Stepperライブラリ : v1.1.3

# e<sup>2</sup> studioで作られたプロジェクトのダウンロード手順
* 下記からArduino IDEに対応しているFast Prototyping Boardのプロジェクトをダウンロードしてください。  

  | Fast Prototyping Board | e<sup>2</sup> studioのプロジェクト | 動作確認したLLVMコンパイラのバージョン |
  |-------|-------|-------|
  |RL78/G24|[RL78/G24のプロジェクト](https://github.com/renesas/ArduinoCore-rl78g24_fpb/releases/download/rl78-1.2.0/RL78G24_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202409| 
  |RL78/G23-128p|[RL78/G23-128pのプロジェクト](https://github.com/renesas/ArduinoCore-rl78g23_fpb_128p/releases/download/rl78-1.2.0/RL78G23_128p_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202409| 
  |RL78/G23-64p|[RL78/G23-64pのプロジェクト](https://github.com/renesas/ArduinoCore-rl78g23_fpb_64p/releases/download/rl78-2.6.0/RL78G23_64p_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202506| 
  |RL78/G22|[RL78/G22のプロジェクト](https://github.com/renesas/ArduinoCore-rl78g22_fpb/releases/download/rl78-2.6.0/RL78G22_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202506| 
  |RL78/G16|[RL78/G16のプロジェクト](https://github.com/renesas/ArduinoCore-rl78g16_fpb/releases/download/rl78-1.2.0/RL78G16_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202409| 
  |RL78/G15|[RL78/G15のプロジェクト](https://github.com/renesas/ArduinoCore-rl78g15_fpb_20p/releases/download/rl78-1.2.2/RL78G15_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202406| 
  |RL78/L23|[RL78/L23のプロジェクト](https://github.com/renesas/ArduinoCore-rl78l23_fpb/releases/download/rl78-1.0.0/RL78L23_Arduinolib.zip)|LLVM for Renesas RL78 17.0.1.202412| 

    *  e<sup>2</sup> studioをインストールしていない場合は、下記サイトからダウンロード可能です。  
       *  https://www.renesas.com/ja/software-tool/e-studio#downloads

    *  動作確認したバージョンのLLVMコンパイラをインストールしていない場合は、下記サイトからダウンロード可能です。  
       *  https://llvm-gcc-renesas.com/ja/rl78/rl78-download-toolchains/

# ダウンロードしたプロジェクトをインポートする手順
* e<sup>2</sup> studioのメニューバーから[ファイル] → [インポート] → [既存プロジェクトをワークスペースへ] → [次へ(N)>] の順でクリックしてください。
* [アーカイブ・ファイルの選択(A):]に切り替え、[参照(R)]をクリックし、ダウンロードしたプロジェクトを開いた後、[終了(F)]をクリックすることでプロジェクトをインポートします。
    * <img src="./data/a_001_Migration_from_arduinoide_to_e2studio.png" width="350">

# LLVMコンパイラのバージョンを変更する手順
* インポートしたプロジェクトを右クリックし、[プロパティ]をクリックしてプロパティウィンドウを表示します。
* プロパティウィンドウから[C/C++ ビルド] → [設定] → [Toolchain]の順でクリックします。
* [ツールチェーンの変更]からLLVMコンパイラのバージョンを変更し、[適用して閉じる]をクリックします。
  * <img src="./data/a_002_Migration_from_arduinoide_to_e2studio.png" width="350">

# プログラムを追加し、デバッグを開始する手順
* ダウンロードしたプロジェクトをそのままビルドするとエラーが発生します。
* プログラムの追加方法：  
  * ダウンロードしたプロジェクトにArduino IDEで作成したプログラムをドラッグ＆ドロップでsrcフォルダへコピーします。  
    * <img src="./data/a_003_Migration_from_arduinoide_to_e2studio.png" width="350">

  *  [ファイルをコピー]を選択し、[OK]をクリックします。
     * <img src="./data/a_004_Migration_from_arduinoide_to_e2studio.png" width="350">
       * <img src="./data/a_005_Migration_from_arduinoide_to_e2studio.png" width="300">
 
   * .inoファイルは拡張子を.cppに変更する必要があります。
   * 変更手順は.inoファイルを右クリックし、[名前を変更]をクリックします。
   * 拡張子を.inoから.cppに変更し、[OK]をクリックします。 
     * <img src="./data/a_006_Migration_from_arduinoide_to_e2studio.png" width="350">
       * <img src="./data/a_007_Migration_from_arduinoide_to_e2studio.png" width="300">

* SdFatライブラリ又はStepperライブラリを使用する場合:  
  * 以下のリンクからソースコードをダウンロードしてください。  
    * SdFat : https://github.com/greiman/SdFat/archive/refs/tags/2.2.2.zip  
    * Stepper : https://github.com/arduino-libraries/Stepper/archive/refs/tags/1.1.3.zip

  *  ダウンロードしたソースコードを解凍し、srcフォルダをSdFatフォルダ又はStepperフォルダにドラッグ＆ドロップでコピーします。  
       * <img src="./data/a_008_Migration_from_arduinoide_to_e2studio.png" width="350">
       * <img src="./data/a_009_Migration_from_arduinoide_to_e2studio.png" width="350">

  *  [ファイルおよびフォルダをコピー]を選択し、[OK]をクリックします。
       * <img src="./data/a_010_Migration_from_arduinoide_to_e2studio.png" width="350">

* ビルド方法： 
  *  デフォルトでは全ての標準ライブラリをビルド対象外にしています。
  *  標準ライブラリを使用する場合は、使用したい標準ライブラリのフォルダにカーソルを合わせて右クリックし、[プロパティ]から[ビルドリソースを除外]のチェックを外して[適用]をクリックします。
     * <img src="./data/a_011_Migration_from_arduinoide_to_e2studio.png" width="350">
  *  例としてSoftwareSerialを使用する場合はSoftwareSerialのフォルダを右クリックし、[プロパティ]から[ビルドリソースを除外]のチェックを外して[適用]をクリックします。
     *  <img src="./data/a_012_Migration_from_arduinoide_to_e2studio.png" width="350">
  *  [プロジェクト] → [プロジェクトのビルド] の順にクリックし、ビルドします。

* デバッガ起動方法：
  *  [実行] → [デバッグの構成] → [Debugger]の順でクリックし、Debug hardwareを[COM Port (RL78)]に選択してください。
  * その後 Connechion Settings タブを選択し、使用するCOMポート番号を選択します。
  * [デバッグ(D)] をクリックすることでデバッガを起動します。
    * <img src="./data/a_013_Migration_from_arduinoide_to_e2studio.png" width="350">

