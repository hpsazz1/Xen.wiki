# Xen 使用手册

Xen 是 Windows 上的 C++20 实时视觉工作台，将画面采集、ONNX 推理、控制设置、数据审核和模型训练集中在原生界面中。

本 Wiki 提供任务入口；完整参数与命令以仓库 `main` 中的[公开指南](https://github.com/hpsazz1/Xen/blob/main/assets/guide/development.md)为准。版本与验收范围以对应发布说明为准。

**当前正式版本：[2026.09.29](https://github.com/hpsazz1/Xen/releases/tag/v2026.09.29)**。用户已完成压枪、急停＋扳机及实战测试并接受整体效果；[仓库首页](https://github.com/hpsazz1/Xen#实测精选)提供三段原速精选 GIF 与 MP4。正式采用保留已验证程序和现役模型，训练在主机、辅机仅采集。

## 从这里开始

| 目标 | 页面 |
| :-- | :-- |
| 第一次启动并确认画面 | [快速开始](Getting-Started) |
| 配置模型、控制与输入许可 | [配置说明](Configuration) |
| 整理素材、审核标签与训练候选 | [数据与训练](Data-and-Training) |
| 构建、定位源码或提交改进 | [开发说明](Development) |
| 处理常见疑问 | [常见问题](FAQ) |

![采集与批量审核](https://raw.githubusercontent.com/hpsazz1/Xen/main/assets/readme/collection.png)

图片为生产 UI 的白色主题无设备演示状态，不代表实时性能或实战效果。

## 三条工作流

- 实时使用：选择画面源与模型 → 未武装预览 → 核对配置 → 用户按需手动启用。
- 模型改进：按需采集 → 人工审核 → 冻结数据 → 训练 → 独立评价 → 手动采用或回退。双机部署中辅机仅采集，训练在主机执行。
- 问题定位：保留版本与复现步骤 → 查看相关状态和记录 → 脱敏后报告。自动测试、离线评价与真实设备体验分别记录。

[仓库首页](https://github.com/hpsazz1/Xen) · [支持说明](https://github.com/hpsazz1/Xen/blob/main/SUPPORT.md) · [安全报告](https://github.com/hpsazz1/Xen/blob/main/SECURITY.md)
