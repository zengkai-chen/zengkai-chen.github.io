# 毕设项目主页

主页入口为 `index.html`，是无需构建工具的静态站点。个人主页地址已经配置为：

`https://zengkai-chen.github.io/`

GitHub 仓库地址为：

`https://github.com/zengkai-chen/zengkai-chen.github.io`

## 上传主页文件

1. 打开 GitHub 仓库 `zengkai-chen/zengkai-chen.github.io`。
2. 进入 **代码（Code）** 页面。
3. 点击 **Add file → Upload files**。
4. 打开本地文件夹 `E:\毕设\project-homepage`。
5. 选中文档和文件夹后拖入上传框，包括：
   - `index.html`
   - `assets` 文件夹
   - `materials` 文件夹
   - `README.md`
   - `.nojekyll`（如系统隐藏了该文件，可不影响基本浏览）
6. 点击 **Commit changes** 提交到 `main` 分支。

注意：上传的是 `project-homepage` 文件夹“里面的内容”，不是再套一层 `project-homepage` 文件夹。

## 开启 GitHub Pages

1. 打开仓库 **Settings（设置） → Pages（页面）**。
2. 在 **Build and deployment** 中，将 **Source** 选择为 **Deploy from a branch**。
3. Branch 选择 `main`，目录选择 `/ (root)`。
4. 点击 **Save**。
5. 等待约 1—3 分钟，页面顶部会显示：

`Your site is live at https://zengkai-chen.github.io/`

## 本地预览

直接双击 `index.html`，或在 `project-homepage` 文件夹运行：

```powershell
python -m http.server 8000
```

然后打开 `http://localhost:8000/`。

## 后续更新

修改 `index.html`、样式或 `materials/` 中的文件后，在 GitHub 仓库上传新版本并提交，Pages 会自动重新发布。
