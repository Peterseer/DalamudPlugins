# DalamudPlugins

国服 XIVLauncherCN 自定义 Dalamud 插件库索引，格式兼容 `pluginmaster.json`。

## 添加插件库

在启动器 **设置 → 实验性功能 → 自定义插件库** 中添加：

```text
https://raw.githubusercontent.com/Peterseer/DalamudPlugins/main/pluginmaster.json
```

## 仓库结构

```text
pluginmaster.json       # 插件索引（启动器读取此文件）
AICompanion/icon.png    # 各插件图标
```

## 自动更新

本仓库的 `pluginmaster.json` 由插件源码仓库 [DalamudSamplePlugin](https://github.com/Peterseer/DalamudSamplePlugin) 的 GitHub Actions 在每次 Release 后自动更新。

如需手动添加新插件：在 `pluginmaster.json` 中追加条目，并将图标放入对应子目录（如 `MyPlugin/icon.png`）。
