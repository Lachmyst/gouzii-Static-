# Gouzii · 私人书架

双击 `index.html` 即可本地打开；无需安装依赖、打包或联网。也可以将整个目录放在任意静态文件服务器。若要在本机使用 HTTP，进入本目录执行 `python -m http.server 8000 --bind 127.0.0.1`，打开 http://127.0.0.1:8000/ 。没有后端、帐号、统计或外部 API。

## 如何使用

- 滚轮、拖动、左右箭头或方向键选书；Wave 是斜向悬浮排列，Shelf 是书脊排列（快捷键 S）。
- 点击选中的书或按 Enter 取书。拖动可以看书脊和封底；点击「打开这一页」或按 O，开封后将进入这本书独有的 HTML 页面。
- 书架页按 Escape 收回书本或关闭目录；进入空白页面后，用浏览器的后退返回上一本的位置。
- 目录和随机按钮均可选书。无 WebGL 时使用封面书架；禁用 JavaScript 时仍可从链接清单进入页面。

## 写文章

`pages/` 下的 12 个 HTML 文件有各自的标题和 URL，正文均为空，没有示例文章。直接在目标文件的 `<body>` 中写内容即可。书名、书架标签及对应 URL 集中在首页 `const books` 数组内。

1. Salt Year → `pages/salt-year.html`
2. The Quiet Engine → `pages/the-quiet-engine.html`
3. Paper Orchards → `pages/paper-orchards.html`
4. Night Ferry to Vasa → `pages/night-ferry-to-vasa.html`
5. A Field Guide to Leaving → `pages/a-field-guide-to-leaving.html`
6. The Glass Almanac → `pages/the-glass-almanac.html`
7. Low Sun, Long Road → `pages/low-sun-long-road.html`
8. The Cartographer’s Daughter → `pages/the-cartographers-daughter.html`
9. Static Bloom → `pages/static-bloom.html`
10. Borrowed Weather → `pages/borrowed-weather.html`
11. Milk Teeth → `pages/milk-teeth.html`
12. Slow Machines → `pages/slow-machines.html`

## 素材

- 初始藏书、书名、作者与封面来自所给 Folio 创作提示词；书架信息是视觉设定，不代表已发布的博文。封面按原提示的服务处理后保存在 assets/covers/。如计划公开发布，请自行确认封面授权。
- Three.js r160（MIT）与三款字体 Caveat、Inter Tight、JetBrains Mono（SIL OFL）随项目保存；许可文件在 assets/。常规网站读取 assets/three.module.js 和独立 WebP；assets/direct-file.js 仅在直接双击首页时使用，封装同版本模块和图片以兼容 file:// 的浏览器限制。
