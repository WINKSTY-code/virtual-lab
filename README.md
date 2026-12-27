<div align="center">

# 虚拟实验室 · Virtual Lab

**苏科版初中物理 · 声 · 光 · 热 · 力 · 电与磁**

单个 HTML 文件即可离线运行的初中物理互动实验聚合页

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-16a34a?logo=github)](https://winksty-code.github.io/virtual-lab/)
[![Latest Release](https://img.shields.io/github/v/release/WINKSTY-code/virtual-lab?label=release&color=0ea5e9)](https://github.com/WINKSTY-code/virtual-lab/releases/latest)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Single File](https://img.shields.io/badge/single--file-16.74%20MB-ff6b35)](#离线使用)
[![Offline Ready](https://img.shields.io/badge/offline-ready-8250df)](#离线使用)

[**▶ 在线体验**](https://winksty-code.github.io/virtual-lab/) · [**下载离线版**](https://github.com/WINKSTY-code/virtual-lab/releases/latest) · [更新日志](CHANGELOG.md)

![虚拟实验室首页](docs/screenshots/home.svg)

</div>

## 简介

「虚拟实验室 by winksty」是一个面向**苏科版初中物理**的互动实验聚合页：把光学、经典电学、声学、热学与物态、力与运动、密度和分子、电磁与家庭电路七个实验室和 3D 案例合集，收进**同一个 HTML 文件**。

- **单文件**：全部页面、样式、脚本、3D 场景都内联在 `index.html`（约 16.74 MB，含 28 个 gzip 压缩载荷），不依赖任何外部资源。
- **离线可用**：断网也能用，双击文件即可在浏览器中打开；在线版与离线版为同一份文件。
- **可交互**：拖拽画布、滑杆调参、多栏实时读数；3D 场景支持拖拽旋转、滚轮缩放与章节回放。
- **面向课堂**：按电脑大屏 + 鼠标操作设计，适合课堂演示与学生自主探究。

## 快速开始

### 在线使用

直接打开 👉 **<https://winksty-code.github.io/virtual-lab/>**

推荐使用 Chrome / Edge 等现代浏览器，电脑端全屏体验最佳。

### 离线使用

1. 到 [Releases](https://github.com/WINKSTY-code/virtual-lab/releases/latest) 下载最新版的 `virtual-lab-vX.Y.Z.html`（或直接下载仓库根目录的 `index.html`）；
2. 双击用浏览器打开，无需联网、无需安装任何软件。

## 实验室一览

| 编号 | 实验室 | 内容 | 规模 |
| :---: | --- | --- | --- |
| LAB 01 | **光学** | 光的反射、折射与透镜成像，都能动手调 | 11 个实验场景 · 2 个拓展案例 |
| LAB 02 | **经典电学** | 3D 接线台，接上电就能看见电流往哪走 | 11 个专题 · 74 个互动实验 |
| LAB 03 | **声学** | 从声音的产生到噪声控制，一路做到主动降噪 | 10 个专题页签 · 4 个页内拓展 |
| LAB 04 | **热学与物态** | 从温度计、比热容到四冲程，冷和热都摸得着 | 11 个专题页签 · 9 个互动演示 |
| LAB 05 | **力与运动** | 从刻度尺、测力计到杠杆、浮力，十四件器材挨个上手 | 14 个实验 · 5 个测量工具 |
| LAB 06 | **密度和分子** | 托盘天平、量筒、气体扩散、分子模型、静电现象，再到 α 粒子散射与微观粒子 | 14 个实验 · 2 个测量器材 |
| LAB 07 | **电磁与家庭电路** | 磁体、螺线管、电动机和家庭电路，电与磁一次看全 | 7 个实验 · 4 个电磁 |
| LAB 08 | **3D 案例合集** | 转起来看：20 个 3D 场景，拖拽旋转、滚轮缩放 | 20 个 3D 场景 · 6 个光学实验室 3D |

## 版本与发布

- 当前最新版本：**V7.5.18**（2026-12-27），见 [Releases](https://github.com/WINKSTY-code/virtual-lab/releases/latest) 与 [CHANGELOG.md](CHANGELOG.md)。
- 版本号规则：`V<主>.<次>.<修订>`，Git 标签为 `v<主>.<次>.<修订>`（如 `v7.5.18`）。
- 每个 Release 附带对应的离线单文件 `virtual-lab-vX.Y.Z.html`，与仓库根目录 `index.html` 为同一文件。
- 推送到 `main` 后，GitHub Actions 自动把根目录部署到 GitHub Pages（`.github/workflows/pages.yml`）；发新版本时手动运行 `Create Release` 工作流（`.github/workflows/release.yml`）。

## 目录结构

```text
.
├── index.html                  # 虚拟实验室 V7.5.18 · 离线单文件（GitHub Pages 入口）
├── CHANGELOG.md                # 更新日志
├── LICENSE                     # CC BY-NC-SA 4.0
├── docs/
│   ├── screenshots/            # README 截图
│   └── releases/               # 各版本 Release 说明
└── .github/workflows/
    ├── pages.yml               # 推送 main → 自动部署 GitHub Pages
    └── release.yml             # 手动触发 → 创建标签与 Release
```

## 更新日志

最近几个版本的主要变化（完整记录见 [CHANGELOG.md](CHANGELOG.md)）：

### V7.5.18（2026-12-27）
- 密度和分子实验室（LAB 06）新增第 14 个页签「走进分子世界」：三个模型、酒精与水混合两个模式，含 3D 回放入口。
- 3D 案例合集（LAB 08）新增「走进分子世界 · 10.1」3D 回放，3D 卡片 19 → 20。

### V7.5.17（2026-12-27）
- 密度和分子实验室新增「摩擦起电」「两种电荷」「避雷针」3 个互动页签（页签 10 → 13）。
- 3D 案例合集新增「静电现象 · 10.2」3D 回放。

### V7.5.16（2026-12-25）
- 密度和分子实验室新增「α 粒子散射」「微观粒子层次」2 个互动页签。
- 3D 案例合集新增「探索更小的微粒 · 10.3」3D 回放。

## 声明与许可

- **作者**：WINKSTY（GitHub：[WINKSTY-code](https://github.com/WINKSTY-code)）· 本页面由 AI agent 制作。
- **教材版本**：苏科版初中物理（八年级上 / 下册）。
- **许可协议**：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)（署名-非商业性使用-相同方式共享 4.0 国际）。转载请注明作者与出处，不得用于商业用途；基于本作品的改编作品须以相同协议共享。
