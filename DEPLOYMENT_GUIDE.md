# 部署指南 - GitHub + Netlify

## 第一步：上传到 GitHub

### 1. 在 GitHub 创建新仓库

1. 访问 https://github.com
2. 点击右上角的 "+" 号，选择 "New repository"
3. 填写仓库信息：
   - Repository name: `lunch-box` (或你喜欢的名字)
   - Description: `一个帮助决定午餐的可爱应用`
   - 选择 Public（公开）
   - **不要**勾选 "Add a README file"（我们已经有了）
4. 点击 "Create repository"

### 2. 连接本地仓库到 GitHub

在终端执行以下命令（替换 YOUR_USERNAME 为你的 GitHub 用户名）：

```bash
git remote add origin https://github.com/YOUR_USERNAME/lunch-box.git
git branch -M main
git push -u origin main
```

如果提示需要登录，按照提示操作即可。

---

## 第二步：部署到 Netlify

### 方法 1: 通过 GitHub 连接（推荐）

1. 访问 https://www.netlify.com
2. 点击 "Sign up" 注册账号（可以用 GitHub 账号直接登录）
3. 登录后，点击 "Add new site" → "Import an existing project"
4. 选择 "Deploy with GitHub"
5. 授权 Netlify 访问你的 GitHub 账号
6. 选择你刚创建的 `lunch-box` 仓库
7. 配置构建设置：
   - Build command: 留空（纯静态网站不需要）
   - Publish directory: 留空或填 `.`（当前目录）
8. 点击 "Deploy site"

### 方法 2: 手动上传（更简单）

1. 访问 https://app.netlify.com/drop
2. 直接把 `index.html` 文件拖拽到页面上
3. 等待上传完成

---

## 第三步：获取网址

部署完成后，Netlify 会自动生成一个网址，格式类似：
```
https://random-name-123456.netlify.app
```

你可以：
1. 点击 "Site settings" → "Change site name" 来自定义域名前缀
2. 或者绑定自己的域名

---

## 第四步：更新代码

以后如果要更新代码：

### 如果用 GitHub 连接：
```bash
git add .
git commit -m "更新说明"
git push
```
Netlify 会自动重新部署。

### 如果用手动上传：
重新拖拽文件到 Netlify Drop 页面即可。

---

## 注意事项

⚠️ **高德地图 API 密钥**：
- 当前代码中的 API 密钥是公开的
- 建议在高德开放平台设置 IP 白名单或域名白名单
- 或者使用环境变量来保护密钥

## 完成！🎉

现在你的应用已经可以通过网址访问了！分享给朋友们吧！
