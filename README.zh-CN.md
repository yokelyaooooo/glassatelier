<div align="center">

# glassatelier

**Apple iOS 26 / macOS Tahoe 液态玻璃组件工坊与代码生成器。**

在 6 套高质感动态壁纸（或上传你自己的本地壁纸）上实时调节模糊、边缘折射、高光、色调与阴影，预览并交互 12 款原生苹果风格液态玻璃组件，一键导出 **纯 CSS**、**Tailwind v4**、**React + Framer Motion**、**SwiftUI `.glassEffect()`**、**Flutter** 与 **Jetpack Compose** 代码。

[![CI](https://github.com/yokelyaooooo/glassatelier/actions/workflows/ci.yml/badge.svg)](https://github.com/yokelyaooooo/glassatelier/actions/workflows/ci.yml)
[![Live Demo](https://img.shields.io/badge/在线体验-GitHub%20Pages-0a84ff.svg)](https://yokelyaooooo.github.io/glassatelier/)
[![License: MIT](https://img.shields.io/badge/license-MIT-2dd4bf.svg)](./LICENSE)

**[🚀 立即在线体验](https://yokelyaooooo.github.io/glassatelier/)** · [English](./README.md) · **简体中文**

</div>

---

<div align="center">
  <img src="./assets/hero-tahoe.png" alt="glassatelier Tahoe Dusk 液态玻璃主舞台" width="100%" />
</div>

<br />

## 动图演示

<div align="center">
  <img src="./assets/demo.gif" alt="glassatelier 切换壁纸、调节物理参数与导出 SwiftUI 代码演示" width="100%" />
</div>

---

## 核心特性

- **真实光学液态玻璃物理效果**：多层 `backdrop-filter: blur() saturate()`、高光边缘内阴影、色散微光与可开关的 **SVG `<feTurbulence>` + `<feDisplacementMap>` 边缘折射滤镜**。
- **6 套程序化高质感壁纸**：*Tahoe Dusk*、*Cupertino Daylight*、*Coastal Aurora*、*Kyoto Maple*、*Gallery Marble*、*Prismatic Studio*（零外链图片，离线即开）。
- **12 款可交互组件 + Stage Bento 主舞台**：Mac 悬浮 Dock（放大动效）、灵动媒体播放器、Spotlight 搜索胶囊、天气组件、通知叠层、液态分段控制器、ChatGPT 风格输入栏、个人卡片、液态滑块、导航栏、右键菜单与底部弹窗。
- **一键导出 6 大平台代码**：**Pure CSS**、**Tailwind v4**、**React + Framer Motion**、**SwiftUI `.glassEffect()`**、**Flutter (`BackdropFilter`)** 与 **Jetpack Compose**。
- **自定义壁纸与配方链接分享 *(v1.1)***：点击 `+ Photo` 可在纯本地加载自己的桌面/手机壁纸预览玻璃质感（零上传），点击 `Share` 可复制编码完整物理参数的 URL 分享链接。
- **零构建、零依赖**：纯原生 ES Modules + CSS，打开即用。

## 更多截图

<table>
  <tr>
    <td width="50%">
      <img src="./assets/light-cupertino.png" alt="Cupertino Daylight 浅色液态玻璃" width="100%" />
      <p align="center"><sub><strong>Cupertino Daylight</strong> — 通透清亮的浅色液态玻璃</sub></p>
    </td>
    <td width="50%">
      <img src="./assets/exporter-aurora.png" alt="SwiftUI 代码导出抽屉" width="100%" />
      <p align="center"><sub><strong>代码导出器</strong> — 实时生成 SwiftUI <code>.glassEffect()</code></sub></p>
    </td>
  </tr>
</table>

## 本地运行与测试

```bash
git clone https://github.com/yokelyaooooo/glassatelier.git
cd glassatelier
python -m http.server 8080
npm test
```

## 开源协议

[MIT](./LICENSE) © 2026 [yokelyaooooo](https://github.com/yokelyaooooo)
