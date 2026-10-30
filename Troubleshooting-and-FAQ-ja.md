# トラブルシューティングと FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · **日本語** · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## 新しい数式での最初のレンダリングが遅い

その数式用のグラフィックカードのシェーダーは、最初のレンダリングでコンパイルされます。行には残り時間とともに *シェーダーをコンパイル中* と表示され、その間はプロセッサがレンダリングします。同じ数式での以降のレンダリングはすぐに始まります（ドライバーがコンパイル済みのシェーダーを保持します）。

## Windows に「Windows によって PC が保護されました」と表示される

*詳細情報* ▸ *実行* をクリックします。このプログラムは有料の証明書で署名されていません。ご自身で確認する方法は README にあります：
[実行しても安全？](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ja.md#is-it-safe-to-run-check-it-yourself)。

## macOS で、プログラムが壊れている、または開けないと表示される

展開したフォルダで `xattr -dr com.apple.quarantine .` を一度実行してください（[[インストール|Installing-ja]] を参照）。

## 画像が Mandelbulb3D とわずかに異なる

構造は同じですが、ビット単位で同一ではありません：MB3D は 80 ビット精度で、このプログラムは 64 ビットで、グラフィックカードは単精度で計算します（深いズームでは自動的に倍精度に切り替わります）。モンテカルロと MutaGen は独自の乱数を使います。

## 「Not calculated: … memory」

画像が空きメモリに収まりません。**大判レンダー**（ツール タブ）なら、画像全体を保持せずにタイルに分けて 1 枚ずつ保存しながら計算します。複数のコンピュータでも計算できます。

## ライティングの変更が遅い／反射が消える

0.2.64 以降、ライティングの変更はすぐに表示され、反射は少し経つと自動的に戻ります。
[[ライティングの作業手順|Lighting-workflow-ja]] を参照してください。

## スウォームのコンピュータが何もしない

[[スウォームの設定|Swarm-setup-ja]] ▸ *うまくいかないとき* を参照してください。

## 未完了のレンダリング、設定、数式はどこにありますか？

[[インストール|Installing-ja]] ▸ *ファイルの保存場所* を参照してください。

## その他

[issues](https://github.com/thr32423/mb3d-rs/issues) を検索するか、新しい issue を作成してください。お使いのシステム、mb3d-rs のバージョン（ウィンドウのタイトル）、共有できればパラメータファイルも添えてください。
