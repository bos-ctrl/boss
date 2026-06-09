# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

Boss 的 3D 个人主页 — 纯静态网站，无需构建工具或服务器，直接打开 HTML 文件即可运行。

## 如何运行

直接在浏览器中打开 `index.html`。没有构建步骤、没有包管理器、没有本地服务器。

## 技术栈

- **Three.js** 通过 CDN 加载：`index.html` 使用 ES import map (`unpkg.com/three@0.160.0`)，`boss-3d-home.html` 使用旧版 CDN script 标签 (`three.js/r128`)
- 纯 HTML/CSS/JS，无框架
- 中英双语内容

## 文件说明

- `index.html` — **当前主版本**。包含完整的个人主页，使用 Three.js 粒子背景、3D 折叠面板滚动效果、鼠标驱动的 3D 倾斜、程序化生成的行星（带星环）、浮动几何体
- `boss-3d-home.html` — 早期替代版本。卡片网格布局 + 模态弹窗，星空粒子背景更简单

## 关键架构模式

### 3D 折叠面板系统 (index.html)

各个内容区块（section）使用 CSS 3D transform 实现折叠/展开动画。每个 `.section` 内的 `.container` 默认为 `rotateX(-75deg)`（折叠状态），视口内可见时通过 IntersectionObserver 添加 `.folded-open` 类（展平），滚出视口上方时添加 `.folded-away` 类（向前折叠）。hero 区域不受折叠影响。

### 粒子系统

三层粒子，距离和鼠标吸引力递增：
- **Layer 1**（2000 个粒子）：深层星场，距离 4-14，吸引力弱
- **Layer 2**（500 个粒子）：中层发光尘埃，距离 2-8，吸引力中等
- **Layer 3**（150 个粒子）：近场高亮粒子，距离 1.5-6，吸引力强，带独立闪烁

每层粒子都存储 `base` 位置，通过向 base 回弹 + 向鼠标世界坐标吸引的合力实现动态效果。

### 碎片化/散落布局

卡片网格默认有轻微随机旋转和位移（通过 `:nth-child` 选择器）。悬停时通过 `!important` 重置旋转。移动端通过 `:nth-child(n)` 重置所有旋转和位移。

### CSS 自定义属性

颜色主题定义在 `:root` 中，使用 `--primary` (cyan)、`--accent` (purple)、`--accent2` (pink) 等变量。

## 编辑注意事项

- Three.js 通过 CDN 的 import map 加载，需确保网络连接正常
- 修改 3D 相关代码时，注意动画循环使用 `dt`（delta time）保证帧率无关
- 移动端响应式断点为 768px，会简化折叠效果和散落布局
- `boss-3d-home.html` 使用的是 Three.js r128 的全局脚本加载方式（`THREE.xxx`），与 `index.html` 的 ES module 导入方式（`import * as THREE from 'three'`）不同
