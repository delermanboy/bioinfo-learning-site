# 上传 GitHub 指南

## 步骤 1: 在 GitHub 创建仓库

1. 打开 https://github.com/new
2. 仓库名称建议: `bioinfo-learning-site`
3. 选择 **Public**（公开）或 **Private**（私有）
4. **不要勾选** "Initialize this repository with a README"
5. 点击 **Create repository**

创建后会看到类似这样的命令：

```bash
git remote add origin https://github.com/YOUR_USERNAME/bioinfo-learning-site.git
git branch -M main
git push -u origin main
```

## 步骤 2: 设置 remote 并推送

在本地仓库目录下运行（替换 YOUR_USERNAME 为你的 GitHub 用户名）：

```bash
cd /workspace/bioinfo-learning-site
git remote add origin https://github.com/YOUR_USERNAME/bioinfo-learning-site.git
git branch -M main
git push -u origin main
```

### 认证方式

- **HTTPS**: 推送时会要求输入 GitHub 用户名 + Personal Access Token（不是密码）
  - 去 https://github.com/settings/tokens 创建 Token，勾选 `repo` 权限
- **SSH**（推荐）: 需要配置 SSH 密钥
  - https://docs.github.com/cn/authentication/connecting-to-github-with-ssh

## 步骤 3: 启用 GitHub Pages（可选）

让网站可以直接在线访问：

1. 打开仓库页面 → Settings → Pages
2. Source 选择 **Deploy from a branch**
3. Branch 选择 `main`，文件夹选 `/ (root)`
4. 点击 Save
5. 等待几分钟后，访问 `https://YOUR_USERNAME.github.io/bioinfo-learning-site/bioinfo-learning-site.html`

## 文件说明

| 文件 | 说明 |
|------|------|
| `bioinfo-learning-site.html` | 主页面（单文件，包含所有 CSS/JS） |
| `_shared/fonts/` | 字体文件（Work Sans 等） |
| `_shared/js/` | JS 库（ECharts, Mermaid） |

> 注意：字体文件和 JS 库较大，首次推送可能需要一点时间。
