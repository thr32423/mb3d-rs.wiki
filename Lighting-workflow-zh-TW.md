# 光照工作流程

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · **繁體中文**
<!-- languages:end -->

一種不錯的工作方式：先單純地渲染圖片，再試試光照，最後才加上耗時的部分。

## 1. 渲染

設定好視角與公式，然後按**計算 3D**。如果開啟了硬陰影、環境光遮蔽或反射，這些會在主要渲染之後計算；進度列旁邊那一行會顯示目前的階段，以及整張圖片的剩餘時間。

## 2. 試試燈光

開啟**光照**並調整；每項變更都會立刻顯示：

- **顏色、強度、鏡面反射、漫射：**立刻以原先計算的硬陰影重繪。
- **移動燈光**（燈光 X 角 / 燈光 Y 角，或定位光源）：圖片會立刻改變；該燈光的陰影暫時留在原處。
- 調整期間會先省略**反射與景深**。

當您停止調整光照一秒半後，程式會重新加上反射與景深，並重新計算被移動之燈光的陰影。那一行會說明接下來要做什麼（*reflections next*、*shadows next*）以及正在進行什麼（*adding reflections*、*redoing shadows*）。新的變更會中斷它，所以滑桿總是能即時回應。

## 3. 後製處理

**後製處理**視窗可以明確地計算硬陰影（用 *HS* 選擇燈光）、環境光遮蔽、反射與景深，也可以只計算選取的範圍。

## 4. 儲存

等進度列旁邊那一行再次清空後再儲存：這時反射和陰影都已在圖片中。*儲存圖片*會儲存圖片；*Save m3i* 會保留完整的結果，讓您之後還能再調整光照。

## 停止的渲染

您停止的渲染（在最初 10 秒之後）會被保留。這段期間您可以調整光照：下一次對同一張圖片按**計算 3D** 時，程式會詢問是否要繼續，並從原處接著算下去。請參閱 README 中的
[未完成的渲染](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.zh-TW.md#good-to-know-1)。
