# はじめに
* 本ページではArduino IDE上でデバッグを行う方法を記載しています
* 以下説明ではデバッグしたいスケッチの作成とコンパイルができている状態を想定して説明します
  * こちらの準備ができていない場合は、最初に[クイックスタートガイド](クイックスタートガイド)をご覧いただき準備をお願いいたします
  * デバックはSerial通信を用いて行っているため、Serial通信を行うスケッチではデバッグが正しく動作しない可能性があります。
    * デバッグが正しく動作しない場合はSerial通信を行うコードをコメントアウト等で無効にするか、Serial通信に使用するポートを変更してください
      * デバッグにはSerial(RxD0, TxD0)を使用しています。

# 準備
* PCに以下をインストールしてください
  * Python 3.10
    * インストーラ画面にて「Add Python 3.10 to PATH」にチェックを入れてください
  * [e² studio](https://www.renesas.com/en/software-tool/e-studio?srsltid=AfmBOoo6y6-JFcs99QDnTUxz_9mdEJslI2uuZflSk5DRNjFgwt49JdpY#overview) または [Visual Studio runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

# 動作環境
* 本ガイド作成時の動作環境を以下に示します
### RL78/G23-128p FPB
  * Arduino IDE: v2.3.6
  * RL78/G23-128p FPB Arduino Library: v1.2.1

### RL78/G23-64p FPB
  * Arduino IDE: v2.3.6
  * RL78/G23-64p FPB Arduino Library: v2.5.0

### RL78/G22 FPB
  * Arduino IDE: v2.3.6
  * RL78/G22 FPB Arduino Library: v2.6.0

# debug_custom.jsonの作成
* Arduino IDEのエディタの「・・・」→「新しいタブ」を選択して下さい  
<img width="819" height="326" alt="debug_custom_json作成_ja" src="https://github.com/user-attachments/assets/494b7598-196f-432a-959c-0233e893dcae" />

* 「debug_custom.json」と入力してOKを押して下さい  
<img width="819" height="341" alt="debug_custom_json命名_ja" src="https://github.com/user-attachments/assets/6d451325-b426-4c60-aab6-9d71135835ff" />

# debug_custom.jsonにデバッグ用のコードを記載して下さい
* 以下コードを記載
### RL78/G23-128p FPB  
```
[
  {
    "configId": "renesas:rl78g23_fpb_p128:g23-fpb-128p",
    "showDevDebugOutput": "raw",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell start /MIN /B startserver_COMPORT.bat R7F100GSN COMXX"
    ]
  }
]
```
### RL78/G23-64p FPB  
```
[
  {
    "configId": "renesas:rl78g23_fpb_p64:g23-fpb-64p",
    "showDevDebugOutput": "raw",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell start /MIN /B startserver_COMPORT.bat R7F100GLG COMXX"
    ]
  }
]
```
### RL78/G22 FPB
```
[
  {
    "configId": "renesas:rl78g22_fpb:g22-fpb-48p",
    "showDevDebugOutput": "raw",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell start /MIN /B startserver_COMPORT.bat R7F102GGE COMXX"
    ]
  }
]
```

# debug_custom.jsonコードの修正
* 上記のdebug_custom.jsonコードはテンプレートなため、ご自身の環境に合わせてコードの修正が必要となります
  * `COMXX`を接続しているボードのポート番号に変更してください

# コンパイラオプションの設定
* 「スケッチ」→「デバッグに最適化」を選択して下さい
  * この設定を行うことで、より詳細なデバッグを行うことができます
  * しかし、デフォルト設定に比べROM/RAMサイズは増加します
  * また実行速度にも影響が出るため、ソフトウェア上でタイミングを調整しているスケッチ、ライブラリ、関数は正しく動作しない可能性があります
    * 例としてRL78 ArduinoライブラリではSoftwareSerialライブラリやpulseIn, delayMicroseconds関数が対象となります
* これらの注意事項が大きく影響する場合、「デバッグに最適化」のチェックを外して次の手順に進んでください

**Note: RL78/G23-128p FPB使用時は「デバッグに最適化」のチェックを外して次の手順に進んでください。  
　　　プログラムが正しく動作しなくなる可能性があります。**  

<img width="819" height="340" alt="コンパイラオプション選択_ja" src="https://github.com/user-attachments/assets/aa55fcf1-4164-4553-9a53-0e745cec394a" />

# 書き込み
* 「書き込み」を選択して下さい  
<img width="819" height="340" alt="書き込み_ja" src="https://github.com/user-attachments/assets/579ceb24-c488-4768-89b2-a7e16838b1bf" />

# デバッグの開始
* 「デバッグの開始」を選択して下さい  
<img width="816" height="329" alt="デバッグ開始_ja" src="https://github.com/user-attachments/assets/905c95d6-261a-4a34-adb3-bab2ba59026d" />

# デバッグ機能の紹介
* デバッグ用コマンド
  * デバッグの開始：デバッグを開始できます
  * Reset device：デバイスをリセットします
  * 続行：プログラムを実行します
  * ステップ オーバー：現在の行を実行し、次の行で停止
  * ステップ インする：現在の行のメソッドの内部に入り、停止する
  * ステップ アウト：現在の関数の終了まで実行し、呼び出し元へ進みます
  * 再起動：デバイスを再起動します
  * 停止：デバッグを停止します

* デバッグ情報
  * コールスタック：現在のソース位置とスタックに積まれているコール・スタック情報を表示します
  * 変数：変数を表示します
    * Local：関数内のローカル変数を表示します
    * Global：未対応
    * Static：未対応
    * Registers：未対応
  * ウォッチ式：変数名を追加することで、変数の情報を表示します
    * 式の追加から変数を追加できます
  * ブレークポイント：設定したブレークポイントの情報を表示します
    * スケッチの行数の左側を左クリックすることでブレークポイントを設定/削除することができます
  * CORTEX PERIPHERALS：周辺レジスタ情報を表示します
  * CORTEX REGISTERS：未対応