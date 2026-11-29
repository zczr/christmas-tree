# 圣诞树 v17.6 · Christmas Tree

单页 3D 圣诞树（Three.js 粒子 + 金色装饰 + 照片挂树 + 手势识别），整站资源已本地化，**不依赖任何 CDN**，部署后国内也能直接打开。

## 页面

- `index.html` — 入口页（GitHub Pages 主页）
- `vendor/` — 本地化的依赖：Three.js 0.160、MediaPipe Tasks Vision 0.10.3（wasm + 手部关键点模型）、Google 字体

## 交互

- 鼠标拖动 / 单指拖动：旋转视角，滚轮 / 双指：缩放
- 侧栏可调粒子数量、颜色、发光强度、雪景等参数
- 可上传照片挂到树上，点击树身有散开效果
- 手势模式：允许摄像头后，用「OK」手势触发交互（首次需下载约 7.5MB 模型，已随仓库本地化）

## 部署

仓库根目录即站点根目录，GitHub Pages 选择 `main` 分支 `/ (root)` 即可；`.nojekyll` 已就位，避免 Jekyll 处理静态资源。

## 来源

页面代码来自开源整理仓库 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（原始出处为飞书文档《12.13号圣诞树代码🎄V17.6版本》），本仓库在其基础上做了依赖本地化与标题调整。
