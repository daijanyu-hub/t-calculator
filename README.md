# 做T计算器 — GitHub Actions 云端自动打包 APK

## 3 步拿到纯净 APK（无需安装 Android Studio）

1. **放入网页文件**
   - 解压本压缩包。
   - 把刚才生成的 `t-calculator.html` 放进 `www/` 文件夹，重命名为 `index.html`（覆盖里面的占位文件）。
2. **上传到 GitHub**
   - 打开 [GitHub](https://github.com/new) 新建一个仓库（公开或私有均可）。
   - 把解压后的所有文件（注意包含隐藏文件夹 `.github`）上传/推送到该仓库。
3. **下载 APK 安装**
   - 进入仓库顶部的 **Actions** 页面，等待约 2~3 分钟编译完成（出现绿色对勾）。
   - 点进该次构建记录，在页面最下方的 **Artifacts** 区域点击 **`t-calculator-apk`** 即可下载 `app-debug.apk`，传到小米手机直接安装。

## 后续更新网页
以后修改了券商费率或功能，只需把新的 `index.html` 覆盖上传到 `www/index.html`，GitHub 会自动重新编译出新版 APK。
