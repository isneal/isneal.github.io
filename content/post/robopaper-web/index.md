---
title: RoboPaper: Robot-Related Paper Management Platform
description: 一个没有自建后端的个人文献库：设计思路、技术路线与功能实现
slug: robopaper-web
date: 2026-12-01 13:45:00+0800
image:
categories:
    - Project
tags:
    - robopaper
    - react
    - github
    - pdf
weight:
---

> 在线体验：[robopaper.github.io](https://robopaper.github.io/)
>
> 前端代码：[RoboPaper/robopaper.github.io](https://github.com/RoboPaper/robopaper.github.io)
>
> 数据仓库：私有 GitHub 仓库，不公开。

读论文的时候，最麻烦的往往不是“读”，而是读之前的整理和读之后的找回：PDF 散在下载目录里，文件名各不相同；读完的进度、笔记、重要程度记在不同地方；想按研究方向找一篇很久以前看过的论文，只能靠回忆和搜索历史。

我想要的是一个足够轻、但又能真正每天使用的个人文献库：

1. 打开网页就能看论文，不依赖本地客户端；
2. PDF、分类、标签、笔记和阅读进度都在自己的账号下；
3. 不需要维护服务器、数据库和对象存储；
4. 数据可以备份、可以迁移，不被某个 SaaS 锁死。

最后做出来的就是 **RoboPaper**。它不是一个要替代 Zotero 的“大而全”产品，而是一个围绕个人研究工作流设计的 Web 工具：**GitHub 负责存数据，浏览器负责交互和阅读，GitHub Pages 负责部署**。

![RoboPaper Overview](https://raw.githubusercontent.com/RoboPaper/robopaper.github.io/main/docs/screenshots/ui-refactor/after/overview-light.png)

*图 1：Overview。左侧是共享导航，右侧是论文表格和筛选条件。*

## 先看它有什么

RoboPaper 目前覆盖了一条完整的个人文献工作流：

- **入库**：上传本地 PDF，或者粘贴 arXiv 链接/ID 自动抓取元数据和 PDF；
- **整理**：多级分类、标签、重要程度、阅读状态、批量修改；
- **检索**：按标题、作者、分类、标签、arXiv ID、DOI 搜索，`Cmd/Ctrl + K` 打开全局搜索；
- **阅读**：PDF 缩放、翻页、目录、缩略图、文本搜索、旋转、下载，支持 Auto、Original、Night、Sepia 四种页面颜色；
- **记录**：Markdown 笔记、1–5 星重要程度、阅读进度、最近阅读；
- **同步**：阅读位置空闲 20 秒后自动保存，也可以手动 **Sync now**；
- **管理**：重命名分类时同步移动 PDF，删除论文时可选删除附件，支持导出 JSON 和 BibTeX；
- **多端**：桌面端可拖动调整左右侧栏，窄屏下 Inspector 自动变成抽屉。

界面不是“论文列表 + PDF iframe”的简单拼接。Overview 和 Reader 共用一套导航、主题和筛选状态，论文在列表和阅读器之间切换时不会丢失上下文。

![Reader](https://raw.githubusercontent.com/RoboPaper/robopaper.github.io/main/docs/screenshots/ui-refactor/after/reader-dark.png)

*图 2：Reader。左侧仍是文献库，右侧是 PDF 和可折叠的论文 Inspector。*

## 总体思路：把 GitHub 当作后端

RoboPaper 没有自建后端，也没有数据库。整个系统可以概括成下面这张图：

```text
┌──────────────────────────────────────────────┐
│ Browser                                      │
│                                              │
│  React SPA                                   │
│  ├─ Overview / Reader / Settings             │
│  ├─ workspace state + operation validation   │
│  ├─ GitHub REST client                       │
│  └─ EmbedPDF + PDFium WASM                   │
└───────────────────┬──────────────────────────┘
                    │ HTTPS + fine-grained PAT
                    ▼
┌──────────────────────────────────────────────┐
│ Private GitHub repository: paper-library     │
│                                              │
│  papers.json                                 │
│  categories.json                             │
│  tags.json                                   │
│  pdfs/<category>/<paper-title>.pdf           │
│  .github/workflows/  (arXiv import)          │
└──────────────────────────────────────────────┘
```

前端是纯静态站点，部署在 GitHub Pages 上。用户通过一个细粒度的 Personal Access Token 访问自己的私有数据仓库。所有读写都直接走 GitHub REST API；浏览器不经过我的服务器，我也没有任何服务器可以接触用户的论文。

这套方案最直接的好处是：

- **没有运维成本**：没有数据库迁移、对象存储、队列和定时任务服务器；
- **数据是自己的**：JSON 和 PDF 都在自己的 GitHub 仓库里，随时可以 clone、备份、迁移；
- **天然有版本历史**：每次修改都是一个 Git commit，误删可以回滚；
- **权限边界清晰**：PAT 只授予一个数据仓库的 Contents / Actions 权限；
- **部署简单**：`git push` 之后 GitHub Pages 自动构建。

代价也很明显：GitHub 不是为“文档数据库”设计的，浏览器端要自己处理并发、冲突和文件大小限制。这些取舍后面会详细说。

## 数据模型：三个索引 + 一棵 PDF 目录

数据仓库的结构大致如下：

```text
paper-library/
├── papers.json
├── categories.json
├── tags.json
├── pdfs/
│   ├── RL/
│   │   └── Example-Paper.pdf
│   └── VLA/
│       └── Another-Paper.pdf
└── .github/
    └── workflows/
```

`papers.json` 是论文主索引，每篇论文大致长这样：

```json
{
  "id": "paper_...",
  "title": "Example Paper",
  "authors": ["..."],
  "year": 2026,
  "venue": "arXiv",
  "arxiv_id": "2608.19182",
  "category_ids": ["category-rl"],
  "tag_ids": ["tag-sim2real"],
  "importance": 4,
  "status": "reading",
  "notes": "...",
  "pdf": {
    "path": "pdfs/RL/Example-Paper.pdf",
    "sha256": "...",
    "size_bytes": 20085674
  },
  "reading_progress": {
    "page": 3,
    "zoom": "page-width"
  }
}
```

分类和标签分别放在 `categories.json`、`tags.json`。分类通过 `parent_id` 和 `order` 表达层级与排序；一篇论文可以有多个分类，也可以有多个标签。**分类是“文件夹语义”，标签是“横向属性”**，两者不混在一起。

PDF 的路径采用可读的：

```text
pdfs/<primary-category>/<paper-title>.pdf
```

重名时追加数字后缀。这样即使脱离 RoboPaper，只看仓库也能快速找到文件。代价是重命名论文标题、修改主分类或重命名分类时，需要同时移动 PDF；这部分逻辑放在同一个 commit 里完成。

## 写入路径：用 Git commit 当“事务”

这是整个项目最关键、也最容易出问题的部分。

浏览器端的每次写操作大致遵循下面的流程：

```text
1. 读取分支 HEAD
2. 拉取 HEAD 上的三个 JSON 索引
3. 在本地应用一个“窄操作”
4. 校验新的 Library
5. 创建 blob / tree / commit
6. 以 non-force 方式推进分支
```

伪代码大概是：

```ts
const head = await getRef(branch)
const library = await loadIndexes(head)

const next = applyOperation(library, operation)
validateLibrary(next)

const commit = await createCommit({
  parent: head,
  files: changedFiles(next),
})

await updateRef(branch, commit, {force: false})
```

这里的几个设计点很重要：

- **不 force push**。如果远端在读取和提交之间前进了，更新会失败，然后重新读取、重新应用操作、再提交。
- **一次操作一个 commit**。论文元数据、分类变化和 PDF 移动尽量放在同一个 commit 里，避免出现“索引已经改了，但 PDF 还在旧目录”的中间状态。
- **移动 PDF 不重新上传**。Git 的 blob 是不可变的，移动文件时复用原来的 blob SHA，只改 tree；对于几十 MB 的 PDF，这能省掉一次完整的下载和上传。
- **旧表单不会盲目覆盖新数据**。如果用户打开编辑框后，远端已有更新，提交时会比较原始字段，避免把别人刚改的内容覆盖掉。

GitHub 的 Git Database API 不提供传统数据库那种事务，但“读 HEAD → 构造一个基于该 HEAD 的 commit → 非强制推进 ref”这个模式，已经能满足个人文献库的并发需求。

## 技术路线

| 层 | 选择 | 原因 |
|---|---|---|
| UI | React 19 + TypeScript + Vite | 组件化、类型安全、静态构建简单 |
| 样式 | Tailwind CSS 4 + Radix UI / Shadcn | 快速搭建一致的设计系统，可访问性好 |
| 表格 | TanStack Table | 排序、筛选、分页、列宽和行选择能力完整 |
| 可调整布局 | React Resizable Panels + 自定义拖拽条 | Reader 的 PDF/Inspector 分割，以及可拖动的文献库侧栏 |
| PDF | EmbedPDF + 本地 PDFium WASM | 浏览器内渲染，支持文本选择、搜索和主题处理 |
| 搜索 | Fuse.js | 在本地索引上做模糊搜索，不需要后端 |
| 数据 | GitHub REST API + Git Database API | 直接读写私有仓库，无自建服务 |
| 异步任务 | GitHub Actions | 下载 arXiv PDF、提交结果，不依赖用户保持页面打开 |
| 测试 | Vitest + Playwright | 单元测试和 Chromium/WebKit 端到端回归 |

### 为什么用哈希路由

站点是纯静态的，没有服务端 rewrite。路由使用：

```text
#/
#/reader/<paper-id>
#/settings/<section>
```

哈希路由刷新时不会向服务器请求一个不存在的路径，GitHub Pages 不需要额外配置。论文 ID 直接出现在 URL 里，刷新、分享和浏览器前进/后退都能工作。

### 为什么 PDF 阅读器要自托管

EmbedPDF 需要 PDF worker、字体和 PDFium 的 WASM 资源。RoboPaper 把这些资源作为 Vite 构建产物放在同源路径下，而不是从 CDN 加载：

- 不依赖第三方 CDN 的可用性；
- 不把阅读行为暴露给额外域名；
- 和 GitHub Pages 的静态部署方式匹配；
- 可以通过同源策略控制资源加载。

PDF 字节从私有仓库的 Contents API 读取后，会先检查索引中的大小和 SHA-256，再交给 PDFium 渲染。阅读器只拿到一个本地的 `File`，不需要把 PDF 再上传到另一个服务。

## 页面与交互

### 共享的文献库侧栏

Overview 和 Reader 共用同一个侧栏。它包含：

- **Workspace**：Overview / Reader / Settings；
- **Library**：All papers、Inbox、Recently added、Recently read；
- **Categories**：可折叠的递归分类树；
- **Tags**：标签过滤；
- **Papers**：当前筛选条件下的论文。

分类树的交互刻意区分了“展开”和“选中”：

- 点击左侧箭头只展开/折叠，不改变主页面；
- 点击分类名称会回到 Overview，并显示该分类及所有子分类下的论文；
- 支持键盘 Enter/Space 选中，左右方向键折叠/展开；
- 分类的展开状态和侧栏宽度会持久化；分类/标签的筛选是当前会话状态。

侧栏本身可以拖动调整宽度，宽度保存在 localStorage 中；双击边缘恢复默认值。Reader 右侧的 PDF/Inspector 分割线也可以拖动，两个宽度互不影响。

### Overview

Overview 提供两种浏览方式：

- **表格视图**：按标题、作者、年份、分类、标签、重要程度、状态等列排序和筛选；
- **文件夹视图**：按分类层级展开，适合按研究方向浏览。

表格支持多选，然后把选中的论文批量加入分类或标签，或者批量修改阅读状态。论文行支持拖拽到分类上移动；按住 Shift 拖拽则是“追加分类”，不是替换。

### Reader

Reader 是一个独立的哈希路由页面，但复用同一个侧栏。页面主体分为 PDF 和 Inspector 两部分：

- PDF 工具栏提供翻页、目录、缩略图、缩放、文本搜索、旋转和下载；
- Inspector 显示元数据、标签、重要程度、阅读状态和 Markdown 笔记；
- 窄屏时 Inspector 自动变为右侧抽屉；
- 最大化按钮可以临时隐藏 Inspector，专注阅读。

阅读位置不是每次滚动都写 GitHub，而是空闲 20 秒后同步一次；关闭页面前可以点击 **Sync now** 立即保存。这样既不会频繁产生 commit，也不会轻易丢失进度。

## arXiv 导入：把“下载”交给 Actions

arXiv 导入分两个阶段，外部抓取都交给 GitHub Actions，浏览器只负责输入、展示和确认。

第一阶段是 **preview**：

1. 用户粘贴 `https://arxiv.org/abs/...`、PDF 链接或 arXiv ID；
2. 前端解析出规范化的 ID 和版本；
3. 浏览器通过 `workflow_dispatch` 触发 preview 工作流；
4. Action 从 arXiv 拉取元数据，把结果写到私有 job-result 分支；
5. 前端轮询 workflow 状态，读取结果并展示标题、作者、摘要、年份等；
6. 用户确认，必要时修改字段。

第二阶段是 **import**：

1. 浏览器再次触发工作流，带上用户确认后的元数据和固定版本；
2. Action 下载那个 arXiv 版本；
3. 校验 PDF，写入 `pdfs/<category>/...`；
4. 更新三个 JSON 索引，创建一个 commit；
5. 把结果写到私有 job-result 分支；
6. 前端读取结果，清理临时分支。

这样做的好处很实际：

- arXiv 的 PDF 下载和元数据抓取都放在 runner 上，浏览器不需要处理跨域和大文件；
- 固定版本号，避免“今天导入的 PDF 和明天再下载的不是同一版”；
- 结果通过 Git 分支回传，浏览器用同一套 GitHub 认证读取，不需要开放 artifact 下载；
- 如果论文已经存在，更新版本时会保留用户自己的评分、状态、笔记、阅读位置、分类和标签。

## 一些真实的取舍

### 1. GitHub 不是数据库

它没有 SQL、没有事务、没有服务端查询。所有“查询”都在浏览器里完成，所有“事务”都要自己用 commit 模拟。

这换来了零运维和数据可迁移，但也意味着：

- 数据量大时，浏览器需要把索引全部拉下来；
- 并发写入要靠 non-force ref 更新和重试；
- 跨多个仓库的关联查询不适合；
- 大文件和历史增长要自己控制。

所以 RoboPaper 的定位很明确：**个人或小团队的文献库**，不是多租户 SaaS。

### 2. 全局搜索搜的是元数据，不是所有 PDF 全文

Overview 的搜索基于本地 JSON 索引，覆盖标题、作者、标签、分类、arXiv ID、DOI 等字段。它不会预先解析所有 PDF 做全文索引。

PDF 内部的全文搜索由 Reader 提供，范围是当前打开的论文。这是一个有意的取舍：对个人库来说，元数据搜索已经能解决大多数“找论文”的问题；全量 PDF 解析会显著增加构建、存储和隐私成本。

### 3. Token 安全是静态应用绕不开的问题

RoboPaper 使用 fine-grained PAT，只授予一个私有数据仓库的 Contents 和 Actions 权限。默认把 token 放在 **sessionStorage**，关闭标签页就失效；只有用户显式勾选 **Remember this device** 才写入 localStorage。

即使如此，token 仍然可被同源脚本读取。因此：

- 不要在不可信的设备上勾选记住；
- 不要给 token 超过必要的仓库和权限；
- 怀疑泄露时立即在 GitHub 撤销；
- Disconnect 会清理凭据、本地库和 PDF 缓存。

### 4. 文件大小和 Git 历史

单篇 PDF 上传限制为 25 MiB。GitHub 对单个文件、仓库大小和历史体积都有自己的限制，PDF 又通常是二进制大文件，所以这个项目更适合“个人论文库”，不适合把整个实验室的论文都塞进一个仓库。

### 5. 没有示例数据的空状态

未连接 GitHub 时，RoboPaper 是一个真正的空库，不会塞入演示论文、分类或标签。这样做的好处是不会让用户误以为示例数据是自己的；代价是第一次使用必须先完成连接，空状态会显得比较“冷”。

## 功能清单

如果把上面的内容压缩成一张功能表：

**文献入库**

- 上传本地 PDF，预览并确认元数据；
- 从 arXiv URL / PDF URL / ID / 版本号导入；
- 自动识别标题、作者、摘要、年份、arXiv ID；
- 同一篇论文支持更新到新版本，保留个人数据。

**组织**

- 多级分类，支持新建、重命名、修改父级、删除；
- 标签的创建、重命名、改色、合并、删除；
- 一篇论文多个分类、多个标签；
- 重要程度 1–5 星、阅读状态、Markdown 笔记；
- 批量加分类/标签、批量改状态；
- 拖拽移动论文，Shift 拖拽追加分类；
- 论文/分类重命名时自动移动 PDF。

**检索**

- 全局 `Cmd/Ctrl + K` 搜索；
- 按标题、作者、分类、标签、arXiv ID、DOI 搜索；
- 表格列排序、列筛选、分页、列宽调整；
- 分类 + 标签 + 重要程度 + 状态组合筛选；
- Inbox、Recently added、Recently read 三个虚拟视图。

**阅读**

- PDF 翻页、缩放、适合页宽、旋转；
- 目录、缩略图、文本搜索；
- 文本选择和复制；
- Auto / Original / Night / Sepia 页面颜色；
- 阅读进度、页码、缩放和旋转状态保存；
- 右侧 Inspector、可拖动分割、窄屏抽屉；
- 原始 PDF 下载。

**同步与安全**

- 细粒度 PAT 连接私有仓库；
- 浏览器直连 GitHub REST / Git Database API；
- 每次修改一个 commit，非强制推进；
- 冲突检测、重读、重试；
- 阅读位置空闲 20 秒自动保存；
- Disconnect 清理凭据和缓存；
- 无 CDN、无第三方分析脚本、不渲染用户 HTML。

**导出与适配**

- 导出 JSON 快照；
- 导出 BibTeX；
- 亮色/暗色/跟随系统；
- 桌面端可调整侧栏和阅读布局；
- 窄屏适配；
- 空库和断开连接状态。

## 怎么开始用

1. 打开 [robopaper.github.io](https://robopaper.github.io/)；
2. 在 GitHub 创建一个 fine-grained PAT，资源所有者选择自己的账号或组织，只勾选 `paper-library` 仓库；
3. 权限只需要 **Contents: Read and write** 和 **Actions: Read and write**，Metadata 会自动只读；
4. 在 Settings 里填写仓库 `owner / repo / branch`，粘贴 token，先 **Test connection**，再 **Connect**；
5. 通过 **Add paper** 上传 PDF 或导入 arXiv；
6. 用分类、标签和阅读状态建立自己的文献库。

更完整的操作说明在 [User Guide](https://github.com/RoboPaper/robopaper.github.io/blob/main/docs/USER_GUIDE.md)。

## 最后

RoboPaper 的核心并不是“又做了一个论文网站”，而是尝试回答一个问题：

> 如果不想维护服务器，也不想把论文交给第三方服务，能不能用 Git 和一个静态网页，做出一个每天都能用的文献管理与阅读工具？

目前的答案是：可以，但需要认真处理并发、文件路径、认证和 PDF 这些“不性感”的细节。GitHub 提供了可靠的存储和版本历史，React 和 EmbedPDF 提供了足够好的交互，剩下的工作就是把它们组织成一个不别扭的工作流。

项目还在持续迭代。下一步想补的是更细的阅读标注、更自然的移动端操作，以及在不牺牲隐私的前提下改善大库的检索体验。

- 在线体验：[https://robopaper.github.io](https://robopaper.github.io)
- 前端仓库：[https://github.com/RoboPaper/robopaper.github.io](https://github.com/RoboPaper/robopaper.github.io)
- 用户指南：[docs/USER_GUIDE.md](https://github.com/RoboPaper/robopaper.github.io/blob/main/docs/USER_GUIDE.md)
- 架构说明：[docs/ARCHITECTURE.md](https://github.com/RoboPaper/robopaper.github.io/blob/main/docs/ARCHITECTURE.md)
