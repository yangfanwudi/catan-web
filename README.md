# 卡坦岛 · 网页单机版

经典桌游《卡坦岛》的纯网页实现，2~4 人，支持真人 / AI 混合。

线上：https://catan.vocabfan.online/ （首页） · https://catan.vocabfan.online/play/ （直接开玩）

## 目录结构

```
├─ index.html        首页（落地页，含完整 SEO/OG/JSON-LD）
├─ play/index.html   游戏页（由 卡坦岛/tools/optimize-web.py 生成：单文件 + 12 张 webp 外置）
├─ play/assets/      游戏图片（webp，合计约 0.9MB）
├─ og-cover.png      OG/Twitter 分享封面（1200×630）
├─ sitemap.xml       站点地图（/ 与 /play/）
├─ robots.txt        声明 Sitemap
└─ ads.txt           预留的公开广告文件 ID（当前页面未投放广告）
```

## 更新流程

1. 改动游戏源码：仓库 `zcode工作流/卡坦岛`（index.html / css / js / assets）
2. 在该目录执行：
   - `node tests/engine.test.js`（引擎测试）
   - `node tools/build.js`（打包单文件 dist/卡坦岛.html）
   - `python tools/optimize-web.py`（生成 dist/web/play/，自动注入 SEO meta）
3. 把 `dist/web/` 下的 `index.html`、`og-cover.png`、`sitemap.xml` 与 `play/` 整目录复制到本仓库根目录
4. 提交并推送，GitHub Pages 自动发布（自定义域 catan.vocabfan.online）

注意：游戏逻辑的权威源码在 `zcode工作流/卡坦岛`，本仓库只是部署产物；不要直接改这里的 play/index.html（会被下次构建覆盖）。

非官方粉丝实现，仅供个人学习和娱乐。原版版权归其权利人所有。
