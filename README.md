# AtomCode Site

> AtomCode 官方网站 · 完全静态 · 零构建 · 单文件页面集合
>
> Open-source website for [AtomCode](https://atomgit.com/atomgit_atomcode/atomcode) — the terminal AI coding agent. Fully static, no build step.

[![License](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![No Build](https://img.shields.io/badge/build-none-success)](#)
[![Vanilla](https://img.shields.io/badge/vanilla-HTML%20%2F%20CSS%20%2F%20JS-orange)](#)

四个独立但风格统一的页面，共享同一套设计与交互体系（cursor aurora · 字符 scramble · 磁性按钮 · 顶部进度条 · 点击 ripple · 暗/亮主题 · 中英 i18n）。所有 CSS / JS / SVG 内联，**无外部依赖**，可直接发布到 GitHub Pages、Vercel、Netlify 等任意静态托管。

---

## 页面一览

| 文件 | 路径 | 内容 |
|---|---|---|
| **`index.html`** | `/` | **AtomCode 主页** — 产品落地页 · Hero · 终端 demo · 6 张能力卡 · 对比表 · 安装区 |
| **`docs.html`** | `/docs.html` | **AtomCode 文档** — 安装 · 配置 · 工具 · 斜杠命令 · MCP · 权限模型 · 架构 · FAQ |
| **`serverless-api.html`** | `/serverless-api.html` | **CodingPlan** — 昇腾算力订阅制 · 三档套餐 · 12 个模型 · 接入示例 |
| **`incentive.html`** | `/incentive.html` | **100B 激励计划** — 限时 Token 发放活动 · 代码雨 + 玻璃放大镜 |

---

## 快速开始

### 本地预览

```bash
git clone https://atomgit.com/<user>/atomcode-site.git
cd atomcode-site
python3 -m http.server 8000
# 或 npx serve .
```

访问 `http://localhost:8000`。

> 也可以直接双击 `index.html` 打开，但部分浏览器对 `file://` 协议的某些特性会受限，建议起本地服务。

### 部署到 GitHub Pages

```bash
git remote add origin https://github.com/<user>/atomcode-site.git
git push -u origin main
```

仓库 **Settings → Pages → Source** 选 `main` 分支根目录。约一分钟后访问：

```
https://<user>.github.io/atomcode-site/
```

`.nojekyll` 文件已包含，关闭 Jekyll 处理；以 `_` 开头的资源也能被正常服务。

---

## 设计体系

四个页面共享同一套交互模块：

### 通用层

- **Cursor Aurora** — 暖橙 + 冷蓝双层径向渐变跟随鼠标，`mix-blend-mode:screen`/`multiply` 双主题
- **点击 Ripple** — 任意位置点击触发橙色光环扩散
- **顶部进度条** — 2px 流动渐变，实时反映滚动位置
- **暗/亮主题切换** — 太阳/月亮按钮 · 持久化到 `localStorage` · 默认跟随 `prefers-color-scheme`
- **磁性按钮** — `[data-magnetic]` 标记的元素在鼠标进入 1.3× 半径时被"吸"过去
- **字符 scramble** — `[data-scramble]` 标记的元素 hover 时按字符位置 stagger 解码
- **中英 i18n** — `T` 字典 + `data-i18n` 属性 · localStorage 持久化 · 自动跟随 `navigator.language`

### 视觉主色

| 用途 | 暗色主题 | 亮色主题 |
|---|---|---|
| 强调橙 | `#e8a050` | `#c87618` |
| 主背景 | `#0a0a0a` | `#f6f3ec` |
| 主文字 | `#f0f0f0` | `#0d0d0d` |
| 分隔线 | `rgba(255,255,255,.10)` | `rgba(0,0,0,.10)` |

字体：`"PingFang SC", "Microsoft YaHei", Inter, sans-serif`（正文）· `Menlo, Monaco, Consolas` mono 等宽（代码块、徽章、技术标签）

---

## 文件结构

```
.
├── index.html              AtomCode 主页（产品落地页）
├── docs.html               AtomCode 文档（15 章）
├── serverless-api.html     CodingPlan 落地页
├── incentive.html          100B 激励计划落地页
├── README.md               本文档
├── CODINGPLAN.md           CodingPlan 页详解
├── LICENSE                 MIT
├── .gitignore
└── .nojekyll               关闭 GitHub Pages Jekyll
```

---

## 二次定制

每个页面顶部 `:root` 段集中放了 CSS 变量；JS 顶部 `T` 字典存所有 i18n 字符串。常用调整点：

| 想改什么 | 改哪里 |
|---|---|
| 主色 | `:root --accent` 和对应的 `html.light` 覆盖 |
| 字体 | `body { font-family: ... }` |
| 主页内容 | `index.html` 内 HTML 直接编辑 |
| 文档章节 | `docs.html` 内 `section.doc-sec` 块 |
| CodingPlan 模型列表 | `serverless-api.html` 内 `MODELS` 数组 |
| 终端 demo flow | `index.html` 内 `FLOWS` 数组 |
| 对比表数据 | `index.html` 内 `FEAT` / `PERF` 数组 |
| 安装命令 | `index.html` 内 `OS_CMDS` / `METHOD_CMDS` |
| 翻译 | `index.html` 内 `T` 字典 |

---

## 浏览器兼容

- 现代 Chromium / Safari / Firefox（最近两个大版本）
- 移动端：自动禁用 cursor aurora、放大镜等 hover 类交互，保留所有静态视觉
- 不支持 IE 11

---

## 贡献

欢迎 PR！特别欢迎：

- 翻译完善（特别是文档页 docs.html，目前只有中文）
- 修复 bug、提升性能、改进无障碍
- 新增页面：版本日志、博客、社区案例…

提 Issue / Pull Request 请到本仓库。如果发现 AtomCode 产品本身的 bug，请到 [AtomCode 仓库](https://atomgit.com/atomgit_atomcode/atomcode/issues)。

---

## License

[MIT](./LICENSE) © 2026 AtomCode contributors

---

<details>
<summary>English</summary>

## AtomCode Site

The open-source website for [AtomCode](https://atomgit.com/atomgit_atomcode/atomcode) — a terminal-based AI coding agent written in Rust.

Four standalone but stylistically unified static HTML pages, sharing one design system (cursor aurora, character scramble, magnetic buttons, scroll progress, click ripple, dark/light theme, zh/en i18n). All CSS / JS / SVG inlined, **zero external dependencies**.

### Pages

- **`index.html`** — AtomCode product landing
- **`docs.html`** — Full documentation (15 sections)
- **`serverless-api.html`** — CodingPlan tier page
- **`incentive.html`** — 100B token campaign page

### Deploy

```bash
git push origin main
# Settings → Pages → Source: main / root
```

That's it. `.nojekyll` is included.

### License

MIT.

</details>
