# NEON SPRINT — 霓虹冲刺

一款使用原生 HTML、CSS 和 JavaScript 制作的街机赛车小游戏，无需安装依赖或构建步骤。

## 游玩

用任意静态网页服务器打开 `index.html` 即可。项目没有依赖安装或构建步骤。发布到 GitHub Pages 后，也可以通过网页直接游玩。

- **桌面端：** ← / → 或 A / D 转向，空格开始比赛。
- **手机端：** 点击画面左右区域，或使用屏幕上的转向按钮。
- **挑战：** 躲开车流，尽量跑远；超越车辆可获得额外分数，最高纪录保存在本机浏览器。

## 发布到 GitHub Pages

将此目录（包含隐藏的 `.github` 文件夹）上传到新建的 GitHub 仓库。推送到 `main` 或 `master` 分支后，仓库中的 `.github/workflows/pages.yml` 会自动发布静态网站。首次使用时，请在仓库 **Settings → Pages → Build and deployment** 里将来源设为 **GitHub Actions**。部署完成后即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。
