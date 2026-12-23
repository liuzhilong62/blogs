# AGENTS.md — 最后的DBA (lastdba.com)

为 AI coding agent 准备的工程指引。读完此文件即可独立完成该博客项目的开发维护工作。

## 项目概览

- **博客名**: 最后的DBA
- **域名**: https://lastdba.com
- **作者**: liuzhilong62
- **技术栈**: Hugo 0.161.1 + Blowfish 主题 (Git submodule)
- **托管**: GitHub Pages + Cloudflare CDN (橙色云 🧡)
- **本地编辑**: Typora (macOS)，图片本地保存，不使用任何图床/上传器；发布用 `scripts/publish-draft.py`
- **内容**: 80+ 篇 PostgreSQL 技术文章，中文写作
- **多语言**: 2026-06启用英文版(lastdba.com/en/)。中文为默认语言，英文内容`.en.md`后缀。英文版按需维护，不要求每篇中文都有英文版；明确不提供英文版的文章用`englishVersion: "none"`标记。Cloudflare Worker仅在首页`/`按IP跳转（非🇨🇳→`/en/`），`/en/`及子路径不拦截。
- **目录**: `/Users/liuzhilong62/Documents/01-mygithub/blogs`

## 目录结构

```
blogs/
├── hugo.yaml                  # 核心 Hugo 配置
├── config/_default/
│   ├── params.yaml            # Blowfish 主题参数（共享）
│   ├── languages.zh.yaml      # 中文语言配置 + 精选文章 + 社交链接
│   ├── languages.en.yaml      # 英文语言配置 + 精选文章 + 社交链接
│   ├── menus.zh.yaml          # 中文导航菜单
│   └── menus.en.yaml          # 英文导航菜单
├── content/
│   ├── _index.md              # 首页 (profile layout + 统计短代码)
│   ├── about/index.md         # 关于页
│   └── posts/
│       ├── PostgreSQL案例/     # 22 篇
│       ├── PostgreSQL内功修炼/  # 16 篇
│       ├── PostgreSQL源码解析/  # 5 篇
│       ├── PostgreSQL面试题/    # 1 篇
│       ├── 论文解读/            # 5 篇
│       ├── 论文精读/            # 2 篇
│       ├── 读书笔记/            # 15 篇
│       ├── AIOps/              # 2 篇
│       ├── 技术分享/            # 演讲/PPT 分享 (6 个)
│       └── 杂项/               # 18 篇 (年终总结等)
├── assets/
│   ├── css/custom.css         # 自定义样式 (当前为空, 尽量不用)
│   ├── icons/csdn.svg         # CSDN 自定义图标
│   ├── icons/modb.svg         # 墨天轮自定义图标
│   └── img/avatar.jpg         # 头像
├── static/
│   ├── CNAME                  # lastdba.com (防止 GitHub Pages 重置)
│   ├── favicon.ico / favicon-*.png / apple-touch-icon.png
│   └── img/                   # 文章图片 (764 张, 251MB)
│       └── csdn/              # 从 CSDN 下载的防盗链图片 (gitignored)
├── layouts/                   # 自定义模板覆盖 (见下文清单)
├── scripts/                   # publish-draft.py (草稿发布) + language-redirect-worker.js
├── themes/blowfish/           # Git submodule
├── .github/workflows/
│   └── hugo.yml               # Hugo 部署
└── AGENTS.md                  # 本文件
```

目录里的篇数只是快照；中文篇数、英文篇数和`englishVersion: "none"`的数量以`/llms.txt`和`/en/llms.txt`为准。

## 核心命令

```bash
# 本地开发
hugo server -D --bind 0.0.0.0 --port 1313

# 构建 (CI 用 --minify, 本地可省略)
hugo --minify

# 创建新文章 (单文件格式, 与现有文章一致)
hugo new posts/PostgreSQL案例/my-new-post.md

# 部署 (编辑完成后自动执行)
hugo --quiet && git add -A && git commit -m "描述" && git push
```

**push 即部署**: GitHub Actions 自动触发 hugo.yml, ~1 分钟后刷新到 lastdba.com。

## 多语言发布工作流 (Multilingual Publishing)

博客支持中英双语。中文是默认语言，英文内容使用`.en.md`后缀。英文版按需维护，不要求每篇中文都有英文版。

### 写新文章（需要英文版时）

```bash
# 1. 创建中文文章
hugo new posts/分类目录/slug.md
# 编辑中文内容...

# 2. 在同目录创建英文翻译（注意 .en.md 后缀）
cat > content/posts/分类目录/slug.en.md
# 编辑英文内容...

# 3. 构建 + 提交
hugo --quiet && git add -A && git commit -m "post: 标题" && git push
```

