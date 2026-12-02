# christmas-tree-v17.6

一棵纯 HTML 单文件圣诞树：Canvas 绘制的 3D 旋转锥形树、缠绕灯串、闪烁挂球、飘雪、树顶星芒，点击夜空放烟花，拖动可旋转，右下角可播放《铃儿响叮当》（WebAudio 实时合成，无外部音频文件）。

- 单文件、零依赖、零构建，双击 `index.html` 即可打开
- 已适配手机竖屏与桌面宽屏

## 部署成 GitHub Pages（任选一种）

### 方式一：网页操作（无需装 Git）

1. 登录 GitHub，点右上角 **+ → New repository**
2. 仓库名填 `christmas-tree-v17.6`，选 **Public**，创建
3. 进入仓库，点 **Add file → Upload files**，把本目录的 `index.html` 拖进去，提交（Commit changes）
4. 打开 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main` + `/ (root)`，保存
5. 等 1～2 分钟，页面会显示访问地址：`https://<你的用户名>.github.io/christmas-tree-v17.6/`

### 方式二：命令行

```bash
cd christmas-tree-v17.6
git init
git add index.html
git commit -m "feat: christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

推送后同样到 **Settings → Pages** 选择 `main` 分支根目录即可。

## 自定义

- 文案：改 `index.html` 里 `.head h1` 的文字
- 配色：改 `BULB_COLORS`、`ornaments` 的色值数组
- 树高/宽：改 `resize()` 里的 `treeH`、`Rmax`
- 节奏：改 `TEMPO`（默认 150）
