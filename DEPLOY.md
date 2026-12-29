# 发布到 GitHub Pages

本目录已经是可直接发布的静态站点根目录。

## 创建仓库

在 GitHub 账号 `xukai-ye` 下新建一个空仓库，例如

`annual-photo-card-2026`

不要勾选自动添加 README、`.gitignore` 或许可证，避免和本目录的文件冲突。

## 推送文件

在本目录执行

```bash
git init -b main
git add .
git commit -m "Add editable 2026 photo card"
git remote add origin git@github.com:xukai-ye/annual-photo-card-2026.git
git push -u origin main
```

## 开启 Pages

进入仓库的 Settings、Pages，选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存后等待 GitHub Actions 完成。

预期地址为

`https://xukai-ye.github.io/annual-photo-card-2026/`

GitHub Pages 如果使用公开仓库，仓库内的 108 张预置照片和页面都会公开可访问。页面里的上传候选、拖拽或点选交换、保存、JSON 导入和导出都在访问者自己的浏览器中完成。