不需要英文版的话，先在中文frontmatter加`englishVersion: "none"`，跳过第2步。

### 翻译已有中文文章

```bash
# 中文原文: content/posts/分类/文章.md
# 创建翻译: content/posts/分类/文章.en.md
# Hugo 通过文件名 stem 自动关联两个版本
```

翻译前先看中文frontmatter有没有`englishVersion: "none"`；有就跳过。

### 中文独有文章（不提供英文版）

明确不打算翻译的中文文章，在frontmatter加：

```yaml
englishVersion: "none"
```

规则：

- 有这个标记的文章不要创建`.en.md`，不要算作待翻译、缺失或翻译进度。
- `/llms.txt`会在文章行尾标“（中文独有，不提供英文版）”，中文文件头会给出中文篇数和这个标记的数量，英文`/en/llms.txt`给出英文篇数。
- 没有这个标记、又找不到`.en.md`的中文文章，才算未翻译。遇到这种情况先确认，不要默认补英文版。
- 以后真要补英文版，删掉`englishVersion`标记，再创建`.en.md`。

### 验证发布结果

- **中文**: https://lastdba.com/2026/06/01/slug/
- **英文**: https://lastdba.com/en/2026/06/01/slug/
- **llms.txt 中文**: https://lastdba.com/llms.txt
- **llms.txt 英文**: https://lastdba.com/en/llms.txt
- 篇数看文件头；有`englishVersion: "none"`的文章会在行尾标注“中文独有，不提供英文版”。

### 注意事项

- 中文 frontmatter 和英文 frontmatter 各写各的（title/description 各自语言）
- `categories` 和 `tags` 在英文文章中必须使用英文翻译值，中文文章保留中文。Hugo taxonomy 按值分离，中英文各自有独立的分类体系。
- 代码块、SQL、图片路径中英文版本完全一致，不要改动
- 英文版不是必须的。不翻译的中文文章用`englishVersion: "none"`标记；不要把这些文章算作待翻译、缺失或翻译进度。
- ~~英文文章末尾加 originally published 声明~~（已全部删除，不再需要）
- **精选文章 (featured)**: 配置在 `languages.zh.yaml` / `languages.en.yaml` 的 `params.homepage.featuredArticles`，**不在**共享 `params.yaml` 中。中英文各写各的标题，保持两边文章对应一致。Hugo 按语言自动选用对应列表。

## 写文章工作流

### 1. 创建文章

```bash
hugo new posts/分类目录/slug.md
```

文章放在对应分类的子目录下，使用单 `.md` 文件格式（与现有 78 篇一致）。

### 2. 编辑内容

用 Typora 编辑。遵循写作规范：

```
# 问题现象
...现象描述...

# 问题分析
...分析过程...

## 源码分析
...代码块 + 解释...

## 测试验证
...测试结果...

# 总结
...要点总结...
```

- 代码块必须指定语言: ` ```sql `, ` ```shell `, ` ```c `
- 短句为主, 口语化技术中文 (如 "库挂了" 而非 "数据库实例异常终止")
- 标题用 `##` 起步 (h1 是文章标题, TOC 不渲染 h1)

### 3. 插入图片（本地保存，不用 PicGo）

**2026-11-26 起停用 PicGo / 任何图床。** 原因：`raw.githubusercontent.com` 在国内超时不可达，
而 `lastdba.com/img/` 走 Cloudflare 同源可达（实测 200 + HIT 缓存）。图片必须进本站仓库，
和页面同一个域名，内外网才都能打开。

Typora 偏好设置（一次性）:
- 插入图片时 → **复制到指定文件夹**，填 `./pic`（相对当前 md），或 `typora-copy-images-to: ./pic` frontmatter
- 勾选 **优先使用相对路径** (`use_relative_path_for_img = 1`)
- 上传服务设为 **None**，关掉 `allow_image_upload`，不再配 `custom_image_uploader: picgo upload`

这样离线写作时图片就在草稿旁边，Typora 直接预览，断网也能写；图片走本地仓库，不经过任何第三方。

### 3b. 发布草稿：`scripts/publish-draft.py`

草稿可以放在仓库外（如 `doing/`）。发布时脚本把本地图片搬进 `static/img/` 并改写为站点同源 `/img/`：

```bash
# 先看要做什么，不写文件
python3 scripts/publish-draft.py "/path/to/doing/武大之旅.md" --category 杂项 --date 2026-11-25 --dry-run

# 确认后真正生成
python3 scripts/publish-draft.py "/path/to/doing/武大之旅.md" --category 杂项 --date 2026-11-25

# 然后按常规部署
hugo --quiet && git add -A && git commit -m "post: 标题" && git push
```

