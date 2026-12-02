---
sidebar_position: 0
---

# 社区工具

介绍社区开发者分享的 YooAsset 相关工具，帮助进行资源开发、构建和分析。

## AndroidAppSizeCompare

AndroidAppSizeCompare 是社区开发者狂飙（networm）分享的 Android 包体大小对比工具，可比较两个版本的 APK 或 AAB，查看文件及目录的体积变化。工具支持通过 YooAsset 资源清单，将哈希文件名还原为 BundleName 后进行对比，便于定位资源包的体积变化，并支持导出 CSV。

文章中的验证环境为 YooAsset 3.0.5；YooAsset 清单解析仅支持未加密的 `FileVersion=2` 清单。

- 使用教程：[《Android 应用大小对比工具》](https://networm.me/2026/11/29/android-app-size-compare/)
- 源码仓库：[networm/AndroidAppSizeCompare](https://github.com/networm/AndroidAppSizeCompare)
