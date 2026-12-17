# HomeFlow Website

HomeFlow 的统一静态网站，包含产品宣传首页、隐私政策和技术支持页面。网站运行在静态托管平台，不需要自建应用服务器。

- 公开域名：`https://homeflow.ai-products.site`
- 静态站点文件：`dist/`
- 托管配置：`.openai/hosting.json`
- Android 测试包：通过 GitHub Release 提供下载，版本 `2.7.9-111`

首页位于 `dist/index.html`。隐私政策和技术支持分别位于 `dist/privacy.html` 与 `dist/support.html`。

## Android 测试包

安装包作为 GitHub Release 附件保存，以免将 84 MB 的二进制文件放进 Git 历史或静态站点构建包。

文件名：`HomeFlow-2.7.9-111.apk`  
SHA-256：`3b84b24c81ccfc0eed1c4885db3b923b7efb3bc71e1fe346c2b027decd78295f`