脚本做的事：
- 识别本地绝对路径 / 相对路径 / `./pic` 图片，复制进 `static/img/`（平铺，与现有 764 张一致）
- 按 **md5 复用**仓库里已有的同内容图片，不重复上传；同名不同内容自动加 md5 前缀，绝不覆盖
- 默认把 PNG 压成 **WebP q82**（实测 3.3MB → 0.2MB，省 ~94%），`--no-compress` 可关
- 补规范 frontmatter（`title/date/draft/categories/description/showHero`），正文只改图片 URL
- **显式写 `slug`**：否则 Hugo 的 `:slug` 会取 title，中文标题变成一长串 `%XX`
- 图片文件缺失时 **拒绝发布**，避免线上 404
- 不执行 hugo / git commit / push，这些交给上面的常规流程

render hook (`layouts/_default/_markup/render-image.html`) 仍保留，兼容历史文章里的
`../../../static/` 和 raw GitHub URL 两种旧写法；新文章直接写 `/img/` 即可，无需 hook 转换。

### 4. 发布

```bash
hugo --quiet && git add -A && git commit -m "post: 标题" && git push
```

**不要等用户说 "继续"** — 编辑完文件后直接 push。push 触发 CI 自动部署。

## Frontmatter 规范

```yaml
---
title: "文章标题"
date: 2026-05-18
draft: false
categories: ["PostgreSQL案例"]
tags: ["PostgreSQL", "性能", "索引"]
description: "20-60 字的中文摘要，用于首页卡片和搜索结果"
showHero: false
---
```

- `categories`: 必须是以下之一 —
  中文: `PostgreSQL案例`, `PostgreSQL内功修炼`, `PostgreSQL源码解析`, `PostgreSQL面试题`, `论文解读`, `读书笔记`, `AIOps`, `杂项`
  英文: `PostgreSQL Cases`, `PostgreSQL Internals`, `PostgreSQL Source Code`, `PostgreSQL Interview Questions`, `Paper Reviews`, `Reading Notes`, `AIOps`, `Miscellaneous`
- `description`: 必填, 20-60 字中文。用于首页卡片 (card.html) 和分类页 (simple.html) 的摘要显示
- `showHero`: 默认 false。hero 背景被用户否决过, 不要开启
- `draft: true` 的文章不会发布, 但 `hugo server -D` 本地可见

## 配置速查

### hugo.yaml 关键项
- `baseURL: "https://lastdba.com/"` — 改域名时改这里
- `hasCJKLanguage: true` — 中文优化
- `summaryLength: 80` — 自动摘要长度
- `pagination.pagerSize: 10` — 每页 10 篇文章
- `params.readingTime: 300` — 中文阅读速度 (字/分钟)
- `markup.goldmark.renderer.unsafe: true` — 允许文章内嵌 HTML
- `permalinks.posts: "/:year/:month/:day/:slug/"` — Jekyll 兼容 URL 格式
- `mainSections: ["posts"]` — 告诉 Hugo 内容是 posts/

### params.yaml 关键项
- `colorScheme: "ocean"` — 主题配色
- `homepage.layout: "profile"` — 首页布局 (hero 布局被拒绝过)
- `article.showHero: false` — 文章不显示 hero 图
- `article.showWordCount: true` — 显示字数 (中文不准但大致可用)
- `footer.showLicense: true` — 底部显示 CC BY-NC-SA 4.0
- `footer.showThemeAttribution: false` — 不显示 Blowfish 版权
- `featuredArticles` **不在此文件** — 精选文章列表已移至各语言 config（`languages.zh.yaml` / `languages.en.yaml`），确保中英文各用自己的标题

## 自定义 Layout 清单

以下文件覆盖了 Blowfish 默认模板，修改前务必理解其用途:

