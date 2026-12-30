# 智能电网技术在线考试（纯离线 Android 工程包）

本工程已将最新的单文件离线网页（核心正式卷第 1–100 题共 97 道客观题 + 完整客观题库 1,225 题，班级占位符 `如：2025级电自10班`）内置于 `app/src/main/assets/index.html`，**不申请任何联网权限**，安装后可完全断网运行。

## 应用配置
- **应用名称**：智能电网技术考试
- **包名**：`com.smartgrid.exam`
- **最低支持系统**：Android 6.0（API 23）及以上
- **目标版本**：Android 14（API 34）
- **离线特性**：无 `INTERNET` 权限、`blockNetworkLoads = true`、启用 `JavaScript` 与 `domStorageEnabled`（支持 `localStorage`）、防误触返回键二次确认、横竖屏切换不重置答题计时。

---

## 方式一：GitHub Actions 免费云端一键打包（无需本地安装 Android Studio）
1. 在 GitHub 上新建一个仓库（Public 或 Private 均可）。
2. 解压本压缩包，将**所有文件和隐藏目录 `.github/`** 上传至仓库根目录（或用 Git 推送到 `main` 分支）。
3. 进入仓库的 **Actions** 页面，选择 **Build Offline Android APK**（push 后会自动运行，也可点击 **Run workflow** 手动触发）。
4. 等待约 2–3 分钟编译完成后，在页面底部的 **Artifacts** 中下载 `SmartGridExam_Offline_APK.zip`，解压即可获得 `SmartGridExam_Offline.apk`。

## 方式二：Android Studio 本地直接 Build APK
1. 安装 Android Studio 并确保已下载 Android SDK Platform 34。
2. 打开 Android Studio，选择 **Open** 并选中本工程目录。
3. 等待 Gradle Sync 完成（首次需联网下载 Gradle 与 AppCompat 依赖）。
4. 点击顶部菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)**，完成后即可在 `app/build/outputs/apk/debug/app-debug.apk` 获取安装包。

## 注意事项
- 如需用于正式分发，可在 Android Studio 中使用 **Build → Generate Signed Bundle / APK** 配置自己的签名密钥（Release 签名）。
- 在部分安卓系统 WebView 中，直接下载 `blob:` 链接（CSV/TXT）可能受限；工程已做了友好提示处理，建议学生在手机端交卷后通过截图保存成绩单，或在电脑/手机浏览器打开 `index.html` 导出完整 CSV/TXT 成绩单。
