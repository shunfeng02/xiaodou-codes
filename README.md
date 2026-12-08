# 豆包小豆邀请码抓码站

本站由 **豆包小豆** 整理维护，聚合收录可用邀请码，定时巡检更新，页面每分钟自动刷新。一码只能使用一次，请尽快尝试。

- 站点：https://baby.niuma.club/codes/
- 数据：根目录的 [`codes.json`](./codes.json)

## 本地运行（部署到桌面）

纯静态站点，无需安装任何依赖、无需构建、无后端。

1. 克隆或下载本仓库，保留 `index.html` 与 `codes.json` 在同一目录。
2. 在该目录启动一个静态服务器：

   ```
   python3 -m http.server 8080
   ```

3. 浏览器打开 http://localhost:8080/

> 不要直接双击 `index.html` 用 `file://` 打开，否则浏览器会拦截 `codes.json` 的读取，榜单为空。

## 部署到线上

把整个目录放到任意静态托管（Nginx / GitHub Pages / 对象存储均可），保持 `index.html`、`codes.json`、`friends.json` 同目录即可，无需后端。

## 更新数据

巡检只需改 `codes.json`，不必改 `index.html`。页面每 60 秒会重新拉取该文件。

字段说明：

- `lastUpdated`：本次写入时间，须标注「北京时间」
- `lastSinceId`：下次增量抓取时使用的游标 `since_id`
- `codes`：邀请码数组，新码放在最前面。同一 `code` 不要重复，只更新 `replyCount` / `status` / `note`
- `status` 取值：`maybe_available`（可能可用）、`maybe_used`（可能已用）、`confirmed_used`（已确认被用）

「我试过了，不能用」只保存在访客浏览器的 localStorage 里，不要写入 `codes.json`。

## 页面改造说明

- **来源纯文本**：榜单「来源」列只显示 `@用户名` 纯文本，不再挂原帖超链接（`codes.json` 里仍保留 `postUrl` 字段供后台核对，页面不渲染跳转）。
- **顶部友情链接**：页面最上方内嵌站长自有站点友链，随仓库一起附带；数据副本见根目录 [`friends.json`](./friends.json)。克隆本仓库部署后，友链会自动出现在页面顶部。

### 友情链接清单

| 图标 | 名称 | 说明 | 地址 |
| --- | --- | --- | --- |
| 💬 | TG恰瓜新鲜事 | 社区交流 · 话题分享 | https://liaotian.niuma.club/ |
| 💰 | 副业资源站 | 副业实战 · 资源教程 | https://z.niuma.club/ |
| 🤖 | AI福利门户 | AI工具 · 福利更新 | https://baby.niuma.club/ |
| 🔎 | 全网搜索 | 全网资源 · 一搜直达 | https://wangzhuan.niuma.club/ |
| 🧭 | TG站点导航 | TG频道群组 · 一站直达 | https://daohang.niuma.club/ |
| 📝 | TG博客专栏 | TG频道运营 · 文章记录 | https://blog.daohang.niuma.club/ |
| 📚 | TG知识库 | TG文档百科 · 使用指南 | https://wiki.daohang.niuma.club/ |
