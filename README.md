# Grand Luxury Tree v17.6.5 · 交互式 3D 圣诞树

单文件网页应用：基于 Three.js 的 3D 圣诞树，支持手势识别、照片装饰、自定义祝福文字与背景音乐，桌面端和手机浏览器自适应。

## 在线访问

部署到 GitHub Pages 后访问：

```
https://shasha378.github.io/christmas-tree-v17.6/
```

> 摄像头手势功能要求 `https://` 或 `localhost` 安全上下文，直接双击 HTML 用 `file://` 打开时摄像头可能被浏览器禁用。

## 本地运行

在本目录启动任意静态服务器：

```bash
python -m http.server 8123
```

然后浏览器打开 <http://127.0.0.1:8123/index.html>。

## 操作说明

- **手势**（需授权摄像头，光线充足、手距镜头约 20–30cm）：张开手掌散开 / 握拳聚合 / 捏合抓取照片。
- **键盘**：`空格` 聚合，`Z` 散开，`X` 抓照片，方向键旋转。
- **手机**：单指拖动旋转，双指捏合缩放，底部工具条切换聚合 / 散开 / 抓图 / 镜头 / 设置。
- 可在设置面板自定义祝福文字、字体、粒子密度、雪花、照片与背景音乐。

## 隐私说明

照片、音乐与文字配置仅通过浏览器本地存储（IndexedDB / localStorage）保存在你的设备上，不会上传到任何服务器。页面运行依赖以下公共 CDN：

- `cdn.jsdelivr.net`：Three.js、MediaPipe Tasks Vision
- `storage.googleapis.com`：MediaPipe 手势识别模型
- `fonts.googleapis.com`：字体

## 来源与致谢

本仓库为部署备份，代码来自原作者公开仓库：

- <https://github.com/Hwescon/christmas-tree-v17.6>
- 原始飞书文档：《12.13号圣诞树代码🎄V17.6版本》

代码版权归原作者所有；如原作者认为不妥，可联系删除。
