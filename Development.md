# 开发说明

构建命令、SDK 参数、可执行目标和代码导航统一维护在[开发指南](https://github.com/hpsazz1/Xen/blob/main/assets/guide/development.md)，本页提供参与顺序。

## 准备环境

项目使用 Windows x64、C++20、CMake、ONNX Runtime、OpenCV 和 Dear ImGui。按开发指南准备当前 MSVC 与 SDK；启用测试还需 PowerShell 7，以及能导入 NumPy 和 OpenCV 的 Python。

不同 Provider 使用匹配的 ONNX Runtime 发行包与独立构建目录。不要替换 SDK 后直接沿用旧构建树；实际目标与依赖以 [CMakeLists.txt](https://github.com/hpsazz1/Xen/blob/main/CMakeLists.txt) 为准。

## 找到修改入口

| 主题 | 模块 |
| :-- | :-- |
| 启动、界面与配置 | `Xen/app/`、`Xen/overlay/`、`Xen/config/` |
| 实时画面与控制 | `Xen/capture/`、`Xen/detector/`、`Xen/aim/`、`Xen/runtime/` |
| 扳机、急停与弹道 | `Xen/trigger/`、`Xen/auto_stop/`、`Xen/recoil/` |
| 数据与模型工作台 | `Xen/data_collection/`、`Xen/model_workspace/`、`scripts/` |
| 自动验证 | `tests/` 与 CMake 测试登记 |

参数完整的离线分析和输入评价入口见[工具指南](https://github.com/hpsazz1/Xen/blob/main/assets/guide/tools.md)。界面检查可使用指南中的无设备预览目标；截图采用合成状态，不作为设备效果证据。

## 验证与提交

普通代码修改只构建受影响的 Release 目标并运行相关专项；单一 Provider 修改验证对应后端。共享 ABI、依赖或 Provider 拓扑变化以及发布流程才扩到必要矩阵。文档修改检查内容和链接，不构建二进制。

PR 写清问题、行为变化、实际验证与未执行条件，避免混入无关改动。构建测试、离线回放和用户前台物理验收分别记录，自动化不能代替用户启动设备输出。

详细约定见[贡献指南](https://github.com/hpsazz1/Xen/blob/main/CONTRIBUTING.md)；提交前检查材料不含凭据、用户配置或未授权数据。原创贡献遵循 [MIT 许可证](https://github.com/hpsazz1/Xen/blob/main/LICENSE)，第三方材料保留其许可。

[返回首页](Home) · [故障与帮助](FAQ)
