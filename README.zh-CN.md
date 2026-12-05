# Roborigo Hardware（硬件仓库）

[**English**](README.md) | [Chinese](README.zh-CN.md)

**Roborigo 的机械设计源文件 —— 全开源、可 3D 打印的人形机器人。**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Hardware](https://img.shields.io/badge/hardware-3D%20printable-blueviolet.svg)](https://github.com/ZerothRobot/roborigo-hardware)
[![CAD](https://img.shields.io/badge/CAD-SolidWorks-red.svg)](https://www.solidworks.com/)
[![Project](https://img.shields.io/badge/project-open--source-brightgreen.svg)](https://github.com/ZerothRobot/roborigo)

## 简介

本仓库是 **[Roborigo](https://github.com/ZerothRobot/roborigo)** 的硬件子仓库，包含机器人本体的机械设计源文件（SolidWorks 零件与装配体）。

Roborigo 是一台全开源、可 3D 打印的人形机器人，拥有 **21 个自由度**与模块化关节模组：

- **21 自由度** —— 双腿 12、躯干 1、双臂 8。
- **模块化关节模组** —— 6 个 25 N·m 与 15 个 10 N·m 峰值扭矩模组。
- **可 3D 打印** —— 结构件可由普通 FDM 3D 打印机制作。
- **供电** —— 48 V / 5 Ah 电池。
- **重量** —— 整机约 9.5 kg。

## 仓库内容

```
roborigo-hardware/
└── Roborigo_V0.2/           # V0.2 机械设计（SolidWorks）
    ├── Roborigo.SLDASM      # 整机装配体
    ├── edu6.SLDASM          # EDU 版本装配体
    ├── *.SLDPRT             # 各零件源文件
    └── *.STEP               # 关节模组 STEP 参考文件
```

零件文件包括：

- **关节模组** —— 10 Nm / 25 Nm 关节模组（量产版本 V3.11-0929），含镜向版本。
- **本体结构件** —— 胸部、腰部、髋部、肩膀、上臂、前臂、大腿、膝部、小腿、脚部及各连接件。
- **安装固定件** —— 电池固定板、通信板支撑板、开发板载板与 IMU 固定件。
- **零位校准件** —— 髋部、腰部、肩部、手肘、膝盖、大腿-髋部、小腿法兰等部位的零位校准工装。
- **镜向件** —— 左右镜向零件，文件名以「镜向」开头。

## 使用说明

1. 将本仓库与其他 Roborigo 组件仓库克隆为同级目录（参见主仓库的[目录结构说明](https://github.com/ZerothRobot/roborigo#quick-start)）。
2. 使用较新版本的 **SolidWorks** 打开 `Roborigo_V0.2/Roborigo.SLDASM`，即可查看整机装配体。
3. 结构件可导出 STL 用于 FDM 3D 打印；打印参数与材料建议将随装配指南一并提供。

权威的机器人描述文件（URDF / MJCF / 网格 / 关节定义 / 执行器参数）位于 **[roborigo-description](https://github.com/ZerothRobot/roborigo-description)** 仓库，不在本仓库中。

## 后续计划

- 物料清单（BOM）
- 装配指南与校准流程
- 电子与 PCB 设计文件

## 相关仓库

| 仓库 | 职责 |
|---|---|
| **[roborigo](https://github.com/ZerothRobot/roborigo)** | 文档与仓库索引 |
| **[roborigo-description](https://github.com/ZerothRobot/roborigo-description)** | 权威机器人描述（URDF / MJCF / 网格） |
| **[roborigo-appearance](https://github.com/ZerothRobot/roborigo-appearance)** | 外壳与 DIY 工具（依赖本仓库） |

## 许可证

本仓库采用 [Apache License 2.0](LICENSE)，与 Roborigo 主仓库保持一致。
