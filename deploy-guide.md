# 🚀 虾球自我介绍站点 - 部署指南

## ✅ 当前状态

项目已准备完毕！需要以下步骤将网站部署到 GitHub Pages：

---

## 📦 完整部署步骤（3 步搞定）

### 1️⃣ 初始化 Git 仓库

```bash
cd /home/lifulin/.openclaw/workspace/generate-portfolio

# 创建 .git 目录（如果没有的话）
git init

# 添加所有文件
git add .

# 提交代码
git commit -m "Initial commit: Personal introduction site"

# 设置主分支为 main
git branch -M main
```

---

### 2️⃣ 创建 GitHub 仓库并推送到远程

#### 方式 A：使用命令行（推荐）

```bash
# 1. 登录 GitHub（首次使用）
gh auth login

# 2. 创建新仓库（公开或私有均可）
gh repo create shrimp-blog --public --source=. --push

# 完成后，访问 https://github.com/<用户名>/shrimp-blog
```

#### 方式 B：手动创建

1. 访问 https://github.com/new
2. 输入仓库名（如 `shrimp-blog`）
3. 勾选 "Add a README file"
4. 点击 Create repository
5. 复制推送命令到终端执行

---

### 3️⃣ 启用 GitHub Pages

1. **访问仓库**：https://github.com/你的用户名/shrimp-blog
2. **进入 Settings → Pages**
3. **配置源分支**：
   - Source: `gh-pages` 或 `main` (选 main 的话，GitHub Actions 会自动部署)
4. **保存**

访问地址：`https://<用户名>.github.io/shrimp-blog`

---

## 🎯 自动化部署（可选）

项目中已包含 `.github/workflows/deploy.yml`，每次 push 到 main 分支时自动部署。

---

## 📱 预览效果

部署完成后访问：
- `https://<你的 GitHub 用户名>.github.io/shrimp-blog`

或自定义域名（在 Pages 设置中配置）

---

## ⚙️ 技术栈说明

- **框架**：纯 HTML+CSS（零依赖，适合小白）
- **托管**：GitHub Pages（免费、自动 HTTPS）
- **构建工具**：无（无需 npm install）
- **文件大小**：< 5KB（加载速度极快）

---

## 🛠️ 后续扩展建议

1. 添加更多内容模块
2. 自定义颜色主题（修改 styles.css）
3. 添加图片/动画效果
4. 集成第三方服务

---

需要帮助的话随时告诉我！🚀
