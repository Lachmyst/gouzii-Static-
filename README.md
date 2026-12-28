# Gouzii · The night archive

双击 `index.html` 打开。纯静态 HTML/CSS/JavaScript，无需安装依赖，也不需要构建；可部署到任意静态文件服务器。主图按照新提示词使用远程展柜图片，所以完整展柜效果需要网络；加载失败时仍可选择入口。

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

- 首页仅一张按提示词远程加载的 WebP 主图（3504×2336），无 WebGL、无需 Three.js、不设持续渲染循环。移动/缩放采用 CSS transform 和透明度，减少动态重绘；柔化背景和手机墙面的贴图仅在加载后一次性生成，不在动画过程中计算。
- 主图源自用户提供的 PUFFLE 提示词，公开部署前请确认封面/图片授权。
- Newsreader 和 DM Sans 字体随首页内联（若下载失败则退回系统字体）。SIL OFL 许可证见 `assets/`。

可选本地服务：在项目目录执行 `python -m http.server 8000 --bind 127.0.0.1`，打开 http://127.0.0.1:8000/。
