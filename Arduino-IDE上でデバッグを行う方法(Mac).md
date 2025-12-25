# はじめに
* 本ページではArduino IDE上でデバッグを行う方法を記載しています
* 以下説明ではデバッグしたいスケッチの作成とコンパイルができている状態を想定して説明します
  * こちらの準備ができていない場合は、最初に[クイックスタートガイド](クイックスタートガイド)をご覧いただき準備をお願いいたします
  * デバックはSerial通信を用いて行っているため、Serial通信を行うスケッチではデバッグが正しく動作しない可能性があります。
    * デバッグが正しく動作しない場合はSerial通信を行うコードをコメントアウト等で無効にするか、Serial通信に使用するポートを変更してください
      * デバッグにはSerial(RxD0, TxD0)を使用しています。

# 準備
* PCに以下をインストールしてください。
  * Python 3.10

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
<img width="561" height="181" alt="Make_DebugCustomJson1_ja" src="https://github.com/user-attachments/assets/a333377f-501a-4e05-ac28-46d35a694c31" />

* 「debug_custom.json」と入力してOKを押して下さい  
<img width="560" height="202" alt="Make_DebugCustomJson2_ja" src="https://github.com/user-attachments/assets/98b4e517-fcb2-4091-9219-10c180d415dd" />

# debug_custom.jsonにデバッグ用のコードを記載して下さい
* 以下コードを記載
### RL78/G23-128p FPB
```
[
  {
    "configId": "renesas:rl78g23_fpb_p128:g23-fpb-128p",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell bash ./startserver_COMPORT.sh R7F100GSN /dev/cu.usbserial-AUXXXXXX"
    ]
  }
]
```
### RL78/G23-64p FPB
```
[
  {
    "configId": "renesas:rl78g23_fpb_p64:g23-fpb-64p",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell bash ./startserver_COMPORT.sh R7F100GLG /dev/cu.usbserial-AUXXXXXX"
    ]
  }
]
```
### RL78/G22 FPB
```
[
  {
    "configId": "renesas:rl78g22_fpb:g22-fpb-48p",
    "debuggerArgs": [
      "-ex",
      "set non-stop on",
      "-ex",
      "shell bash ./startserver_COMPORT.sh R7F102GGE /dev/cu.usbserial-AUXXXXXX"
    ]
  }
]
```

# debug_custom.jsonコードの修正
* 上記のdebug_custom.jsonコードはテンプレートなため、ご自身の環境に合わせてコードの修正が必要となります
  * `AUXXXXXX`を接続しているボードのポート番号に変更してください

# コンパイラオプションの設定
* 「スケッチ」→「デバッグに最適化」を選択して下さい
  * この設定を行うことで、より詳細なデバッグを行うことができます
  * しかし、デフォルト設定に比べROM/RAMサイズは増加します
  * また実行速度にも影響が出るため、ソフトウェア上でタイミングを調整しているスケッチ、ライブラリ、関数は正しく動作しない可能性があります
    * 例としてRL78 ArduinoライブラリではSoftwareSerialライブラリやpulseIn, delayMicroseconds関数が対象となります
* これらの注意事項が大きく影響する場合、「デバッグに最適化」のチェックを外して次の手順に進んでください

**Note: RL78/G23-128p FPB使用時は「デバッグに最適化」のチェックを外して次の手順に進んでください。  
　　　プログラムが正しく動作しなくなる可能性があります。**  

<img width="560" height="193" alt="Select_CompileOption_ja" src="https://github.com/user-attachments/assets/820110b3-fedf-4da6-b94b-f63322a43260" />

# 書き込み
* 「書き込み」を選択して下さい  
<img width="560" height="194" alt="Writing_ja" src="https://github.com/user-attachments/assets/623ff6d2-0ee2-4fa1-8157-ae8e0a1cdcf0" />

# デバッグの開始
* 「デバッグの開始」を選択して下さい  
<img width="560" height="209" alt="Debugging_ja" src="https://github.com/user-attachments/assets/4fe796ec-6335-4fed-a284-87355252284e" />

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