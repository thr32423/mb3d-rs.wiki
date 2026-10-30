# ライティングの作業手順

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · **日本語** · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

おすすめの進め方：まず画像を普通にレンダリングし、それからライティングを試し、時間のかかる処理は最後に加えます。

## 1. レンダリング

視点と数式を決めてから **3D計算** を押します。ハードシャドウ、アンビエントオクルージョン、反射をオンにしている場合、それらはメインのレンダリングの後に計算されます。バーの横の行に、現在の段階と画像全体の残り時間が表示されます。

## 2. ライトを試す

**ライティング** を開いて設定を変えてみてください。変更はどれもすぐに表示されます。

- **色、強度、鏡面、拡散：** 計算済みのハードシャドウを使って、すぐに描き直されます。
- **ライトを動かす**（ライト X角 / ライト Y角、または位置ライト）：画像はすぐに変わります。そのライトの影は、しばらくは元の位置のままです。
- **反射と被写界深度** は、設定を変えている間は省かれます。

ライティングに 1.5 秒触れずにいると、プログラムは反射と被写界深度を再び加え、動かしたライトの影を計算し直します。行には次に行う処理（*reflections next*、
*shadows next*）と実行中の処理（*adding reflections*、*redoing shadows*）が表示されます。新しい変更を加えるとこの処理は止まるので、スライダーはいつでもすぐに反応します。

## 3. ポストプロセス

**ポストプロセス** ウィンドウでは、ハードシャドウ（*HS* でライトを選びます）、アンビエントオクルージョン、反射、被写界深度を明示的に計算できます。選択範囲だけを計算することもできます。

## 4. 保存

バーの横の行が再び空になったら保存してください。そのときには反射と影が画像に入っています。*画像保存* は画像を保存します。*Save m3i* は結果全体を保存するので、後でライティングを変え直すことができます。

## 停止したレンダリング

停止したレンダリングは（開始から 10 秒を過ぎていれば）保持されます。その間にライティングを変えてもかまいません。同じ画像で次に **3D計算** を押すと、続けるかどうかを尋ねられ、中断したところから再開します。README の
[未完了のレンダリング](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ja.md#good-to-know-1) を参照してください。
