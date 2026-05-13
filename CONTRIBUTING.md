# Contributing

感谢愿意为 AtomCode Site 贡献！这是一个**纯静态**的项目，没有构建步骤，编辑 HTML 即可看到效果。

---

## 上手

```bash
git clone https://atomgit.com/<your-fork>/atomcode-site.git
cd atomcode-site
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

---

## 分支与提交

| 前缀 | 用途 |
|---|---|
| `feat/` | 新功能（新页面、新交互） |
| `fix/` | Bug 修复 |
| `docs/` | 仅文档改动 |
| `style/` | 视觉调整 |
| `i18n/` | 翻译完善 |
| `refactor/` | 重构（不改变行为） |
| `chore/` | 仓库杂活、CI |

PR 标题清晰说明动机，避免堆叠多个无关改动到一个 PR。

---

## 编辑约定

### HTML / CSS / JS

- 每个页面是**自包含的单文件**，CSS / JS 内联到 `<style>` 与 `<script>`，**不引入外部资源**（字体走系统栈、图标用 inline SVG）
- 颜色统一走 `:root` 变量；浅色主题在 `html.light` 段集中覆盖
- 字符串需要支持中英时加 `data-i18n="key"`，并在 JS 顶部 `T` 字典里补对应翻译
- 添加新章节时记得同步更新 `docs.html` 左侧 sidebar

### 文件命名

- 全部小写、连字符分隔（kebab-case）
- HTML 文件名直接反映 URL 路径

### 提交体积

- 单 HTML 文件理想 ≤ 100 KB（gzip 前）
- 任何 > 200 KB 的页面需要在 PR 中说明原因
- 不要 commit 二进制资源（图片用 inline SVG 或外链 CDN）

---

## 设计体系一致性

新增 / 修改交互时，请保持以下家族一致：

- 主色 `#e8a050`（暗）/ `#c87618`（亮）
- 等宽字体用 `Menlo, Monaco, Consolas`
- 按钮悬停优先暖橙发光，避免引入新的色相
- 动画时长 200-300ms 为主，缓动用 `cubic-bezier(.22,1,.36,1)`
- 任何新增的鼠标响应模块（cursor、ripple、磁性、scramble）**先放到一个页面验证再普及**

---

## 提 Bug

如果是产品 AtomCode 本身的 bug（不是网站），请到主仓库 [atomgit_atomcode/atomcode](https://atomgit.com/atomgit_atomcode/atomcode/issues)。

如果是这个网站项目的 bug、文档错误或视觉问题，欢迎在本仓库提 Issue。

---

## License

提交 PR 即视为同意以 [MIT 许可证](./LICENSE) 释放你的贡献。
