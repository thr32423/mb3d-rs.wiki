# 光照工作流程

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · **简体中文** · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

一种好的工作方法：先对图片做普通渲染，然后尝试光照，最后再加上耗时的部分。

## 1. 渲染

设置好视图和公式，然后点击**计算 3D**。如果开启了硬阴影、环境光遮蔽或反射，它们会在主渲染之后计算；进度条旁边的状态行会显示当前阶段以及整张图片的剩余时间。

## 2. 尝试光照

打开**光照**并修改；每次修改都会立即显示：

- **颜色、强度、高光、漫反射：** 立即重绘，硬阴影保持计算时的样子。
- **移动光源**（光源 X 角 / 光源 Y 角，或定位光源）：图片立即改变；该光源的阴影暂时保持在原来的位置。
- **反射和景深**在您修改期间会被省略。

当您一秒半不再改动光照时，程序会重新加上反射和景深，并重新计算您移动过的光源的阴影。状态行会说明接下来要做什么（*reflections next*、*shadows next*）以及正在做什么（*adding reflections*、*redoing shadows*）。新的修改会中止它，因此滑块总是能及时响应。

## 3. 后期处理

**后期处理**窗口可以明确地计算硬阴影（用
*HS* 选择光源）、环境光遮蔽、反射和景深，也可以只针对选定区域计算。

## 4. 保存

等进度条旁边的状态行再次变空后再保存：这时反射和阴影都已在图片中。*保存图片*保存图片；*Save m3i* 保留完整的结果，以便您以后再次修改光照。

## 停止的渲染

您停止的渲染（在最初 10 秒之后）会被保留。在此期间您可以修改光照：下一次对同一图片执行**计算 3D** 时会询问是否继续，并从原处接着计算。参见 README 中的
[未完成的渲染](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.zh-CN.md#good-to-know-1)。
