# 常见问题

完整参数见[控制指南](https://github.com/hpsazz1/Xen/blob/main/assets/guide/controls.md)、[训练指南](https://github.com/hpsazz1/Xen/blob/main/assets/guide/training.md)和[开发指南](https://github.com/hpsazz1/Xen/blob/main/assets/guide/development.md)。

## 为什么模型能选中，却不能正常使用？

先核对 ONNX 输出契约、类别定义、输入尺寸与所选 Provider 的依赖。支持检测、分割等任务类型不意味着任意导出格式兼容。首次检查保持输出未武装，记录具体错误，不靠反复切换设备输出排查模型问题。

## 为什么有画面却没有控制输出？

画面可达不等于输入获准。查看界面的武装、按键、焦点、输入健康、目标和功能开关状态；自动急停还受后端能力限制。不要绕过阻断，按[快速开始](Getting-Started)逐项核对。

## 为什么无框图片仍要审核？

可能确实没有目标，也可能漏检、推理失败或图像无效。确认无活体目标后才可作为空标签背景样本；未知样本保留待审核。详见[数据与训练](Data-and-Training)。

## 可以在辅机训练，或训练后自动换模型吗？

本项目双机工作流约定辅机仅采集，主机训练。候选需独立评价，再由用户显式导入并选择；训练成功不会自动替换现役模型。

## 升级时可以删除整个 cache 吗？

不可以。它包含素材、工作台设置、训练作业、弹道和运行证据。先按用途核对并备份所需数据；训练环境绑定也应在目标机器重新检查。

## ACK、模型预计完成和测试通过是否证明实际效果？

不能。软件命令、协议回执、离线指标与真实设备效果是不同证据。输入记录的节奏分级也不证明游戏已停稳；分析入口与边界见[工具指南](https://github.com/hpsazz1/Xen/blob/main/assets/guide/tools.md)。

## 如何提交问题或安全报告？

普通故障按[支持说明](https://github.com/hpsazz1/Xen/blob/main/SUPPORT.md)提供提交或包版本、后端、画面来源、最小复现、预期与实际行为及脱敏材料。不要上传完整私人配置、凭据或未经许可的数据。

漏洞和凭据泄露按[安全政策](https://github.com/hpsazz1/Xen/blob/main/SECURITY.md)进入私密报告渠道，不在公开 Issue 披露利用细节。社区交流遵守[行为准则](https://github.com/hpsazz1/Xen/blob/main/CODE_OF_CONDUCT.md)。

[返回首页](Home)
