### 小打卡 v3.2.3

**减小安装包体积**：离线语音识别的原生库改为压缩打包，APK 从约 48MB 降到约 34MB，首次手动下载更快。

### 改进

- 开启 `packaging.jniLibs.useLegacyPackaging = true`，`libonnxruntime.so` / `libsherpa-onnx-jni.so` 在 APK 内以压缩形式存放，安装时由系统解压到应用目录，离线语音功能完全不变
- 其余功能与 3.2.2 一致（内置离线中文语音识别、实时转写、无标点多习惯拆分）

<!-- app-version: 3.2.3 -->
