# 部署说明（GitHub Pages，免费）

这个目录里的 4 个文件就是给 TikTok 开发者后台填的三个网址 + OAuth 回调用。

## 1. 建仓库

1. 注册 GitHub 账号（如果还没有）
2. 新建仓库，名字必须是 `你的用户名.github.io`（例如 `zhangsan.github.io`），设为 **Public**
3. 把这个 `site/` 目录里的全部文件上传到仓库**根目录**（不要放到子文件夹）：
   - `index.html`
   - `privacy.html`
   - `terms.html`
   - `callback.html`

## 2. 开启 Pages

仓库 → Settings → Pages → Source 选 **Deploy from a branch** → Branch 选 `main`、目录 `/ (root)` → Save。

等 1–2 分钟，打开 `https://你的用户名.github.io/` 能访问就成功了。

## 3. 回填 TikTok 后台的字段

| 字段 | 填什么 |
|---|---|
| 服务条款网址 | `https://你的用户名.github.io/terms.html` |
| 隐私政策网址 | `https://你的用户名.github.io/privacy.html` |
| 网页/桌面网址 | `https://你的用户名.github.io/` |
| Redirect URI | `https://你的用户名.github.io/callback.html` |

## 4. 域名验证（URL properties）

TikTok 会要求验证 `你的用户名.github.io` 这个域名：

1. 在 Portal 的 URL properties / 验证页面下载签名文件（形如 `tiktokXXXXXX.txt`）
2. 把该文件上传到仓库**根目录**并提交
3. 确认能打开 `https://你的用户名.github.io/tiktokXXXXXX.txt`，再回 Portal 点验证

## 5. 注意

- 页面里的 `your-email@example.com` 要换成你自己的邮箱（`index.html`、`privacy.html`、`terms.html` 各一处）
- 这些链接审核时会打开检查，之后也不要删
- GitHub Pages 在国内访问可能不稳定，但 TikTok 的审核服务器在海外，不影响
- 站台只勾「网络」或「桌面」即可；不要勾 Android/iOS，否则会要求填包名、商店链接
