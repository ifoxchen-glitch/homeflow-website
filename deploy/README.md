# 公网静态站发布

`homeflow.ai-products.site` 当前解析到 `124.223.183.172`。公网机上的 HomeFlow 网站由 Nginx 直接读取静态文件，不依赖 HomeFlow Docker 容器。

- Nginx 配置：`/etc/nginx/sites-available/homeflow`
- 活动目录：`/var/www/homeflow/current`
- 版本目录：`/var/www/homeflow/releases/<release>/site`
- 原子切换符号链接，保留旧版本用于回滚
- APK 安装包由 GitHub Release 提供，避免放入网站仓库历史

将 `dist/` 内的文件复制到新版本的 `site/` 目录，检查 `index.html`、`privacy.html`、`support.html` 和静态资源，再原子切换 `current`。本次发布不修改其他网站配置或 Docker Compose 项目。

验证入口：

- `/`
- `/privacy.html`
- `/support.html`
- `/assets/icon.png`
