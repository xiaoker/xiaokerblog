# 啸傲的兔子洞（xiaoker.com）博客维护规范

本项目是「啸傲的兔子洞」（`https://www.xiaoker.com`）的个人博客仓库，基于 **Astro 6 + AstroPaper + Tailwind CSS v4 + Pagefind** 构建，通过 GitHub `main` 分支自动部署至 **Cloudflare Pages**。

## 1. 目录结构与边界

| 路径 | 用途 | 维护要求 |
| :--- | :--- | :--- |
| `src/data/blog/*.md` | **唯一正式文章目录** | 所有新文章必须放这里，文件名使用小写英文 kebab-case（直接决定 `/posts/<slug>/` URL） |
| `src/pages/products/*.astro` | **独立产品推广页目录** | 非博客文章的产品落地页放这里（对应 `/products/<slug>/`），与博客文章严格隔离 |
| `public/images/` | **博客文章配图目录** | 新文章配图与封面图放这里，在 Markdown 中使用 `/images/<filename>` 引用（原生 `<img>`，参见 `astro.config.ts`） |
| `public/images/products/<slug>/` | **产品专属图片目录** | 各独立产品页的 LOGO、截图与封面图按产品子目录存放，不与博客文章配图混放 |
| `public/images/site/` | 站点通用视觉资源 | 存放头像、Logo、默认 OG 图等 |
| `src/config.ts` | 站点核心配置 | 站点标题、描述、时区（`Asia/Shanghai`）、每页条数、动态 OG 开关等 |
| `src/content.config.ts` | 文章 Frontmatter Schema | Zod 校验规则；新增或修改文章必须严格满足该 schema |
| `content/` | 历史 Next.js 迁移留存目录 | **禁止**将新文章写入此目录 |
| `Logseq/` | 本地个人知识库（已 `.gitignore`） | 仅作写作素材源，**严禁**提交到 Git 或移除忽略规则 |
| `.env.local` | 本地环境变量 | **严禁**提交到 Git |
| `public/pagefind/` | 搜索索引产物（已 `.gitignore`） | 由 `npm run build` 自动生成，勿手动编辑 |

## 2. 文章 Frontmatter 规范

严格遵循 `src/content.config.ts` 定义，新建文章模板如下：

```yaml
---
title: "文章标题"
pubDatetime: 2026-05-10T17:00:00+08:00
description: "1-2 句核心摘要，用于列表卡片、SEO、RSS 与动态 OG 图。"
tags: ["思考", "AI"]
ogImage: "/images/example-cover.png" # 可选；省略时自动生成动态 OG 图
draft: false
featured: false
---
```

字段约束：
- **`title`**（必填）：简洁明确，不要在正文开头重复写 `# H1` 标题。
- **`pubDatetime`**（必填）：ISO 8601 格式且带东八区时区 `+08:00`。注意 `src/utils/postFilter.ts` 会过滤掉发布时间晚于当前时间超过 15 分钟的文章，生产构建不会展示未来时间的文章。
- **`modDatetime`**（可选）：对已发布文章做大幅修订时填写。
- **`description`**（必填）：凝练概括文章核心观点，避免留空。
- **`tags`**（推荐 1~3 个）：优先复用现有标签体系：`思考`、`随笔`、`AI`、`投资`、`科技`、`成长`、`博客`、`开源`、`NAS`、`环境`。
- **`draft` / `featured`**：建议显式声明；草稿设 `draft: true` 会在生产构建中隐藏。

## 3. 写作与站点维护约束

- **正文标题层级**：页面布局已将 `title` 渲染为 `<h1>`，正文内小节标题应从 `##` 或 `###` 开始。
- **历史重定向保护**：`astro.config.ts` 中的 `redirects` 负责旧 `/articles/[slug]` 到 `/posts/[slug]` 的 301 重定向，**不要随意删除或修改**。
- **图片引用**：新文章图片统一放入 `public/images/`，Markdown 中以 `/images/xxx.png` 引用；文件名保持小写英文与连字符，避免中文和空格。
- **OG 封面图规范（X / 社交卡片防裁切）**：
  - 自定义 `ogImage` 推荐标准 **`1200 × 630`（1.91 : 1）**，四周保留安全边距（尤其底部留出约 15% 避开 X 卡片底部标题胶囊）。
  - 若封面图来自公众号头图（`2.35 : 1`，如 `1280 × 544`）或宽高比偏离 `1.91 : 1` 超过 10%，发布前应使用项目内置 `sharp` 按底色补边适配为 `1200 × 630`，避免分享到 X 时左右裁字。
- **样式与代码改动**：若修改 `src/` 下组件、样式或配置，需确保浅色/暗黑两种主题下均表现正常。

## 4. 本地开发与构建命令

```bash
npm run dev          # 启动本地开发服务器（默认 http://localhost:4321）
npm run build        # 完整校验与构建：astro check && astro build && pagefind && 同步搜索索引
npm run preview      # 本地预览 dist/ 构建产物
npm run lint         # ESLint 检查
npm run format:check # Prettier 格式检查
npm run format       # Prettier 自动格式化
```

## 5. Git 提交与发布规范

- **提交信息**：遵循 Conventional Commits（参见 `cz.yaml`），例如：
  - `feat: 发布文章《文章标题》`
  - `chore: 润色文章内容与排版`
  - `style: 优化暗黑模式细节`
  - `fix: 修复图片路径问题`
- **发布前门禁**：推送 `main` 前必须运行 `npm run build` 且全部通过；如改动了代码或样式，还需通过 `npm run lint` 与 `npm run format:check`。
- **安全检查**：提交前务必检查 `git status`，确保没有误将 `Logseq/`、`.env.local` 或临时草稿纳入暂存区。
- **自动化发布流程**：日常发文请调用项目内置技能 `.agents/skills/publish-blog/SKILL.md`。
