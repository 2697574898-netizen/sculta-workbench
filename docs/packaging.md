# 安装包打包说明（准备稿）

> 可行性结论先看这里：
> - **APK（安卓）**：可以做，需要装 Android 打包环境后构建。
> - **IPA（苹果）**：本机做不了。苹果封闭生态，没有付费开发者证书、不上架 App Store，
>   就签不出能安装的 ipa；这不是装环境能解决的，直接放弃。
> - 网页版（GitHub Pages）点开即用，安卓苹果都能开，零安装，是默认分发方式。

## 未来打 APK 需要的环境清单

从零开始需要（今天先不装，备料用）：

1. **JDK 17**（Android 构建要求）——本机当前无 Java。
2. **Android SDK 命令行工具**（cmdline-tools）+ 平台 `platforms;android-34` + `build-tools`。
3. **Gradle** 构建（或用 Capacitor 内置，省去单独装）。
4. 不需要安卓模拟器（模拟器吃内存，纯打包用不到）。

磁盘约需 3–5GB；纯命令行构建不开模拟器，8GB 内存可完成。

## 推荐壳方案：Capacitor

把静态网页包成安卓应用，配置最轻：

```bash
mkdir apk-build && cd apk-build
npm init -y
npm i @capacitor/core
npm i -D @capacitor/cli
npx cap init "Sculta工作台" com.example.scultawb --web-dir=www

# 把静态文件放进 www/（index.html / manifest / sw.js / icons）
mkdir www && cp ../index.html www/ && cp ../manifest.webmanifest www/ && cp ../sw.js www/

npm i @capacitor/android
npx cap add android
npx cap sync
npx cap open android   # 或命令行 gradle 构建 apk
```

构建出的 apk 在 `android/app/build/outputs/apk/`，放到 GitHub Releases 供下载。

## 环境用完可清理

- 删 JDK、Android SDK 目录即可，不影响网页版和仓库。
- `apk-build/`、`www/`、`android/` 都不进 git（已在 .gitignore 预留）。

## 分发

- 网页版：GitHub Pages，点开即用。
- APK：放 GitHub Releases，安卓用户下载后允许「未知来源」安装。
- IPA：不做。

## 来源与协议

引擎来自 [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)（GPL-3.0-or-later），
本项目为前端封装，非原创引擎；整体 GPL-3.0 开源。
