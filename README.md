# 灰盒工作台远程更新服务

此仓库为「灰盒工作台」提供公开的版本清单与公告数据，并包含独立管理页面。

## 公开数据地址

工作台客户端应通过 HTTPS 读取以下 JSON（不要读取管理后台页面）：

- 版本清单：`https://raw.githubusercontent.com/kllllllllll99/greybox-updates/main/version.json`
- 公告列表：`https://raw.githubusercontent.com/kllllllllll99/greybox-updates/main/announcements.json`

当前登记基线为 V9.11。下载渠道暂为空；正式发布新版本时再填写真实下载地址。

## 启用管理后台（GitHub Pages）

1. 打开仓库 Settings → Pages。
2. 在 Build and deployment 中选择 Deploy from a branch。
3. Branch 选择 `main`，目录选择 `/ (root)`，保存。
4. 等待 GitHub Pages 部署完成后，访问：
   `https://kllllllllll99.github.io/greybox-updates/admin/`

管理后台源文件位于 `admin/index.html`。

## 管理后台授权

在 GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens 创建令牌：

- Resource owner：`kllllllllll99`
- Repository access：Only select repositories → `greybox-updates`
- Repository permissions：Contents → Read and write
- 其他权限保持 No access
- 设置较短有效期

打开管理后台后手动输入令牌。页面不会将令牌写入仓库、URL、Cookie、localStorage 或 sessionStorage；刷新页面后需要重新输入。不要分享令牌或在截图中暴露令牌。若怀疑泄露，立即撤销。

## 数据文件

- `version.json`：产品标识、最新版本、最低兼容版本、更新日志、多个下载渠道。
- `announcements.json`：公告列表，支持公告类型、显示状态、正文和 HTTPS 外链。
- `admin/index.html`：独立管理页面。

## 安全与兼容约定

- 公告正文必须作为纯文本渲染，不得执行远程 HTML 或 JavaScript。
- 下载链接与公告外链只允许 HTTPS。
- 不在此仓库保存用户订单、个人数据、云同步凭据或任何访问令牌。
- 远程更新仅负责通知和引导下载；客户端不静默覆盖本地 HTML。
- 修改 JSON 结构前应考虑旧版客户端兼容性。
