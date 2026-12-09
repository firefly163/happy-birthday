# 生日惊喜网页（立体信件 + 便利贴 + 回忆手账）

基于 [Munna-Scriptz/Happy-Birthday](https://github.com/Munna-Scriptz/Happy-Birthday) 全面汉化并适配 GitHub Pages 子路径部署，已配置 GitHub Actions 自动构建上线。

## 如何修改她的名字、祝福语和照片

1. 直接打开 [`src/data/siteData.js`](./src/data/siteData.js)，点击右上角铅笔图标（Edit this file）。
2. 按文件中的中文注释修改：
   - `person`：她的名字、昵称、年龄、生日日期
   - `sender`：你的名字、落款签名
   - `littleLetter`：首页底部小信封内容
   - `bigLetter`：立体翻页大信封内容
   - `loveNotes`：可拖拽爱心便利贴列表
   - `memories` / `timeline` / `reasons` / `wishes`：手账页内容
3. 如需换上她的照片，把照片上传到 `src/assets/` 目录并命名为 `orihime.jpg`（或在 `siteData.js` 顶部修改 `import portrait from '../assets/你的照片.jpg'`）。
4. 点击 **Commit changes...** 提交后，GitHub Actions 会在约 1 分钟内自动重新构建并更新线上页面。
