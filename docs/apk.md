# APK 打包方案（安卓安装包）

> 本机当前没有 Android SDK / Gradle 构建环境，无法直接产出 apk。
> 以下是拿到安装包的完整路径，按自己环境执行即可。

## 最轻方案：不打包，用 PWA

网页部署后，安卓用户用 Chrome 打开网址 → 菜单「添加到主屏幕」，
得到带图标的入口，体验接近 app。**这是零维护的推荐做法。**

## 想要独立 APK：Capacitor 套壳

把静态网页包一层 WebView 打成 apk。

### 前置

- 安装 [Node.js](https://nodejs.org)、Android Studio（含 SDK + 模拟器）。
- 配置好 `ANDROID_HOME` 环境变量。

### 步骤

```bash
# 1. 新建打包目录
mkdir sculta-apk && cd sculta-apk
npm init -y

# 2. 安装 Capacitor
npm i @capacitor/core
npm i -D @capacitor/cli

# 3. 初始化（appId 用反向域名，如 com.example.scul tawb）
npx cap init "Sculta工作台" com.example.scultawb --web-dir=www

# 4. 把静态文件放进 www/（index.html / manifest / sw.js / icons）
mkdir www
cp /你的项目路径/index.html www/
cp /你的项目路径/manifest.webmanifest www/
cp /你的项目路径/sw.js www/

# 5. 加安卓平台
npm i @capacitor/android
npx cap add android

# 6. 同步并打开 Android Studio
npx cap sync
npx cap open android
```

在 Android Studio 里：**Build → Build APK(s)**，生成的 apk 在
`android/app/build/outputs/apk/`。

### 分发

- 把 apk 放到 GitHub Releases，用户下载后允许「未知来源」安装。
- 正式上架才需要签名密钥；自己分发/内测可先用 debug apk。

## iPhone 说明

不上架 App Store 时，IPA 侧载门槛高（需自签证书 / AltStore / TestFlight 名额），
不建议做。iPhone 用户直接用 PWA 网页入口即可。
