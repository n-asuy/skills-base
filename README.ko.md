# Claude Skills 카탈로그

[English](README.md) | [日本語](README.ja.md) | [中文](README.zh.md) | **한국어** | [Español](README.es.md) | [Français](README.fr.md)

Claude Skills 생태계 분석.

## 목차
- [Skill 구조](#skill-구조)
- [구현 패턴](#구현-패턴)
- [주요 컬렉션](#주요-컬렉션)
- [문서](#문서)
- [개발 및 코드 도구](#개발-및-코드-도구)
- [데이터 및 분석](#데이터-및-분석)
- [과학 및 연구 도구](#과학-및-연구-도구)
- [글쓰기 및 리서치](#글쓰기-및-리서치)
- [학습 및 지식](#학습-및-지식)
- [미디어 및 콘텐츠](#미디어-및-콘텐츠)
- [헬스케어 및 생명과학](#헬스케어-및-생명과학)
- [협업 및 프로젝트 관리](#협업-및-프로젝트-관리)
- [보안 및 Web 테스트](#보안-및-web-테스트)
- [유틸리티 및 자동화](#유틸리티-및-자동화)
- [참고 자료](#참고-자료)


## Skill 구조

Skill은 루트에 `SKILL.md`를 포함하는 폴더입니다. `SKILL.md`는 YAML frontmatter와 마크다운 지시문으로 구성됩니다.

```yaml
---
name: my-skill
description: 이 skill의 기능과 사용 시점
---

# 이 skill이 활성화되었을 때 Claude가 따르는 지시문
```

선택적으로 SKILL.md와 같은 레벨에 `rules/`, `scripts/`, `assets/` 및 참조 파일을 배치할 수 있습니다.

## 구현 패턴

- **Manifest-only** - SKILL.md만 사용. 전체 skill이 단일 파일의 프롬프트 엔지니어링. 행동 지침, 코딩 규칙, 워크플로 체크리스트용.
- **Rule-based** - SKILL.md를 매니페스트로 + `rules/*.md`로 모듈식 지시문 세트 구성. 모든 것을 한 번에 로드하는 것이 비효율적인 대규모 도메인용.
- **Script-backed** - SKILL.md + 실행 가능한 스크립트(Python, Node, Bash). 바이너리 파일 조작, 외부 도구 실행 또는 무거운 계산용.
- **Agent-orchestration** - 병렬 또는 순차 워크플로를 위해 서브에이전트를 디스패치하고 조정하는 skill.
- **Integration-driven** - 외부 API, MCP 서버 또는 CLI 도구를 래핑하는 skill. 인증 설정과 API 특화 에러 처리를 포함하는 경우가 많음.


## 주요 컬렉션

- [anthropics/skills](https://github.com/anthropics/skills) - 공식. 문서 skill(docx, pdf, pptx, xlsx), 크리에이티브/디자인, 개발(webapp-testing, web-artifacts-builder), 엔터프라이즈(internal-comms). Skill 구조의 레퍼런스 구현.
- [obra/superpowers](https://github.com/obra/superpowers) - 개발 워크플로에 특화된 14개 skill. TDD, 체계적 디버깅, git worktrees, 코드 리뷰, 계획 수립, 에이전트 오케스트레이션.
- [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) - 12개 카테고리에 걸친 65개 이상의 skill. 풀스택 지원(React, NestJS, Python, DevOps). 9개 프로젝트 워크플로 명령, 365개 이상의 참조 파일, Jira/Confluence 통합.
- [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - 과학 컴퓨팅을 위한 125개 이상의 skill. 생물정보학, 화학정보학, 임상 연구, ML. PubMed, ChEMBL, UniProt, RDKit, Scanpy 통합.
- [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) - 4개 플러그인에 걸친 15개 skill: 엔지니어링 워크플로, 코드 작업, 생산성, 시각적 문서화. 로컬 Python 실행을 통한 토큰 효율성(90-99% 감소)이 특징.


## 문서

- [docx](https://github.com/anthropics/skills/tree/main/skills/docx) - Word 문서 생성, 편집, 분석. 변경 추적, 주석, 서식 지원. `script-backed`
- [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf) - 텍스트, 테이블, 메타데이터 추출, PDF 병합 및 주석 추가. `script-backed`
- [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx) - 슬라이드 읽기, 생성, 레이아웃 및 템플릿 조정. `script-backed`
- [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx) - 스프레드시트 조작: 수식, 차트, 데이터 변환. `script-backed`
- [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill/tree/main) - Reveal.js HTML 프레젠테이션 프레임워크를 사용한 세련된 프레젠테이션 생성. `script-backed`


## 개발 및 코드 도구

- [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) - React, Tailwind CSS, shadcn/ui를 사용한 정교한 멀티 컴포넌트 claude.ai HTML 아티팩트 생성 도구 모음. `script-backed`
- [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) - 기능 구현이나 버그 수정 시 구현 코드 작성 전에 사용. `manifest-only`
- [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/) - 스마트 디렉토리 선택과 안전성 검증으로 격리된 git worktree 생성. `manifest-only`
- [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) - 명확한 옵션 제시와 선택된 워크플로 처리를 통한 개발 작업 완료 가이드. `manifest-only`
- [pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill) - PICT(쌍별 독립 조합 테스트)를 사용한 포괄적 테스트 케이스 설계. `script-backed`
- [aws-skills](https://github.com/zxkane/aws-skills) - CDK 모범 사례, 비용 최적화 MCP 서버, 서버리스/이벤트 드리븐 아키텍처 패턴을 통한 AWS 개발. `integration-driven`
- [claude-starter](https://github.com/raintree-technology/claude-starter) - 8개 도메인에 걸친 40개 자동 활성화 skill을 갖춘 프로덕션 레디 Claude Code 설정 템플릿, TOON 포맷 지원. `rule-based`
- [move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill) - Move 2024 Edition 준수를 위한 공식 Move Book 코드 품질 체크리스트 기반 Move 언어 패키지 분석. `rule-based`
- [claude-code-terminal-title](https://github.com/bluzername/claude-code-terminal-title) - 각 Claude Code 터미널 창에 진행 중인 작업을 설명하는 동적 제목 부여. `manifest-only`
- [charles-proxy-extract](https://github.com/wannabehero/charles-proxy-extract-skill) - Charles Proxy 세션 파일에서 HTTP 트래픽 추출 및 분석. `script-backed`
- [plugin-authoring](https://github.com/ivan-magda/claude-code-plugin-template/tree/main/plugins/plugin-development/skills/plugin-authoring) - 스키마, 템플릿, 검증 워크플로를 통한 Claude Code 플러그인 생성, 수정, 디버깅의 앰비언트 가이던스. `manifest-only`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 점진적 공개 방식의 65개 풀스택 개발 skill. React, NestJS, Python, DevOps 및 30개 이상의 프레임워크 지원. `rule-based`
- [jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules) - 비동기 버그 수정, 문서화, 테스트, 기능 구현을 위한 Google Jules AI 에이전트에 코딩 작업 위임. `integration-driven`
- [hashicorp-agent-skills](https://github.com/hashicorp/agent-skills) - HashiCorp 공식 유지보수 Terraform 워크플로 및 인프라 자동화 Claude skill. `integration-driven`


## 데이터 및 분석

- [root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing) - 실행 깊은 곳에서 에러가 발생하여 원래 트리거를 추적해야 할 때 사용. `manifest-only`
- [csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) - CSV 자동 분석: 열, 분포, 결측 데이터, 상관관계. `script-backed`
- [postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) - 다중 연결을 지원하는 PostgreSQL 데이터베이스에 대한 안전한 읽기 전용 SQL 쿼리 실행. `integration-driven`


## 과학 및 연구 도구

- [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - 생물정보학, 화학정보학, 임상 연구, 머신러닝을 위한 125개 이상의 과학 skill. `rule-based`
- [materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) - 계산 재료 과학: 수치 안정성, 시간 스테핑, 선형 솔버, 메시 생성, 시뮬레이션 검증. `manifest-only`
- [deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research) - 시장 분석, 경쟁 환경 조사, 문헌 리뷰를 위한 Gemini Deep Research Agent를 사용한 자율 다단계 리서치 실행. `integration-driven`
- [manus](https://github.com/sanjay3290/ai-skills/tree/main/skills/manus) - 심층 리서치, 시장 분석, 제품 비교, 종합 보고서 생성을 위한 Manus AI 에이전트에 복잡한 작업 위임. `integration-driven`


## 글쓰기 및 리서치

- [article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) - 웹 페이지에서 전체 기사 텍스트와 메타데이터 추출. `script-backed`
- [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) - 리서치, 인용 추가, 훅 개선, 아웃라인 반복을 통한 고품질 콘텐츠 작성 지원. `manifest-only`
- [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms) - 사내 커뮤니케이션 작성(상태 보고서, 리더십 업데이트, 사내 뉴스레터, FAQ, 인시던트 보고서). `manifest-only`
- [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming) - 구조화된 질문과 대안 탐색을 통해 거친 아이디어를 완전한 디자인으로 변환. `manifest-only`
- [family-history-research](https://github.com/emaynard/claude-family-history-research-skill) - 가족 역사 및 족보 연구 프로젝트 계획 지원. `manifest-only`


## 학습 및 지식

- [tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry) - 관련 문서를 지식 네트워크로 상호 연결하고 요약. `manifest-only`
- [ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next) - 피드백 루프를 기반으로 다음에 빌드하거나 학습할 내용 반복. `manifest-only`


## 미디어 및 콘텐츠

- [youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) - YouTube 동영상에서 자막을 가져와 요약 작성. `script-backed`
- [video-downloader](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/video-downloader) - YouTube 등 플랫폼에서 오프라인 시청, 편집 또는 아카이빙용 동영상 다운로드. `script-backed`
- [image-enhancer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/image-enhancer) - 이미지(특히 스크린샷) 품질 향상. `script-backed`
- [imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) - UI 목업, 아이콘, 시각적 에셋용 Google Gemini 이미지 생성 API를 사용한 이미지 생성. `integration-driven`
- [claude-epub-skill](https://github.com/smerchek/claude-epub-skill) - 마크다운 문서, 채팅 요약 또는 리서치 보고서를 다운로드 가능한 epub 파일로 변환. `script-backed`
- [video-prompting-skill](https://github.com/Square-Zero-Labs/video-prompting-skill) - 비디오 생성 모델(LTX-2, Sora, Veo 3 등)용 프롬프트 작성 및 개선. `manifest-only`


## 헬스케어 및 생명과학

- [claude-ally-health](https://github.com/huifer/Claude-Ally-Health) - 의료 보고서 분석, 건강 지표 추적, 개인화된 웰니스 제안. `manifest-only`


## 협업 및 프로젝트 관리

- [git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing) - git 작업 및 저장소 상호 작용 자동화. `manifest-only`
- [linear-claude-skill](https://github.com/wrsmith108/linear-claude-skill) - MCP 도구, SDK 스크립트, GraphQL 폴백을 통한 Linear 이슈, 프로젝트, 팀 관리. `integration-driven`
- [linear-cli-skill](https://github.com/Valian/linear-cli-skill) - Claude에게 linear-CLI 사용법을 가르치는 skill. Linear MCP 대체 목적. `integration-driven`
- [meeting-insights-analyzer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/meeting-insights-analyzer/) - 회의 기록을 커뮤니케이션 패턴에 대한 실행 가능한 인사이트로 변환. `script-backed`
- [review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing) - 코드 구현 계획 평가 및 스펙과의 정합성 확인. `manifest-only`
- [test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing) - 실패한 테스트 감지 및 패치 또는 수정안 제안. `manifest-only`
- [plannotator](https://github.com/backnotprop/plannotator) - 시각적 주석, 오프라인 공유, Obsidian/Bear 통합이 포함된 Claude Code 대화형 플랜 리뷰 UI. `script-backed`
- [claude-skills](https://github.com/jeffallan/claude-skills) - Jira/Confluence 통합이 포함된 9개 프로젝트 워크플로 명령(발견, 계획, 실행, 회고). `rule-based`
- [outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline) - Outline wiki 인스턴스(클라우드 또는 셀프 호스팅)에서 문서 검색, 읽기, 생성, 관리. `integration-driven`
- [google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills) - Google Workspace 통합 스위트: Gmail, 캘린더, 채팅, 문서, 스프레드시트, 프레젠테이션, 드라이브. `integration-driven`


## 보안 및 Web 테스트

- [defense-in-depth](https://github.com/obra/superpowers/blob/main/skills/defense-in-depth) - 다층 테스트 및 보안 모범 사례 구현. `manifest-only`
- [ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) - Claude와 FFUF(퍼징)를 통합하고 취약점 결과 분석. `integration-driven`
- [owasp-security](https://github.com/agamm/claude-code-owasp) - OWASP Top 10:2025, ASVS 5.0, Agentic AI 보안. 20개 이상 언어용 코드 리뷰 체크리스트 및 보안 패턴. `rule-based`
- [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging) - 버그, 테스트 실패 또는 예상치 못한 동작 발견 시 수정안 제안 전에 사용. `manifest-only`
- [Trail of Bits Security Skills](https://github.com/trailofbits/skills) - CodeQL/Semgrep을 사용한 정적 분석, 변형 분석, 코드 감사, 수정 검증을 위한 보안 skill. `rule-based`
- [varlock-claude-skill](https://github.com/wrsmith108/varlock-claude-skill) - Claude 세션, 터미널, 로그, git 커밋에 시크릿이 노출되지 않도록 하는 안전한 환경 변수 관리. `manifest-only`
- [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) - Playwright를 사용한 로컬 웹 애플리케이션 상호 작용 및 테스트 툴킷. `script-backed`


## 유틸리티 및 자동화

- [file-organizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) - 컴퓨터 전체의 파일과 폴더를 지능적으로 정리. `script-backed`
- [invoice-organizer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/invoice-organizer/SKILL.md) - 세금 신고를 위한 인보이스 및 영수증 자동 정리. `script-backed`
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - 새로운 Claude skill을 빌드하기 위한 템플릿/헬퍼. `manifest-only`
- [template-skill](https://github.com/anthropics/skills/tree/main/template) - 새 skill 프로젝트 구조의 최소 스켈레톤. `manifest-only`
- [agentfund-mcp](https://github.com/RioTheGreat-ai/agentfund-mcp) - AI 에이전트 크라우드펀딩. Base 체인 기반 마일스톤 에스크로. `integration-driven`
- [pinme](https://github.com/glitternetwork/skills/tree/main/pinme) - 제로 설정 프론트엔드 배포 도구. 서버 불필요, 계정 불필요, 설정 불필요. `script-backed`


## 참고 자료

- [Agent Skills specification](http://agentskills.io)
- [Creating custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [anthropics/skills template](https://github.com/anthropics/skills/tree/main/template)
- [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills)
