# Question:
* マイコンボードに書き込む時間が長いように感じます。
* 書き込み時間を短くすることはできますか。

# Answer:
* マイコンボードに書き込む際、書き込み時間が長くなる場合があります。
* 書き込み処理に問題はありませんが、長すぎると感じる場合は以下手順にて設定を行ってください。
* 「デバイスマネージャ」を開き、該当するCOMポートを選択
<img width="341" alt="G15_COMポート設定1_edit" src="https://user-images.githubusercontent.com/99001808/214198117-af2491c0-8d08-4679-8e1f-5e93657ab5f6.png">

* 右クリックし「プロパティ」を選択
<img width="343" alt="G15_COMポート設定2_edit" src="https://user-images.githubusercontent.com/99001808/214198176-0a34f40f-be76-4251-b482-c904e0b0cf0d.png">

* 「ポートの設定」タブから「詳細設定」を選択
<img width="346" alt="G15_COMポート設定3_edit" src="https://user-images.githubusercontent.com/99001808/214198189-2ffd15ad-4ee4-40ab-883d-3a72539ab49b.png">

* 「待ち時間 (msec)」を5に変更
<img width="475" alt="G15_COMポート設定4_edit" src="https://user-images.githubusercontent.com/99001808/214198198-d4c7cead-4c23-4528-99c8-810ab63516ac.png">