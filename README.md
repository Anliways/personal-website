# personal-website

Anliways 的个人网站：项目橱窗、技术博客与独立工具（布谷鸟写作、编码叶编辑器）。

纯静态站点（原生 HTML / CSS / JavaScript，无构建步骤），托管在 Vercel。

## 项目结构

```
├── index.html        # 页面骨架
├── projects.json     # 「项目橱窗」数据
├── posts.json        # 博客文章列表
├── posts/            # 文章 Markdown 正文
├── codeleaf/         # 「编码叶」编辑器独立应用
├── cuckoo/           # 「布谷鸟」写作工具
├── admin/            # 后台管理页面
├── api/              # 接口
├── assets/           # 静态资源
├── scripts/          # 辅助脚本
├── site-config.json  # 站点配置
└── vercel.json       # Vercel 部署配置
```

## 本地预览

站点通过 `fetch` 加载 JSON 和 Markdown，需通过 HTTP 服务预览（直接双击打开会因 CORS 失效）。仓库自带本地开发脚本：

```bash
node local-dev.js
```

或用任意静态服务器打开根目录。

## License

[MIT](LICENSE)
