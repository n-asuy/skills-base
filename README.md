# Claude Skills Catalog

Claude Skills ecosystem analysis. Based on [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills).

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

### Manifest-only

SKILL.md alone. No scripts, no rules directory. The entire skill is prompt engineering in a single file.

**Examples**: [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator), [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming), [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms)

**When to use**: Behavioral guidance, coding conventions, workflow checklists. No external tooling needed.

### Rule-based

SKILL.md as manifest + `rules/*.md` for modular instruction sets. Each rule file has its own frontmatter and tags.

**Examples**: [remotion-best-practices](https://github.com/remotion-dev/remotion) (32 rule files), [owasp-security](https://github.com/agamm/claude-code-owasp)

**When to use**: Large domains where loading everything at once is wasteful. Rules are selectively loaded by tag or relevance.

### Script-backed

SKILL.md + executable scripts (Python, Node, Bash) that Claude invokes during the skill.

**Examples**: [docx](https://github.com/anthropics/skills/tree/main/skills/docx), [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf), [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx), [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx)

**When to use**: Tasks requiring binary file manipulation, external tool execution, or computations that shouldn't be done in-context.

### Agent-orchestration

Skills designed to dispatch and coordinate subagents for parallel or sequential workflows.

**Examples**: [dispatching-parallel-agents](https://github.com/obra/superpowers/tree/main/skills/dispatching-parallel-agents), [subagent-driven-development](https://github.com/obra/superpowers/tree/main/skills/subagent-driven-development)

**When to use**: Complex multi-step tasks where specialized agents handle different aspects concurrently.

### Integration-driven

Skills that wrap external APIs, MCP servers, or CLI tools.

**Examples**: [aws-skills](https://github.com/zxkane/aws-skills), [linear-claude-skill](https://github.com/wrsmith108/linear-claude-skill), [hashicorp-agent-skills](https://github.com/hashicorp/agent-skills)

**When to use**: Bridging Claude to external services. Often includes auth setup and API-specific error handling.

## Major Collections

### [anthropics/skills](https://github.com/anthropics/skills) (Official)

Document skills (docx, pdf, pptx, xlsx), creative/design, development (webapp-testing, web-artifacts-builder), enterprise (internal-comms). The reference implementation for skill structure.

### [obra/superpowers](https://github.com/obra/superpowers)

14 skills focused on development workflow. TDD, systematic debugging, git worktrees, code review, plan writing, agent orchestration. Opinionated about process; each skill encodes a specific methodology.

### [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills)

65+ skills across 12 categories. Full-stack coverage (React, NestJS, Python, DevOps). Context-aware activation based on mention keywords. 9 project workflow commands, 365+ reference files. Also has Jira/Confluence integration.

### [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills)

125+ skills for scientific computing. Bioinformatics, cheminformatics, clinical research, ML. Integrates with scientific databases (PubMed, ChEMBL, UniProt) and Python packages (RDKit, Scanpy).

### [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace)

15 skills across 4 plugins: engineering workflow, code operations, productivity, visual documentation. Notable for token efficiency (90-99% reduction via local Python execution).

## Skills by Category

### Document

| Skill | Source | Pattern |
|-------|--------|---------|
| [docx](https://github.com/anthropics/skills/tree/main/skills/docx) | anthropics | script-backed |
| [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf) | anthropics | script-backed |
| [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx) | anthropics | script-backed |
| [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx) | anthropics | script-backed |
| [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill/tree/main) | ryanbbrown | script-backed |

### Development & Code Tools

| Skill | Source | Pattern |
|-------|--------|---------|
| [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) | anthropics | script-backed |
| [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) | obra | manifest-only |
| [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/) | obra | manifest-only |
| [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) | obra | manifest-only |
| [pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill) | omkamal | script-backed |
| [aws-skills](https://github.com/zxkane/aws-skills) | zxkane | integration-driven |
| [claude-starter](https://github.com/raintree-technology/claude-starter) | raintree-technology | rule-based |
| [move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill) | 1NickPappas | rule-based |
| [claude-code-terminal-title](https://github.com/bluzername/claude-code-terminal-title) | bluzername | manifest-only |
| [charles-proxy-extract](https://github.com/wannabehero/charles-proxy-extract-skill) | wannabehero | script-backed |
| [plugin-authoring](https://github.com/ivan-magda/claude-code-plugin-template/tree/main/plugins/plugin-development/skills/plugin-authoring) | ivan-magda | manifest-only |
| [claude-skills](https://github.com/jeffallan/claude-skills) | jeffallan | rule-based |
| [jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules) | sanjay3290 | integration-driven |
| [hashicorp-agent-skills](https://github.com/hashicorp/agent-skills) | hashicorp | integration-driven |

### Data & Analysis

| Skill | Source | Pattern |
|-------|--------|---------|
| [root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing) | obra | manifest-only |
| [csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) | coffeefuelbump | script-backed |
| [postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) | sanjay3290 | integration-driven |

### Scientific & Research Tools

| Skill | Source | Pattern |
|-------|--------|---------|
| [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) | K-Dense-AI | rule-based |
| [materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) | HeshamFS | manifest-only |
| [deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research) | sanjay3290 | integration-driven |
| [manus](https://github.com/sanjay3290/ai-skills/tree/main/skills/manus) | sanjay3290 | integration-driven |

### Writing & Research

| Skill | Source | Pattern |
|-------|--------|---------|
| [article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) | michalparkola | script-backed |
| [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) | ComposioHQ | manifest-only |
| [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms) | anthropics | manifest-only |
| [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming) | obra | manifest-only |
| [family-history-research](https://github.com/emaynard/claude-family-history-research-skill) | emaynard | manifest-only |

### Learning & Knowledge

| Skill | Source | Pattern |
|-------|--------|---------|
| [tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry) | michalparkola | manifest-only |
| [ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next) | michalparkola | manifest-only |

### Media & Content

| Skill | Source | Pattern |
|-------|--------|---------|
| [youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) | michalparkola | script-backed |
| [video-downloader](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/video-downloader) | ComposioHQ | script-backed |
| [image-enhancer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/image-enhancer) | ComposioHQ | script-backed |
| [imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) | sanjay3290 | integration-driven |
| [claude-epub-skill](https://github.com/smerchek/claude-epub-skill) | smerchek | script-backed |
| [video-prompting-skill](https://github.com/Square-Zero-Labs/video-prompting-skill) | Square-Zero-Labs | manifest-only |

### Health & Life Sciences

| Skill | Source | Pattern |
|-------|--------|---------|
| [claude-ally-health](https://github.com/huifer/Claude-Ally-Health) | huifer | manifest-only |

### Collaboration & Project Management

| Skill | Source | Pattern |
|-------|--------|---------|
| [git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing) | mhattingpete | manifest-only |
| [linear-claude-skill](https://github.com/wrsmith108/linear-claude-skill) | wrsmith108 | integration-driven |
| [linear-cli-skill](https://github.com/Valian/linear-cli-skill) | Valian | integration-driven |
| [meeting-insights-analyzer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/meeting-insights-analyzer/) | ComposioHQ | script-backed |
| [review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing) | mhattingpete | manifest-only |
| [test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing) | mhattingpete | manifest-only |
| [plannotator](https://github.com/backnotprop/plannotator) | backnotprop | script-backed |
| [claude-skills](https://github.com/jeffallan/claude-skills) | jeffallan | rule-based |
| [outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline) | sanjay3290 | integration-driven |
| [google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills) | sanjay3290 | integration-driven |

### Security & Web Testing

| Skill | Source | Pattern |
|-------|--------|---------|
| [defense-in-depth](https://github.com/obra/superpowers/blob/main/skills/defense-in-depth) | obra | manifest-only |
| [ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) | jthack | integration-driven |
| [owasp-security](https://github.com/agamm/claude-code-owasp) | agamm | rule-based |
| [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging) | obra | manifest-only |
| [Trail of Bits Security Skills](https://github.com/trailofbits/skills) | trailofbits | rule-based |
| [varlock-claude-skill](https://github.com/wrsmith108/varlock-claude-skill) | wrsmith108 | manifest-only |
| [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) | anthropics | script-backed |

### Utility & Automation

| Skill | Source | Pattern |
|-------|--------|---------|
| [file-organizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) | ComposioHQ | script-backed |
| [invoice-organizer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/invoice-organizer/SKILL.md) | ComposioHQ | script-backed |
| [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | anthropics | manifest-only |
| [template-skill](https://github.com/anthropics/skills/tree/main/template) | anthropics | manifest-only |
| [agentfund-mcp](https://github.com/RioTheGreat-ai/agentfund-mcp) | RioTheGreat-ai | integration-driven |
| [pinme](https://github.com/glitternetwork/skills/tree/main/pinme) | glitternetwork | script-backed |

## References

- [Agent Skills specification](http://agentskills.io)
- [Creating custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [anthropics/skills template](https://github.com/anthropics/skills/tree/main/template)
- [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) (source)
