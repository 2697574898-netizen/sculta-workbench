# 网页部署说明（点网址即用）

本项目是纯静态站点，不需要后端、不需要构建，任选一种托管即可。

## 方式一：GitHub Pages（免费，推荐）

1. 在 GitHub 新建仓库（公开），把本项目文件推上去（见仓库根 README 的推送指引）。
2. 仓库 **Settings → Pages**。
3. **Build and deployment** 选 **Deploy from a branch**：
   - Branch 选 `main`（或 `master`），目录选 `/ (root)`，保存。
4. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/` 即可。

> 若用 GitHub Actions 自动部署，可加一个 workflow 把根目录发布到 Pages；本项目无需构建，直接发布静态文件。

## 方式二：Vercel / Netlify（免费）

- **Vercel**：Import Git 仓库 → Framework 选 `Other` → 输出目录填项目根目录 → Deploy。
- **Netlify**：拖拽项目文件夹到 Deploy，或连 Git 仓库；Build 命令留空，Publish 目录填根目录。

## 注意事项

- 站点必须跑在 `http(s)://` 下，`file://` 直接双击打开时 Service Worker / PWA 不生效（建模仍可用）。
- 旋转查看组件（model-viewer）从 CDN 加载，首次打开需联网；其余功能离线可用。
- 自定义域名：在 Pages / 托管平台设置里绑定 CNAME 即可。
