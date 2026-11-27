---
name: publish-blog
description: >-
  End-to-end blog publishing workflow for xiaoker.com (Astro 6 + AstroPaper + Cloudflare Pages).
  Use when the user asks to publish a new blog post, turn a draft or Logseq note into a published article,
  update and ship an existing post, or says "发布博客", "发文章", "一键发布", "发布到博客", or "publish blog".
---

# 一键发布博客流程（xiaoker.com）

本技能用于将草稿、Markdown 文本或本地 `Logseq/` 笔记规范化整理、本地构建验证并发布到 `https://xiaoker.com`（推送至 `origin main` 自动触发 Cloudflare Pages 部署）。

## 执行步骤

### 1. 收集并确认文章元数据

向用户确认或从输入素材中提取以下信息（缺失项可先给出合理建议再确认）：
- **英文 Slug**：小写英文 kebab-case（如 `my-new-post`），对应文件路径 `src/data/blog/<slug>.md` 与线上地址 `https://xiaoker.com/posts/<slug>/`。需先检查 `src/data/blog/` 确认无重名冲突。
- **标题 (`title`)**：文章主标题。
- **摘要 (`description`)**：1~2 句精炼摘要，用于列表卡片、SEO 与动态 OG 图。
- **标签 (`tags`)**：1~3 个标签，优先复用已有标签（`思考`、`随笔`、`AI`、`投资`、`科技`、`成长`、`博客`、`开源`、`NAS`、`环境`）。
- **发布时间 (`pubDatetime`)**：默认使用当前东八区时间，格式 `YYYY-MM-DDTHH:mm:ss+08:00`。
- **状态标记**：`draft`（发布时为 `false`）、`featured`（默认 `false`）。

### 2. 处理配图与封面

- 如果文章包含本地图片或封面图：
  1. 将图片复制到 `public/images/`，文件名采用小写英文 kebab-case（如 `public/images/<slug>-cover.jpg`）。
  2. 正文中使用 `/images/<filename>` 引用；封面图在 frontmatter 中填写 `ogImage: "/images/<filename>"`。
  3. **OG 封面图比例检查与自动补边**：检查封面图分辨率与宽高比（目标为标准 OG 尺寸 **`1200 × 630`，即 `1.91 : 1`**）。如果来自公众号头图（`2.35 : 1`）或宽高比偏离 `1.91 : 1` 超过 10%，使用项目内置 `sharp` 自动取背景底色补边扩成 `1200 × 630`（内容略微偏上摆放，给 X 卡片底部标题胶囊留出约 15% 安全区），避免分享到 X 时左右裁字。
- 如果没有自定义封面图：省略 `ogImage` 字段，站点会自动生成动态 OG 图（`dynamicOgImage: true`）。

### 3. 写入正式文章文件

在 `src/data/blog/<slug>.md` 写入文章，严格符合 `src/content.config.ts` 的 schema：

```markdown
---
title: "<文章标题>"
pubDatetime: <YYYY-MM-DDTHH:mm:ss+08:00>
description: "<文章摘要>"
tags: ["标签1", "标签2"]
ogImage: "/images/<cover>.png"
draft: false
featured: false
---

正文内容……
```

检查要点：
- 正文不要重复写 `# H1` 标题，小节从 `##` 或 `###` 开始。
- 严禁把文章写到历史遗留目录 `content/`。
- 如是对已有文章的修订，保留原 `pubDatetime`，可按需补充 `modDatetime`。

### 4. 本地构建与校验

在项目根目录执行完整构建校验：

```bash
npm run build
```

确认以下全部通过（退出码为 0）：
- `astro check`（TypeScript 与 Content Collection schema 校验）
- `astro build`（静态页面、RSS、Sitemap、动态 OG 图生成）
- `pagefind --site dist`（全站搜索索引生成）

如果本次同时修改了 `src/` 下的代码或样式，额外执行：

```bash
npm run lint && npm run format:check
```

若任何检查失败，必须先修复问题并重新运行验证，不得跳过。

### 5. 本地预览验证（按需）

如果用户希望发布前先看页面效果，或涉及复杂排版/新配图：
1. 运行 `npm run preview` 启动本地预览服务（默认 `http://localhost:4321`）。
2. 告知用户预览地址：`http://localhost:4321/posts/<slug>/`，重点检查标题、配图加载、目录折叠及暗黑模式。
3. 确认无误后停止预览服务。

### 6. Git 安全检查与提交

1. 运行 `git status` 和 `git diff --stat`，逐项核对变更文件：
   - 仅包含本次文章（`src/data/blog/<slug>.md`）、对应配图（`public/images/...`）及必要的站点改动。
   - **严禁**暂存或提交 `Logseq/`、`.env.local`、`public/pagefind/` 或无关临时文件。
2. 仅暂存本次发布相关文件，并按 Conventional Commits 规范提交：
   - 新文章：`git commit -m "feat: 发布文章《<title>》"`
   - 修订文章：`git commit -m "chore: 更新文章《<title>》"`

### 7. 推送上线与结果汇报

- 若用户已明确要求“一键发布 / 直接推送上线”，或预览确认后同意发布，则执行：
  ```bash
  git push origin main
  ```
- 若用户仅说“准备发布”而未明确授权 push，则在推送前向用户做简短确认。
- 推送完成后，向用户汇报：
  1. 本次 Commit Hash 与提交信息
  2. 线上预期地址：`https://xiaoker.com/posts/<slug>/`（Cloudflare Pages 通常 1~2 分钟内完成构建上线）
