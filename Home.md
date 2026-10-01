# Niko Buddy v2.14.1 · 文档导航

> 完整产品文档托管在 **GitHub Pages 文档站**，本 Wiki 仅作索引入口，不含正文。

**Niko Buddy v2.14.1** 是面向 200 万～300 万字长篇小说的**记忆型 AI 写作桌面系统（写作工作区）**：
写前自动提取上下文 → 写后自动沉淀章节记忆 → 图谱追踪关系 → 审查防止崩坏 → 人工确认定稿。

## 📖 完整文档（主文档面）

👉 **[smith-106.github.io/niko-buddy](https://smith-106.github.io/niko-buddy/)**
—— 含全文搜索、侧边栏导航与 28 篇产品 / 技术文档。

## 快速导航（分区卡片）

### 🧩 功能（21 篇）

- [记忆系统](https://smith-106.github.io/niko-buddy/features/memory/)
- [互动影游](https://smith-106.github.io/niko-buddy/features/interactive-film/)
- [同人模式](https://smith-106.github.io/niko-buddy/features/fanfic-mode/)
- [翻译工作台](https://smith-106.github.io/niko-buddy/features/translation/)
- [封面生成](https://smith-106.github.io/niko-buddy/features/cover/)
- [项目医生](https://smith-106.github.io/niko-buddy/features/project-doctor/)
- [角色灵魂](https://smith-106.github.io/niko-buddy/features/character-soul/)
- [拆书库](https://smith-106.github.io/niko-buddy/features/book-analysis/)
- [审查系统](https://smith-106.github.io/niko-buddy/features/review/)
- [连续性引擎](https://smith-106.github.io/niko-buddy/features/continuity-engine/)
- [图谱](https://smith-106.github.io/niko-buddy/features/graph/)
- [写作工作区](https://smith-106.github.io/niko-buddy/features/writing-workspace/)
- [资料来源](https://smith-106.github.io/niko-buddy/features/sources/)
- [剧情搜索](https://smith-106.github.io/niko-buddy/features/search/)
- [连贯性检查](https://smith-106.github.io/niko-buddy/features/lint/)
- [设置](https://smith-106.github.io/niko-buddy/features/settings/)
- [回收站](https://smith-106.github.io/niko-buddy/features/trash/)
- [技能库](https://smith-106.github.io/niko-buddy/features/skill-library/)
- [故事推演](https://smith-106.github.io/niko-buddy/features/story-simulation/)
- [备份与导出](https://smith-106.github.io/niko-buddy/features/backup-export/)
- [Canon 编辑器](https://smith-106.github.io/niko-buddy/features/canon-editor/)

### 🛠 开发（3 篇）

- [架构概览](https://smith-106.github.io/niko-buddy/dev/architecture/)
- [核心概念](https://smith-106.github.io/niko-buddy/dev/concepts/)
- [本地构建](https://smith-106.github.io/niko-buddy/dev/build/)

### 🚀 发布

- [下载安装](https://smith-106.github.io/niko-buddy/download/)（文档站发布页）
- [GitHub Releases 下载](https://github.com/Smith-106/niko-buddy/releases)

### ✅ 验收（环境验证）

- [快速开始](https://smith-106.github.io/niko-buddy/quickstart/)（搭建并验证写作工作区可用）
- [项目概览 / 首页](https://smith-106.github.io/niko-buddy/)

## 仓库

- [Releases 下载](https://github.com/Smith-106/niko-buddy/releases)
- [Issues 反馈](https://github.com/Smith-106/niko-buddy/issues)
- [源码仓库](https://github.com/Smith-106/niko-buddy)

## 🆕 v2.14.1 更新（2026-10-01，stable Latest）

> 发布语义：stable Latest（验证通过已提升；GitHub Releases 唯一 stable 最新版）。下载见 [GitHub Releases](https://github.com/Smith-106/niko-buddy/releases) 与[文档站下载页](https://smith-106.github.io/niko-buddy/download/)。

- 九轮评估整改链（R8→R14）：wish 全 i18n、per-project journal TTL 单源、en 零 CJK、违规码仅机读；R10（8.0）→ R14（六维全 10）
- 依赖审计门归零：npm audit fix 清除 1 high（brace-expansion）+ dompurify + hono 漏洞
- 验证：tsc 0 错误；eslint 0 错误；boundaries 4/4；全量测试 14439 通过

## 🆕 v2.7.8 更新（2026-09-06，notes-only）

> 安装包资产沿用 v2.7.7；源码 tip 已含 64 号实施三轴 20 缺口全部能力。

- 互动影游（节点图 + 情感评估 + ink/HTML 导出 + Play 崩溃续玩）
- 同人四模式 + 正典合并导入器（Draft-first）
- 翻译工作台（术语表驱动 + 分段续跑复用预算机）
- 封面生成（aspect 表驱动 + provider 端口注入 + 幂等）
- Webhook 守护（HMAC 签名 + 边沿通知）
- 项目医生（6 基础 + 3 形态诊断）
- 检索增强（RAG 注入审计 12/12 覆盖 / FTS5 bigram / 查询分解 / multi-query RRF / 分支正史绑定）
