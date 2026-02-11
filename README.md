# Claude Skills Catalog

**English** | [日本語](README.ja.md) | [中文](README.zh.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md)

Claude Skills ecosystem analysis.

## Table of Contents
- [Skill Anatomy](#skill-anatomy)
- [Implementation Patterns](#implementation-patterns)
- [Major Collections](#major-collections)
- [Document](#document)
- [Development & Code Tools](#development--code-tools)
- [Data & Analysis](#data--analysis)
- [Scientific & Research Tools](#scientific--research-tools)
- [Writing & Research](#writing--research)
- [Learning & Knowledge](#learning--knowledge)
- [Media & Content](#media--content)
- [Health & Life Sciences](#health--life-sciences)
- [Collaboration & Project Management](#collaboration--project-management)
- [Security & Web Testing](#security--web-testing)
- [Utility & Automation](#utility--automation)
- [References](#references)


## Skill Anatomy

A skill is a folder with a `SKILL.md` at its root. The `SKILL.md` has YAML frontmatter and markdown instructions.

```yaml
---
name: my-skill
description: What this skill does and when to use it
---

# Instructions Claude follows when this skill is active
```

Skills can optionally include `rules/`, `scripts/`, `assets/`, and reference files alongside SKILL.md.

## Implementation Patterns

- **Manifest-only** - SKILL.md alone. The entire skill is prompt engineering in a single file. For behavioral guidance, coding conventions, workflow checklists.
- **Rule-based** - SKILL.md as manifest + `rules/*.md` for modular instruction sets. For large domains where loading everything at once is wasteful.
- **Script-backed** - SKILL.md + executable scripts (Python, Node, Bash). For binary file manipulation, external tool execution, or heavy computations.
- **Agent-orchestration** - Skills that dispatch and coordinate subagents for parallel or sequential workflows.
- **Integration-driven** - Skills wrapping external APIs, MCP servers, or CLI tools. Often includes auth setup and API-specific error handling.


## Major Collections

- [anthropics/skills](https://github.com/anthropics/skills) - Official. Document skills (docx, pdf, pptx, xlsx), creative/design, development (webapp-testing, web-artifacts-builder), enterprise (internal-comms). The reference implementation for skill structure.
- [obra/superpowers](https://github.com/obra/superpowers) - 14 skills focused on development workflow. TDD, systematic debugging, git worktrees, code review, plan writing, agent orchestration.
- [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) - 65+ skills across 12 categories. Full-stack coverage (React, NestJS, Python, DevOps). 9 project workflow commands, 365+ reference files, Jira/Confluence integration.
- [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - 125+ skills for scientific computing. Bioinformatics, cheminformatics, clinical research, ML. Integrates with PubMed, ChEMBL, UniProt, RDKit, Scanpy.
- [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) - 15 skills across 4 plugins: engineering workflow, code operations, productivity, visual documentation. Notable for token efficiency (90-99% reduction via local Python execution).


## Document

- [docx](https://github.com/anthropics/skills/tree/main/skills/docx) - Create, edit, analyze Word docs with tracked changes, comments, formatting. `script-backed`
- [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf) - Extract text, tables, metadata, merge & annotate PDFs. `script-backed`
- [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx) - Read, generate, and adjust slides, layouts, templates. `script-backed`
- [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx) - Spreadsheet manipulation: formulas, charts, data transformations. `script-backed`
- [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill/tree/main) - Generate polished presentations using the Reveal.js HTML presentation framework. `script-backed`


## Development & Code Tools

- [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) - Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using React, Tailwind CSS, shadcn/ui. `script-backed`
- [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) - Use when implementing any feature or bugfix, before writing implementation code. `manifest-only`
- [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/) - Creates isolated git worktrees with smart directory selection and safety verification. `manifest-only`
- [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) - Guides completion of development work by presenting clear options and handling chosen workflow. `manifest-only`
- [pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill) - Design comprehensive test cases using PICT (Pairwise Independent Combinatorial Testing). `script-backed`
- [aws-skills](https://github.com/zxkane/aws-skills) - AWS development with CDK best practices, cost optimization MCP servers, and serverless/event-driven architecture patterns. `integration-driven`
- [claude-starter](https://github.com/raintree-technology/claude-starter) - Production-ready Claude Code configuration template with 40 auto-activating skills across 8 domains, TOON format support. `rule-based`
- [move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill) - Analyzes Move language packages against the official Move Book Code Quality Checklist for Move 2024 Edition compliance. `rule-based`
- [claude-code-terminal-title](https://github.com/bluzername/claude-code-terminal-title) - Gives each Claude Code terminal window a dynamic title describing the work being done. `manifest-only`
- [charles-proxy-extract](https://github.com/wannabehero/charles-proxy-extract-skill) - Extract and analyze HTTP traffic from Charles Proxy session files. `script-backed`
- [plugin-authoring](https://github.com/ivan-magda/claude-code-plugin-template/tree/main/plugins/plugin-development/skills/plugin-authoring) - Ambient guidance for creating, modifying, and debugging Claude Code plugins with schemas, templates, validation workflows. `manifest-only`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 65 full-stack development skills with progressive disclosure, covering React, NestJS, Python, DevOps, and 30+ frameworks. `rule-based`
- [jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules) - Delegate coding tasks to Google Jules AI agent for async bug fixes, documentation, tests, and feature implementation. `integration-driven`
- [hashicorp-agent-skills](https://github.com/hashicorp/agent-skills) - HashiCorp-maintained Claude skills for Terraform workflows and infrastructure automation. `integration-driven`


## Data & Analysis

- [root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing) - Use when errors occur deep in execution and you need to trace back to find the original trigger. `manifest-only`
- [csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) - Automatically analyzes CSVs: columns, distributions, missing data, correlations. `script-backed`
- [postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) - Execute safe read-only SQL queries against PostgreSQL databases with multi-connection support. `integration-driven`


## Scientific & Research Tools

- [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - 125+ scientific skills for bioinformatics, cheminformatics, clinical research, and machine learning. `rule-based`
- [materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) - Computational materials science: numerical stability, time-stepping, linear solvers, mesh generation, simulation validation. `manifest-only`
- [deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research) - Execute autonomous multi-step research using Gemini Deep Research Agent for market analysis, competitive landscaping, and literature reviews. `integration-driven`
- [manus](https://github.com/sanjay3290/ai-skills/tree/main/skills/manus) - Delegate complex tasks to Manus AI agent for deep research, market analysis, product comparisons, and comprehensive report generation. `integration-driven`


## Writing & Research

- [article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) - Extract full article text and metadata from web pages. `script-backed`
- [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) - Assists in writing high-quality content by conducting research, adding citations, improving hooks, iterating on outlines. `manifest-only`
- [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms) - Create internal communications (status reports, leadership updates, company newsletters, FAQs, incident reports). `manifest-only`
- [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming) - Transform rough ideas into fully-formed designs through structured questioning and alternative exploration. `manifest-only`
- [family-history-research](https://github.com/emaynard/claude-family-history-research-skill) - Provides assistance with planning family history and genealogy research projects. `manifest-only`


## Learning & Knowledge

- [tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry) - Interlink and summarize related documents into knowledge networks. `manifest-only`
- [ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next) - Iterate on what to build or learn next, based on feedback loops. `manifest-only`


## Media & Content

- [youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) - Fetch transcripts from YouTube videos and prepare summaries. `script-backed`
- [video-downloader](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/video-downloader) - Downloads videos from YouTube and other platforms for offline viewing, editing, or archival. `script-backed`
- [image-enhancer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/image-enhancer) - Improves the quality of images, especially screenshots. `script-backed`
- [imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) - Generate images using Google Gemini's image generation API for UI mockups, icons, and visual assets. `integration-driven`
- [claude-epub-skill](https://github.com/smerchek/claude-epub-skill) - Convert markdown documents, chat summaries, or research reports into a downloadable epub file. `script-backed`
- [video-prompting-skill](https://github.com/Square-Zero-Labs/video-prompting-skill) - Draft and refine prompts for video generation models (LTX-2, Sora, Veo 3, etc.). `manifest-only`


## Health & Life Sciences

- [claude-ally-health](https://github.com/huifer/Claude-Ally-Health) - Analyze medical reports, track health metrics, and provide personalized wellness suggestions. `manifest-only`


## Collaboration & Project Management

- [git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing) - Automate git operations and repository interactions. `manifest-only`
- [linear-claude-skill](https://github.com/wrsmith108/linear-claude-skill) - Manage Linear issues, projects, and teams with MCP tools, SDK scripts, and GraphQL fallbacks. `integration-driven`
- [linear-cli-skill](https://github.com/Valian/linear-cli-skill) - Teaches Claude how to use linear-CLI, meant to replace linear MCP. `integration-driven`
- [meeting-insights-analyzer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/meeting-insights-analyzer/) - Transforms meeting transcripts into actionable insights about communication patterns. `script-backed`
- [review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing) - Evaluate code implementation plans and align with specs. `manifest-only`
- [test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing) - Detect failing tests and propose patches or fixes. `manifest-only`
- [plannotator](https://github.com/backnotprop/plannotator) - Interactive plan review UI for Claude Code with visual annotation, offline sharing, and Obsidian/Bear integration. `script-backed`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 9 project workflow commands (discovery, planning, execution, retrospectives) with Jira/Confluence integration. `rule-based`
- [outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline) - Search, read, create, and manage documents in Outline wiki instances (cloud or self-hosted). `integration-driven`
- [google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills) - Suite of Google Workspace integrations: Gmail, Calendar, Chat, Docs, Sheets, Slides, and Drive. `integration-driven`


## Security & Web Testing

- [defense-in-depth](https://github.com/obra/superpowers/blob/main/skills/defense-in-depth) - Implement multi-layered testing and security best practices. `manifest-only`
- [ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) - Integrate Claude with FFUF (fuzzing) and analyze results for vulnerabilities. `integration-driven`
- [owasp-security](https://github.com/agamm/claude-code-owasp) - OWASP Top 10:2025, ASVS 5.0, and Agentic AI security with code review checklists and secure patterns for 20+ languages. `rule-based`
- [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging) - Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes. `manifest-only`
- [Trail of Bits Security Skills](https://github.com/trailofbits/skills) - Security skills for static analysis with CodeQL/Semgrep, variant analysis, code auditing, and fix verification. `rule-based`
- [varlock-claude-skill](https://github.com/wrsmith108/varlock-claude-skill) - Secure environment variable management ensuring secrets never appear in Claude sessions, terminals, logs, or git commits. `manifest-only`
- [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) - Toolkit for interacting with and testing local web applications using Playwright. `script-backed`


## Utility & Automation

- [file-organizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) - Intelligently organizes files and folders across your computer. `script-backed`
- [invoice-organizer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/invoice-organizer/SKILL.md) - Automatically organizes invoices and receipts for tax preparation. `script-backed`
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - Template / helper to build new Claude skills. `manifest-only`
- [template-skill](https://github.com/anthropics/skills/tree/main/template) - Minimal skeleton for a new skill project structure. `manifest-only`
- [agentfund-mcp](https://github.com/RioTheGreat-ai/agentfund-mcp) - Crowdfunding for AI agents. Milestone-based escrow on Base chain for proposals, project tracking, and payments. `integration-driven`
- [pinme](https://github.com/glitternetwork/skills/tree/main/pinme) - Zero-config frontend deployment tool. No servers, no accounts, no setup. `script-backed`


## References

- [Agent Skills specification](http://agentskills.io)
- [Creating custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [anthropics/skills template](https://github.com/anthropics/skills/tree/main/template)
- [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) (source)
