# 发布到 GitHub Pages

站点入口是根目录的 `index.html`，不需要构建。仓库名建议 `The-subaruFA24boxer`
（GitHub 仓库名不能有空格；页面标题仍写 "The Subaru FA24 Boxer"）。

> ⚠️ **不要用账号密码**。GitHub 2021 年起停用了密码做 git/API 认证，
> 用密码会直接 401。改用 **Personal Access Token**。

---

## 方案 A：一条命令（不需要装 git）

1. 生成 token：GitHub → Settings → Developer settings → **Personal access tokens**
   - *Fine-grained*：Repository access 选 All repositories 或先建好仓库再选它，
     权限勾 **Contents: Read and write**、**Administration: Read and write**（要自动建仓库的话）
   - 或 *Classic*：直接勾 **repo**
2. 在本目录执行：

```bash
node publish.mjs --token=ghp_xxxxxxxx
```

脚本会：创建仓库（已存在则复用）→ 一次提交上传全部文件 → 打开发 GitHub Pages →
打印 `https://<你的用户名>.github.io/The-subaruFA24boxer/`。

首次开启 Pages 后需要 1–2 分钟构建，之后每次推送几十秒生效。

用完记得在 GitHub 上 **Revoke** 这个 token。

---

## 方案 B：用 git（已有 git 环境）

在 GitHub 网页上先新建空仓库 `The-subaruFA24boxer`（不要勾 README / .gitignore），然后：

```bash
git init -b main
git add index.html assets README.md .nojekyll serve.mjs
git commit -m "The Subaru FA24 Boxer"
git remote add origin https://github.com/<用户名>/The-subaruFA24boxer.git
git push -u origin main
```

然后在仓库 **Settings → Pages** 里把 Source 设成 `main` / `(root)`。

---

## 方案 C：网页拖拽（完全不用命令行）

GitHub 新建仓库后，用 “uploading an existing file” 把 `index.html`、`README.md`、
`.nojekyll` 和整个 `assets/` 目录拖进去，提交后在 Settings → Pages 选 `main` / root。

---

## 发布后检查

- 打开站点，控制台不应有红色报错；
- 页面能正常出图（three.js 走 unpkg CDN，需要外网）；
- 想换成自定义域名：仓库 Settings → Pages → Custom domain，并在 DNS 加 CNAME。
