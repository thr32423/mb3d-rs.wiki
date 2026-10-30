# 故障排除与常见问题

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · **简体中文** · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## 使用新公式的第一次渲染很慢

这些公式的显卡着色器会在第一次渲染时编译；状态行会显示*正在编译着色器*和剩余时间，在此期间由处理器渲染。之后使用相同公式的渲染会立即开始（驱动会保留编译好的着色器）。

## Windows 显示"Windows 已保护你的电脑"（"Windows protected your PC"）

点击*更多信息*（*More info*）▸ *仍要运行*（*Run anyway*）。本程序没有用付费证书签名；如何自己检查，参见 README：
[运行它安全吗？](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.zh-CN.md#is-it-safe-to-run-check-it-yourself)。

## macOS 提示程序已损坏或无法打开

在解压出的文件夹中运行一次 `xattr -dr com.apple.quarantine .`（参见
[[安装|Installing-zh-CN]]）。

## 图片看起来与 Mandelbulb3D 略有不同

结构相同，但并非逐位一致：MB3D 使用 80 位精度计算，本程序使用 64 位，显卡使用单精度（深度放大时会自动切换到双精度）。蒙特卡洛和 MutaGen 使用自己的随机数。

## "Not calculated: … memory"

图片放不进空闲内存。**大图渲染**（工具选项卡）把它分块计算并逐个保存，无需把整张图片放在内存中，也可以在多台计算机上进行。

## 修改光照很慢 / 反射消失了

从 0.2.64 起，光照的修改会立即显示，反射过一会儿会自动回来；参见[[光照工作流程|Lighting-workflow-zh-CN]]。

## 集群中的计算机一直空闲

参见[[集群设置|Swarm-setup-zh-CN]] ▸ *如果不工作*。

## 我的未完成渲染、设置、公式在哪里？

参见[[安装|Installing-zh-CN]] ▸ *您的文件在哪里*。

## 其他问题

搜索 [issues](https://github.com/thr32423/mb3d-rs/issues)，或新建一个 issue，注明您的系统、
mb3d-rs 版本（窗口标题）以及参数文件（如果可以分享的话）。
