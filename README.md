# Grand Luxury Tree v17.6.5（圣诞树单文件版）

手势控制的 3D 粒子圣诞树，单文件 HTML（Three.js + MediaPipe）。

- 仓库内 `index.html` 就是完整应用，直接由 GitHub Pages 发布。
- 线上地址：https://78hui91.github.io/christmas-tree-v17.6/

## 使用

1. 用浏览器打开线上地址（或本地起静态服务：`python3 -m http.server 8123`）。
2. 允许摄像头权限，才能用手势控制（手掌张开=散开、握拳=聚合、捏合=抓照片）。
3. 键盘：空格聚合 / Z 散开 / X 抓图 / 方向键旋转；鼠标可拖标题、用滑块调密度与雪花。
4. 手机端可单指拖动旋转、双指捏合缩放，底部有「聚合 / 散开 / 抓图 / 镜头 / 设置」工具条。

## 说明

- 代码来自原作者仓库 https://github.com/Hwescon/christmas-tree-v17.6 （原始文档：飞书《12.13号圣诞树代码🎄V17.6版本》），本仓库仅做部署。
- 依赖外网 CDN（three.js、MediaPipe 模型、Google Fonts），网络差会停在 SYSTEM INITIALIZING。
- 必须走 http/https，`file://` 打不开摄像头。