| 文件 | 用途 |
|------|------|
| `layouts/_default/rss.xml` | **RSS 全文输出** — 添加 `<content:encoded>` 供 agent 和 RSS 阅读器消费 |
| `layouts/index.llms.txt` | **AI agent 站点地图** — 纯文本文章索引 (按分类)，供 agent 快速发现 |
| `layouts/index.llmsfull.txt` | **AI agent 全文** — 全站 Markdown 原文，供 agent 一次性摄入 |
| `layouts/_default/_markup/render-image.html` | **历史图片路径兼容** — 旧 raw GitHub URL → `/img/`, `../../../static/` → `/img/`；新文章直接写 `/img/` |
| `layouts/partials/custom-head.html` | favicon 多重声明 (覆盖 Blowfish 默认鱼图标) |
| `layouts/partials/extend-head-uncached.html` | 给标记为`englishVersion: "none"`的页面输出`<meta name="englishVersion" content="none">`，供agent读取 |
| `layouts/partials/article-link/card.html` | 首页文章卡片 — 用 `description` 替代自动摘要 |
| `layouts/partials/article-link/simple.html` | 分类页文章列表 — 用 `description` 替代自动摘要 |
| `layouts/partials/home/profile.html` | 首页 profile 区域 (可能有定制) |
| `layouts/partials/home/featured.html` | 精选文章区域 |
| `layouts/partials/header/components/desktop-menu.html` | 桌面端导航菜单 |
| `layouts/shortcodes/article-count.html` | 短代码 — 动态统计文章总数 |
| `layouts/shortcodes/category-count.html` | 短代码 — 动态统计分类总数 |

## 图片处理铁律

1. **图片一律本地保存、站点同源 `/img/`** — 不用 PicGo / GitHub raw / 任何外部图床。历史文章里的旧 URL 由 render hook 兜底转换，新文章统一写 `/img/xxx.png`；发布前用 `scripts/publish-draft.py` 搬运与压缩
2. **CSDN 防盗链图片** — 已全部下载到 `static/img/csdn/` 并替换了 markdown 中的 URL。该目录在 `.gitignore` 中
3. **图片压缩** — 当前 764 张图 251MB。新增图片前应考虑压缩
4. **Chrome 缓存** — 图片更新后如果用户说 "还是看不到", 先让用户硬刷新 (Cmd+Shift+R) 或开隐身窗口。十有八九是 Chrome 缓存了旧的 404

## 部署与 DNS

- **GitHub Actions**: `.github/workflows/hugo.yml`
- **Cloudflare**: DNS 橙色云 🧡 proxy 模式, 亚太节点加速中国访问
- **CNAME**: `static/CNAME` 文件包含 `lastdba.com`, 必须在每次部署的 `public/` 中存在, 防止 GitHub Pages 重置自定义域名
- **Pages 设置**: Source → "GitHub Actions"
- **语言自动跳转**: Cloudflare Worker `acceptedlanguages` 绑定 `lastdba.com/*`。源码在 `scripts/language-redirect-worker.js`。逻辑：按 IP 地理位置（CF-IPCountry）判断，🇨🇳 → 中文首页，其他 → `/en/`。Cookie `lang-pref` 防重复跳转（30天有效，用户手动切换语言后不再重定向）。已部署，不要重复配置。

## 设计原则

- **极简风格** — 博客追求简约干净的阅读体验。不要建议添加装饰性图片、背景图案、UI 花活
- **优先 Blowfish 原生样式** — 能用框架自带功能解决的问题不加自定义 CSS。不要用 CSS 重复造轮子
- **不要加卡片边框/阴影/渐变** — 用户明确拒绝
- **不要用 hero layout** — 已尝试并被拒
- **自定义 CSS 只用于无法避免的场景** — 如页面背景装饰, 且用 `body::before` 不影响深色模式
- **视觉改动一次只展示一个方案** — 用户说"丑"或"不搭"就直接放弃该方向
- **CSS 选择器不要目标 Blowfish 内部 DOM** — `<sectionheader>` 等选择器静默失败
- **修改后先 browser_navigate 验证** — 不要直接让用户检查

## 常见踩坑

1. **Typora 写绝对路径** — macOS 版默认 `use_relative_path_for_img = 0` 会写 `/Users/.../pic/xxx.png`。改用本地保存 + 相对路径，并由 `publish-draft.py` 统一改写为 `/img/`（见 3 / 3b 节）
2. **Hugo 版本** — 必须 0.158.0+, CI 固定 0.161.1. `brew install hugo` 默认最新版, 本地开发前确认版本
3. **Submodule** — Blowfish 是 git submodule, clone 时需要 `--recurse-submodules`
4. **YAML 菜单** — Blowfish 的 dropdown 子菜单在 YAML 下不可用, 全部用 flat menu
5. **markdown 与 HTML 混写** — goldmark 会剥离 `<div>`, HTML 块必须纯 HTML (不用 `---`, `###` 等 markdown 分隔符)
6. **favicon** — 需要同时覆盖 `favicon.ico`, `favicon-32x32.png`, `favicon-16x16.png`, 否则 Blowfish 默认鱼图标复现
7. **hugo build lock** — `.hugo_build.lock` 已在 `.gitignore`, 不要提交
8. **`.DS_Store`** — 已在 `.gitignore`, macOS 下 `git add -A` 会自动跳过
