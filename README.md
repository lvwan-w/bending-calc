# Flexural Stress & Strain Calculator (`bending-calc`)

[English](#english) | [中文](#中文) |  **[Live Demo](https://lvwan-w.github.io/bending-calc/)**

---

## English

A lightweight, single-file web calculator for computing maximum flexural strain, maximum flexural stress, and apparent flexural modulus in standard beam bending tests.

### ✨ Features
* **Three Input Scenarios:** Dynamically switches required fields depending on whether you know both deflection and force, deflection with modulus, or force with modulus.
* **Multiple Loading Setups:** Supports 3-point bending as well as 4-point bending with third-span (`L/3`) and quarter-span (`L/4`) configurations.
* **Instant Updates:** Recalculates strain (in `mm/mm` and `%`), stress (`MPa`), and apparent modulus (`MPa`) automatically as you type.
* **Zero Dependencies:** Built purely with vanilla HTML, CSS, and JavaScript in one standalone file, making it easy to embed in Notion, blogs, or GitHub Pages.

### 📐 Supported Formulas
* **3-Point Bending:** Strain factor `6.0`, Stress factor `1.5`
* **4-Point Bending (`L/3`):** Strain factor `4.70`, Stress factor `1.0`
* **4-Point Bending (`L/4`):** Strain factor `4.36`, Stress factor `0.75`

### 🚀 Usage
1. Download `index.html` and open it directly in any web browser.
2. Or enable **GitHub Pages** in repository settings (`Settings -> Pages -> Deploy from main branch`) to access and embed it online.

---

## 中文

一个轻量级单文件网页计算工具，用于快速计算材料力学弯曲试验中的最大弯曲应变、最大弯曲应力及表观弯曲模量。

### ✨ 核心功能
* **三种已知条件切换：** 支持同时输入挠度与载荷（自动反推表观弯曲模量），或仅已知挠度/载荷搭配弯曲模量进行计算。
* **多种加载模式：** 内置三点弯曲以及 `L/3` 跨距、`L/4` 跨距四点弯曲的标准计算系数。
* **实时动态计算：** 修改任意尺寸或力学参数时，实时同步更新应变（含 `mm/mm` 与百分比）、应力（`MPa`）及表观模量（`MPa`）结果。
* **单文件零依赖：** 纯原生前端实现，下载即可离线使用，也适合直接部署到 GitHub Pages 或嵌入 Notion 笔记页面。

### 📐 内置计算系数
* **三点弯曲：** 应变系数 `6.0`，应力系数 `1.5`
* **四点弯曲 (`L/3`)：** 应变系数 `4.70`，应力系数 `1.0`
* **四点弯曲 (`L/4`)：** 应变系数 `4.36`，应力系数 `0.75`

### 🚀 使用方法
1. 下载 `index.html` 后直接双击用浏览器打开即可使用。
2. 也可以在 GitHub 仓库的 **Settings -> Pages** 中选择 `main` 分支开启网页托管，生成在线链接直接访问或嵌入其他网页。
