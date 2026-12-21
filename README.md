# 定子铁芯产品成本与报价计算器（PC 网页 + Android APK）

- **电脑端**：直接双击 `定子铁芯单价计算器.html` 即可离线使用。
- **手机端（APK）**：通过本仓库 `.github/workflows/build-apk.yml` 自动打包生成 Android APK。

## 获取 APK 步骤

1. 将整个文件夹上传到 GitHub 仓库（确保包含 `.github/workflows/build-apk.yml`）。
2. 在 GitHub 仓库页面点击顶部的 **Actions** 选项卡。
3. 等待 **Build Android APK** 运行完成（变绿约需 1~2 分钟；若未自动触发，可点击左侧 **Build Android APK** -> 右侧 **Run workflow**）。
4. 点进该次构建记录，在底部 **Artifacts** 区域下载 `定子铁芯单价计算器-APK` 压缩包，解压后得到 `定子铁芯单价计算器.apk`。
5. 通过 USB 传到安卓手机，点击安装即可离线使用。
