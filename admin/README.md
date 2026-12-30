# 灰盒工作台公告管理后台

此目录用于放置独立的静态管理页面。管理页面将通过 GitHub Fine-grained Personal Access Token 写入本仓库的 `version.json` 与 `announcements.json`。

安全约束：
- Token 由管理员在页面运行时手动输入，仅保存在当前页面内存中；不写入仓库、URL、Cookie、localStorage 或 sessionStorage。
- Token 只授予本仓库的 Contents: Read and write 权限，并设置有效期。
- 不加载第三方脚本、统计代码或外部资源。
- 公告内容作为纯文本展示；下载链接仅允许 HTTPS。

GitHub Pages 启用后，管理页面地址为仓库 Pages 站点下的 `/admin/`。
