# 疑難排解與常見問題

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · **繁體中文**
<!-- languages:end -->

## 使用新公式的第一次渲染很慢

這些公式的顯示卡著色器會在第一次渲染時編譯；那一行會顯示*正在編譯著色器*以及剩餘時間，這段期間由處理器渲染。之後使用相同公式的渲染會立刻開始（驅動程式會保留編譯好的著色器）。

## Windows 顯示「Windows 已保護您的電腦」

請按*其他資訊* ▸ *仍要執行*。這個程式沒有使用付費憑證簽署；如何自行檢查請見 README：
[執行它安全嗎？](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.zh-TW.md#is-it-safe-to-run-check-it-yourself)。

## macOS 顯示程式已損毀或無法開啟

在解壓縮出來的資料夾中執行一次 `xattr -dr com.apple.quarantine .`（請參閱
[[安裝|Installing-zh-TW]]）。

## 圖片看起來和 Mandelbulb3D 稍有不同

結構相同，但並非逐位元相同：MB3D 以 80 位元精度計算，這個程式用 64 位元，顯示卡則用單精度（深度縮放時會自動切換為雙精度）。蒙地卡羅與 MutaGen 使用自己的亂數。

## 「Not calculated: … memory」

圖片無法放進可用記憶體。**大圖渲染**（工具分頁）會把它分塊計算並逐一儲存，不必保存整張圖片，也能在多台電腦上進行。

## 調整光照很慢／反射消失了

從 0.2.64 起，光照變更會立刻顯示，反射也會在片刻之後自動恢復；請參閱[[光照工作流程|Lighting-workflow-zh-TW]]。

## 群集中的電腦一直閒置

請參閱[[群集設定|Swarm-setup-zh-TW]] ▸ *如果無法運作*。

## 我的未完成渲染、設定、公式放在哪裡？

請參閱[[安裝|Installing-zh-TW]] ▸ *您的檔案放在哪裡*。

## 其他問題

搜尋 [issues](https://github.com/thr32423/mb3d-rs/issues) 或開一個新的 issue，並附上您的系統、
mb3d-rs 版本（視窗標題）以及參數檔（如果可以分享的話）。
