### 小打卡 v2.0.1

仓库结构调整：**源码与签名保持私有，发布产物迁移到公开仓库**，让网页版和 App 内自动更新重新可用。

### 变更

- 源码仓库 `SimpleStar666/xiao-daka` 改为私有（含 `signing-backup/` 签名备份）
- 新增公开的发布产物仓库 `SimpleStar666/xiao-daka-releases`：只存放构建好的网页版、APK、`version.json` 与更新说明，不含任何源码和密钥
- App 内更新检测、APK 下载链接、发布页默认指向 `SimpleStar666/xiao-daka-releases`
- 发布流水线调整：私有仓库校验 → 构建 Web 与正式签名 APK → 通过专用部署密钥（仅对发布仓库有写权限）推送产物 → 发布仓库自动创建 `v{version}` / `android-latest` Release 并部署 GitHub Pages
- 网页版新地址：<https://simplestar666.github.io/xiao-daka-releases/>
- 新 APK 下载地址：<https://github.com/SimpleStar666/xiao-daka-releases/releases/latest/download/xiao-daka.apk>

### 升级注意

- 已安装的 v2.0.0 APK 内写的是旧仓库地址，仓库转私有后无法自动检测到 v2.0.1，需要手动下载安装一次 v2.0.1（同一签名，可直接覆盖安装）；之后的版本即可自动检测更新
- Web 端地址变化，需访问新地址（旧地址已随私有化失效）

<!-- app-version: 2.0.1 -->
