# personal-website

Anliways 的个人网站（anliways.com）：项目橱窗、技术博客与独立工具（布谷鸟写作、编码叶编辑器）。

纯静态站点（原生 HTML / CSS / JavaScript，无构建步骤），托管在 Vercel。

## 项目结构

```
├── index.html        # 页面骨架（样式与脚本内联）
├── projects.json     # 「项目橱窗」数据（与代码解耦，改这里即可）
├── posts.json        # 博客文章列表
├── posts/            # 文章 Markdown 正文（文件名 = 文章 id）
├── codeleaf/         # 「编码叶」编辑器独立应用（访问 /codeleaf/）
├── cuckoo/           # 「布谷鸟」工作台独立应用（访问 /cuckoo/）
├── admin/            # 管理后台页面（访问 /admin/）
├── api/              # 后台服务端接口
├── assets/           # 静态资源（背景图、头像等）
├── scripts/          # validate-posts.js（内容校验）/ generate-rss.js（RSS 生成）
├── site-config.json  # 站点配置（主页背景、头像）
└── vercel.json       # Vercel 部署配置
```

## 日常维护

### 新增一篇博客文章

1. 在 `posts/` 目录新建 `文章id.md`（文件名即 id，建议英文短横线命名）；
2. 在 `posts.json` 数组中追加一条记录，`id` 与文件名一致：

```json
{ "id": "my-new-post", "title": "文章标题", "date": "2026-11-06", "author": "Anliways", "excerpt": "一行摘要" }
```

3. 提交前运行 `node scripts/validate-posts.js` 自检；push 后 GitHub Actions 也会自动校验，并重新生成 `rss.xml` 回写仓库（如有变化）。

### 修改「项目橱窗」

编辑 `projects.json`：每个项目包含中英文标题/描述/图标和 `subItems` 子项列表，改数据即可，无需动页面代码。

### 自定义主页背景

编辑根目录 `site-config.json` 的 `homeBackground`：

```json
{
  "homeBackground": {
    "image": "assets/bg.webp",
    "overlay": 0.45,
    "blur": 0
  }
}
```

- `image`：背景图片路径（当前为 `assets/bg.webp`，换图改这里）；
- `overlay`：暗色遮罩强度，0–1，越大越暗；
- `blur`：背景模糊半径（px）。

头像在同一文件的 `profile.avatar` 字段配置。

### 本地预览

站点通过 `fetch` 加载 JSON 和 Markdown，需通过 HTTP 服务预览（直接双击打开会因 CORS 失效）。仓库自带本地开发脚本：

```bash
node local-dev.js
```

或用任意静态服务器打开根目录。

## RSS 订阅

订阅地址：`https://www.anliways.com/rss.xml`。`rss.xml` 由 `scripts/generate-rss.js` 根据 `posts.json` 自动生成，无需手动维护：每次 push 到 main，GitHub Actions 会先校验内容、再重新生成并回写。

## 部署

- 托管平台：**Vercel**（连接本仓库，push 到 main 自动部署）；
- 域名：`anliways.com` / `www.anliways.com`；
- 无构建步骤：仓库根目录即部署目录。

## 管理后台

访问 `/admin/` 可在线维护项目、博客与站点设置，服务端接口在 `api/`，账户数据存于 `admin-data/`。后台所需的 GitHub 令牌等密钥只配置在 Vercel 环境变量中，不进仓库。

## License

[MIT](LICENSE)
