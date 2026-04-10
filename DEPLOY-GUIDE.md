# 部署 Port Killer 隐私政策到 GitHub Pages

## 准备工作已完成 ✅

本地仓库已准备好，包含：
- `index.html` - 隐私政策页面
- `README.md` - 项目说明
- Git 提交已完成

仓库位置：`/Users/jiangge/Documents/PortKiller-Privacy-Policy/`

---

## 步骤 1：在 GitHub 创建仓库

### 方法 A：通过浏览器创建

1. 访问：https://github.com/new
2. 填写仓库信息：
   - **仓库名**：`PortKiller-Privacy-Policy`
   - **描述**：Port Killer App Privacy Policy
   - **可见性**：✅ Public（必须 Public 才能使用免费 GitHub Pages）
   - **初始化选项**：全部留空
3. 点击 **Create repository**

---

## 步骤 2：推送本地代码到 GitHub

运行以下命令（将 `YOUR_USERNAME` 替换为您的 GitHub 用户名）：

```bash
cd /Users/jiangge/Documents/PortKiller-Privacy-Policy

# 添加远程仓库（替换 YOUR_USERNAME）
git remote add origin https://github.com/YOUR_USERNAME/PortKiller-Privacy-Policy.git

# 推送代码
git branch -M main
git push -u origin main
```

---

## 步骤 3：启用 GitHub Pages

### 通过浏览器启用：

1. 访问您的仓库：`https://github.com/YOUR_USERNAME/PortKiller-Privacy-Policy`
2. 点击 **Settings**（设置）标签页
3. 在左侧菜单找到 **Pages**
4. 配置如下：
   - **Source**：Deploy from a branch
   - **Branch**：`main` / `root`
   - 点击 **Save**

5. 等待 1-2 分钟，页面会显示您的 GitHub Pages 地址：
   ```
   https://YOUR_USERNAME.github.io/PortKiller-Privacy-Policy/
   ```

---

## 步骤 4：验证部署

访问您的隐私政策 URL：
```
https://YOUR_USERNAME.github.io/PortKiller-Privacy-Policy/
```

如果看到 Port Killer 隐私政策页面，说明部署成功！✅

---

## 完成！

您的 App Store 隐私政策 URL 就是：
```
https://YOUR_USERNAME.github.io/PortKiller-Privacy-Policy/
```

将此 URL 用于 App Store 提交。

---

## 快速命令（复制粘贴）

```bash
# 1. 进入目录
cd /Users/jiangge/Documents/PortKiller-Privacy-Policy

# 2. 添加远程仓库（将 YOUR_USERNAME 替换为您的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/PortKiller-Privacy-Policy.git

# 3. 推送代码
git branch -M main
git push -u origin main
```

---

## 如果遇到问题

### 问题 1：认证失败
安装 GitHub CLI 或使用 Personal Access Token

### 问题 2：页面 404
等待 2-3 分钟让 GitHub 部署完成

### 问题 3：需要更新页面
修改 `index.html` 后：
```bash
git add .
git commit -m "Update privacy policy"
git push
```
GitHub Pages 会自动重新部署。
