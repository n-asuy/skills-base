# Claude Skills 目录

[English](README.md) | [日本語](README.ja.md) | **中文** | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md)

Claude Skills 生态系统分析。

## 目录
- [Skill 结构](#skill-结构)
- [实现模式](#实现模式)
- [主要合集](#主要合集)
- [文档](#文档)
- [开发与代码工具](#开发与代码工具)
- [数据与分析](#数据与分析)
- [科学与研究工具](#科学与研究工具)
- [写作与研究](#写作与研究)
- [学习与知识](#学习与知识)
- [媒体与内容](#媒体与内容)
- [健康与生命科学](#健康与生命科学)
- [协作与项目管理](#协作与项目管理)
- [安全与 Web 测试](#安全与-web-测试)
- [实用工具与自动化](#实用工具与自动化)
- [参考资料](#参考资料)


## Skill 结构

Skill 是一个根目录下包含 `SKILL.md` 的文件夹。`SKILL.md` 由 YAML frontmatter 和 Markdown 指令组成。

```yaml
---
name: my-skill
description: 此 skill 的功能及使用场景
---

# 此 skill 激活时 Claude 遵循的指令
```

可选择性地在 SKILL.md 同级目录放置 `rules/`、`scripts/`、`assets/` 及参考文件。

## 实现模式

- **Manifest-only** - 仅 SKILL.md。整个 skill 是单文件中的提示工程。适用于行为指南、编码规范、工作流检查清单。
- **Rule-based** - SKILL.md 作为清单 + `rules/*.md` 提供模块化指令集。适用于一次性加载全部内容效率低下的大型领域。
- **Script-backed** - SKILL.md + 可执行脚本（Python、Node、Bash）。适用于二进制文件操作、外部工具执行或重度计算。
- **Agent-orchestration** - 为并行或顺序工作流调度和协调子代理的 skill。
- **Integration-driven** - 封装外部 API、MCP 服务器或 CLI 工具的 skill。通常包含认证设置和 API 特定的错误处理。


## 主要合集

- [anthropics/skills](https://github.com/anthropics/skills) - 官方。文档 skill（docx、pdf、pptx、xlsx）、创意/设计、开发（webapp-testing、web-artifacts-builder）、企业（internal-comms）。Skill 结构的参考实现。
- [obra/superpowers](https://github.com/obra/superpowers) - 聚焦开发工作流的 14 个 skill。TDD、系统化调试、git worktrees、代码审查、计划编写、代理编排。
- [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) - 横跨 12 个类别的 65+ skill。全栈覆盖（React、NestJS、Python、DevOps）。9 个项目工作流命令、365+ 参考文件、Jira/Confluence 集成。
- [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - 科学计算领域 125+ skill。生物信息学、化学信息学、临床研究、ML。集成 PubMed、ChEMBL、UniProt、RDKit、Scanpy。
- [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) - 跨 4 个插件的 15 个 skill：工程工作流、代码操作、生产力、可视化文档。以通过本地 Python 执行实现 token 效率（减少 90-99%）著称。


## 文档

- [docx](https://github.com/anthropics/skills/tree/main/skills/docx) - 创建、编辑、分析 Word 文档，支持修订追踪、批注、格式设置。`script-backed`
- [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf) - 提取文本、表格、元数据，合并和注释 PDF。`script-backed`
- [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx) - 读取、生成和调整幻灯片、布局、模板。`script-backed`
- [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx) - 电子表格操作：公式、图表、数据转换。`script-backed`
- [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill/tree/main) - 使用 Reveal.js HTML 演示框架生成精美演示文稿。`script-backed`


## 开发与代码工具

- [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) - 使用 React、Tailwind CSS、shadcn/ui 创建精细的多组件 claude.ai HTML 工件的工具套件。`script-backed`
- [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) - 实现功能或修复 bug 时，在编写实现代码之前使用。`manifest-only`
- [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/) - 通过智能目录选择和安全验证创建隔离的 git worktree。`manifest-only`
- [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) - 通过呈现明确选项和处理所选工作流来指导完成开发工作。`manifest-only`
- [pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill) - 使用 PICT（成对独立组合测试）设计全面的测试用例。`script-backed`
- [aws-skills](https://github.com/zxkane/aws-skills) - 基于 CDK 最佳实践、成本优化 MCP 服务器和无服务器/事件驱动架构模式的 AWS 开发。`integration-driven`
- [claude-starter](https://github.com/raintree-technology/claude-starter) - 包含 8 个领域 40 个自动激活 skill 的生产就绪 Claude Code 配置模板，支持 TOON 格式。`rule-based`
- [move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill) - 根据官方 Move Book 代码质量检查清单分析 Move 语言包的 Move 2024 Edition 合规性。`rule-based`
- [claude-code-terminal-title](https://github.com/bluzername/claude-code-terminal-title) - 为每个 Claude Code 终端窗口赋予描述当前工作的动态标题。`manifest-only`
- [charles-proxy-extract](https://github.com/wannabehero/charles-proxy-extract-skill) - 从 Charles Proxy 会话文件中提取和分析 HTTP 流量。`script-backed`
- [plugin-authoring](https://github.com/ivan-magda/claude-code-plugin-template/tree/main/plugins/plugin-development/skills/plugin-authoring) - 通过模式、模板、验证工作流提供 Claude Code 插件创建、修改和调试的环境指导。`manifest-only`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 65 个渐进式披露的全栈开发 skill，涵盖 React、NestJS、Python、DevOps 及 30+ 框架。`rule-based`
- [jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules) - 将编码任务委托给 Google Jules AI 代理，用于异步 bug 修复、文档、测试和功能实现。`integration-driven`
- [hashicorp-agent-skills](https://github.com/hashicorp/agent-skills) - HashiCorp 官方维护的 Terraform 工作流和基础设施自动化 Claude skill。`integration-driven`


## 数据与分析

- [root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing) - 当错误发生在执行深处且需要追溯到原始触发器时使用。`manifest-only`
- [csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) - 自动分析 CSV：列、分布、缺失数据、相关性。`script-backed`
- [postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) - 对 PostgreSQL 数据库执行安全的只读 SQL 查询，支持多连接。`integration-driven`


## 科学与研究工具

- [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - 生物信息学、化学信息学、临床研究和机器学习领域 125+ 科学 skill。`rule-based`
- [materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) - 计算材料科学：数值稳定性、时间步进、线性求解器、网格生成、仿真验证。`manifest-only`
- [deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research) - 使用 Gemini Deep Research Agent 执行自主多步骤研究，用于市场分析、竞争格局和文献综述。`integration-driven`
- [manus](https://github.com/sanjay3290/ai-skills/tree/main/skills/manus) - 将复杂任务委托给 Manus AI 代理，用于深度研究、市场分析、产品对比和综合报告生成。`integration-driven`


## 写作与研究

- [article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) - 从网页中提取完整文章文本和元数据。`script-backed`
- [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) - 通过研究、添加引用、改进开头、迭代大纲来协助撰写高质量内容。`manifest-only`
- [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms) - 创建内部沟通文档（状态报告、领导层更新、公司通讯、FAQ、事件报告）。`manifest-only`
- [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming) - 通过结构化提问和替代方案探索，将粗略想法转化为完整设计。`manifest-only`
- [family-history-research](https://github.com/emaynard/claude-family-history-research-skill) - 提供家族史和家谱研究项目规划协助。`manifest-only`


## 学习与知识

- [tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry) - 将相关文档互联并汇总为知识网络。`manifest-only`
- [ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next) - 基于反馈循环迭代确定下一步构建或学习的内容。`manifest-only`


## 媒体与内容

- [youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) - 获取 YouTube 视频字幕并生成摘要。`script-backed`
- [video-downloader](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/video-downloader) - 从 YouTube 等平台下载视频，用于离线观看、编辑或存档。`script-backed`
- [image-enhancer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/image-enhancer) - 提升图像（尤其是截图）质量。`script-backed`
- [imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) - 使用 Google Gemini 图像生成 API 生成 UI 模型、图标和视觉资产。`integration-driven`
- [claude-epub-skill](https://github.com/smerchek/claude-epub-skill) - 将 Markdown 文档、聊天摘要或研究报告转换为可下载的 epub 文件。`script-backed`
- [video-prompting-skill](https://github.com/Square-Zero-Labs/video-prompting-skill) - 为视频生成模型（LTX-2、Sora、Veo 3 等）起草和优化提示词。`manifest-only`


## 健康与生命科学

- [claude-ally-health](https://github.com/huifer/Claude-Ally-Health) - 分析医疗报告、跟踪健康指标、提供个性化健康建议。`manifest-only`


## 协作与项目管理

- [git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing) - 自动化 git 操作和仓库交互。`manifest-only`
- [linear-claude-skill](https://github.com/wrsmith108/linear-claude-skill) - 通过 MCP 工具、SDK 脚本和 GraphQL 回退管理 Linear 议题、项目和团队。`integration-driven`
- [linear-cli-skill](https://github.com/Valian/linear-cli-skill) - 教 Claude 使用 linear-CLI，旨在替代 Linear MCP。`integration-driven`
- [meeting-insights-analyzer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/meeting-insights-analyzer/) - 将会议记录转化为关于沟通模式的可操作洞察。`script-backed`
- [review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing) - 评估代码实现计划并与规范对齐。`manifest-only`
- [test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing) - 检测失败的测试并提出补丁或修复方案。`manifest-only`
- [plannotator](https://github.com/backnotprop/plannotator) - 带可视化注释、离线共享和 Obsidian/Bear 集成的 Claude Code 交互式计划审查 UI。`script-backed`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 9 个项目工作流命令（发现、规划、执行、回顾），集成 Jira/Confluence。`rule-based`
- [outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline) - 在 Outline wiki 实例（云端或自托管）中搜索、阅读、创建和管理文档。`integration-driven`
- [google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills) - Google Workspace 集成套件：Gmail、日历、聊天、文档、表格、幻灯片和云端硬盘。`integration-driven`


## 安全与 Web 测试

- [defense-in-depth](https://github.com/obra/superpowers/blob/main/skills/defense-in-depth) - 实施多层测试和安全最佳实践。`manifest-only`
- [ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) - 将 Claude 与 FFUF（模糊测试）集成并分析漏洞结果。`integration-driven`
- [owasp-security](https://github.com/agamm/claude-code-owasp) - OWASP Top 10:2025、ASVS 5.0 和 Agentic AI 安全。20+ 语言的代码审查清单和安全模式。`rule-based`
- [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging) - 遇到 bug、测试失败或意外行为时，在提出修复方案之前使用。`manifest-only`
- [Trail of Bits Security Skills](https://github.com/trailofbits/skills) - 使用 CodeQL/Semgrep 进行静态分析、变体分析、代码审计和修复验证的安全 skill。`rule-based`
- [varlock-claude-skill](https://github.com/wrsmith108/varlock-claude-skill) - 安全的环境变量管理，确保密钥不会出现在 Claude 会话、终端、日志或 git 提交中。`manifest-only`
- [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) - 使用 Playwright 与本地 Web 应用程序交互和测试的工具包。`script-backed`


## 实用工具与自动化

- [file-organizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) - 智能整理计算机中的文件和文件夹。`script-backed`
- [invoice-organizer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/invoice-organizer/SKILL.md) - 自动整理发票和收据以备报税。`script-backed`
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - 构建新 Claude skill 的模板/助手。`manifest-only`
- [template-skill](https://github.com/anthropics/skills/tree/main/template) - 新 skill 项目结构的最小骨架。`manifest-only`
- [agentfund-mcp](https://github.com/RioTheGreat-ai/agentfund-mcp) - AI 代理众筹。Base 链上基于里程碑的托管。`integration-driven`
- [pinme](https://github.com/glitternetwork/skills/tree/main/pinme) - 零配置前端部署工具。无需服务器、无需账户、无需设置。`script-backed`


## 参考资料

- [Agent Skills specification](http://agentskills.io)
- [Creating custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [anthropics/skills template](https://github.com/anthropics/skills/tree/main/template)
- [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills)
