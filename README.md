# Gouzii · The night archive

双击 `index.html` 打开。纯静态 HTML/CSS/JavaScript，无需安装依赖，也不需要构建；可部署到任意静态文件服务器。展柜素材已保存在本地，首屏轻量预览与五张独立图片按需加载；完整展柜无需外部图片服务。

## 使用方法

- 桌面悬停显示藏品名称，点击任意壁龛向前推进镜头，进入对应的详情入口；手机端为上二下三的展柜。
- 详情左侧（手机底部）的「进入页面」打开独立 HTML。左右按钮或方向键切换五个藏品，返回展柜 / Escape 回到首页。
- 顶部 Index 可以直接访问每个入口。首个入口为澳门一日游互动行程页，其余页面暂时留空。

## 页面

1. 澳门一日游 → `pages/cloud-bunny.html`（互动时间轴、路线选择、随身清单）
2. Mochi Seal → `pages/mochi-seal.html`
3. Puff Axolotl → `pages/puff-axolotl.html`
4. Honey Bear → `pages/honey-bear.html`
5. Wool Sheep → `pages/wool-sheep.html`

之前书架版的 12 个独立页面和素材保留在原位置，现首页不再加载它们。旧链接仍然可用。

## 性能与素材

- 首页使用约 44 KB 的本地 WebP 展柜预览，移动端用约 4 KB 墙面贴图；五个藏品是独立 WebP，进入视口后逐张加载，点击或键盘聚焦优先加载相应图片。柔化背景仅在打开桌面详情时加载，不再运行 Canvas 裁切和导出。
- 主图源自用户提供的 PUFFLE 提示词，公开部署前请确认封面/图片授权。
- Newsreader 和 DM Sans 作为独立本地 WOFF2 资源，首页及澳门行程页共享字体和暖色暗底；SIL OFL 许可证见 assets/。

可选本地服务：在项目目录执行 `python -m http.server 8000 --bind 127.0.0.1`，打开 http://127.0.0.1:8000/。
