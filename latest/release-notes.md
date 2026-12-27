### 小打卡 v3.2.4

**更新下载优先走加速镜像**：离线语音版 APK 约 32MB，调整多线路顺序让应用内更新更快。

### 改进

- `buildApkMirrorUrls` 线路顺序调整为：`gh-proxy.com` 加速镜像 → GitHub Pages 版本专属文件 → Pages 固定文件 → `ghproxy.net` 镜像 → jsDelivr → GitHub Release 原地址
- 原顺序先走 Pages（实测约 27KB/s），大体积 APK 下载很慢；现在优先尝试更快的镜像，连接失败/超时会自动切到 Pages 等后续线路，下载完成仍校验包名、版本号与 APK 签名
- 同步更新多线路单元测试与文档说明

<!-- app-version: 3.2.4 -->
