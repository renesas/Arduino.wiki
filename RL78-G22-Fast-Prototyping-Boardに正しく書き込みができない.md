# Question:
* RL78/G22 Fast Prototyping Board に接続できません。
* どのような原因が考えられるでしょうか。

# Answer:
* RL78/G22 Fast Prototyping Boardに正しく書き込みができない場合、COM portを使用する設定なっていない可能性があります。
* COM portを使用するためには、以下のジャンパーの設定をする必要があります。
  * J15をオープン
  * J12, J13, J14 :1-2 ショート
* RL78/G22 Fast Prototyping Boardについての詳細は以下のユーザーズマニュアルをご参照ください。

  https://www.renesas.com/jp/ja/document/mat/rl78g22-fast-prototyping-board-users-manual