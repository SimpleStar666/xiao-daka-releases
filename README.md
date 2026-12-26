# 小打卡 · 发布产物

这个仓库只存放「小打卡」的构建产物，**源代码和签名密钥都保存在私有仓库**，这里不包含任何源码或密钥。

- 🌐 网页版（PWA）：<https://simplestar666.github.io/xiao-daka-releases/>
- 📱 最新 Android 安装包：<https://github.com/SimpleStar666/xiao-daka-releases/releases/latest/download/xiao-daka.apk>
- 📦 所有版本：<https://github.com/SimpleStar666/xiao-daka-releases/releases>

## 目录说明

| 路径 | 内容 |
| --- | --- |
| `latest/dist/` | 网页版构建产物（由 workflow 部署到 `gh-pages` 分支） |
| `latest/xiao-daka.apk` | Android 正式签名安装包 |
| `latest/version.json` | 当前版本号与构建时间（网页端与 App 更新检测使用） |
| `latest/release-notes.md` | 当前版本的更新说明 |
| `.github/workflows/publish.yml` | 收到产物后自动发布 Release 并部署 GitHub Pages |

本仓库内容由私有源码仓库的 Release 流水线自动更新，请勿手动修改。