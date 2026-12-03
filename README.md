# christmas-tree

两棵纯前端的圣诞树，都部署在 GitHub Pages 上：

- **`index.html`**（首页）：手势交互版 —— 4.2 万颗粒子组成的锥形树，摄像头识别张手/握拳，张手星光散开、握拳聚成树，左右移动手指还能带树旋转
- **`classic.html`**：Canvas 版 —— 单文件零依赖，锥形树 + 灯串 + 挂球 + 飘雪 + 树顶星芒，点击夜空放烟花

访问地址：

- 手势版：https://wyx520www.github.io/christmas-tree-v17.6/
- Canvas 版：https://wyx520www.github.io/christmas-tree-v17.6/classic.html

## 手势版怎么玩

1. 点右下角「开启手势」，允许摄像头（需要 HTTPS 或 localhost，GitHub Pages 满足）
2. 首次会下载约 7.6MB 的手势模型，状态提示会显示“正在加载手势模型”
3. **张手** → 粒子向四周散开成星空；**握拳** → 粒子收回聚成树；**手左右移动** → 树跟着转

不授权摄像头也能用：拖动旋转、滚轮缩放、点击放烟花、空格键切换散开/聚合。

## 音乐

- 默认点「音乐」播放内置的《铃儿响叮当》（公有领域，WebAudio 实时合成，无音频文件）
- 想换成自己的歌：点「换歌」选本地音频文件（mp3 / m4a / wav 都行），浏览器只在本地读取并循环播放，**文件不会上传到 GitHub，也不会进仓库**。换成自己的歌之后，「音乐」按钮变成播放 / 暂停
- 页面不内置任何版权歌曲；商用或公开传播时请自行确认音乐授权

技术栈：Three.js（粒子 + 自定义着色器）、MediaPipe Tasks Vision `HandLandmarker`（21 个手部关键点）。

## Canvas 版（classic.html）

- 单文件、零依赖、零构建，双击即可打开
- 拖动旋转、点击夜空放烟花、右下角播放《铃儿响叮当》（WebAudio 实时合成）

## 部署方式

仓库 Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` + `/ (root)`。
推送到 `main` 后 1～2 分钟自动发布。

## 自定义

- 文案：改 HTML 里 `.head h1` 的文字
- 配色：手势版改 `GREEN_DARK / GREEN_MID / GREEN_LIGHT`、`pushParticle` 的色值；Canvas 版改 `BULB_COLORS`
- 粒子数量：手势版改 `const BODY = 42000`
- 手势灵敏度：手势版改 `spreadTarget` 计算里的 `1.05 / 0.62` 两个阈值
