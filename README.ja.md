# Claude Skills カタログ

[English](README.md) | **日本語** | [中文](README.zh.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md)

Claude Skills エコシステム分析。

## 目次
- [スキルの構造](#スキルの構造)
- [実装パターン](#実装パターン)
- [主要コレクション](#主要コレクション)
- [ドキュメント](#ドキュメント)
- [開発・コードツール](#開発コードツール)
- [データ・分析](#データ分析)
- [科学・研究ツール](#科学研究ツール)
- [ライティング・リサーチ](#ライティングリサーチ)
- [学習・ナレッジ](#学習ナレッジ)
- [メディア・コンテンツ](#メディアコンテンツ)
- [ヘルスケア・ライフサイエンス](#ヘルスケアライフサイエンス)
- [コラボレーション・プロジェクト管理](#コラボレーションプロジェクト管理)
- [セキュリティ・Webテスト](#セキュリティwebテスト)
- [ユーティリティ・自動化](#ユーティリティ自動化)
- [参考資料](#参考資料)


## スキルの構造

スキルはルートに `SKILL.md` を持つフォルダです。`SKILL.md` は YAML フロントマターとマークダウンの指示で構成されます。

```yaml
---
name: my-skill
description: このスキルの機能と使用タイミング
---

# このスキルがアクティブ時に Claude が従う指示
```

オプションで `rules/`、`scripts/`、`assets/`、参照ファイルを SKILL.md と同階層に配置できます。

## 実装パターン

- **Manifest-only** - SKILL.md のみ。スキル全体が単一ファイルのプロンプトエンジニアリング。行動指針、コーディング規約、ワークフローチェックリスト向け。
- **Rule-based** - SKILL.md をマニフェストとし、`rules/*.md` でモジュラーな指示セットを構成。一度に全てを読み込むのが無駄な大規模ドメイン向け。
- **Script-backed** - SKILL.md + 実行可能スクリプト（Python, Node, Bash）。バイナリファイル操作、外部ツール実行、重い計算処理向け。
- **Agent-orchestration** - 並列・逐次ワークフローのためにサブエージェントを起動・調整するスキル。
- **Integration-driven** - 外部 API、MCP サーバー、CLI ツールをラップするスキル。認証設定や API 固有のエラーハンドリングを含むことが多い。


## 主要コレクション

- [anthropics/skills](https://github.com/anthropics/skills) - 公式。ドキュメントスキル（docx, pdf, pptx, xlsx）、クリエイティブ/デザイン、開発（webapp-testing, web-artifacts-builder）、エンタープライズ（internal-comms）。スキル構造のリファレンス実装。
- [obra/superpowers](https://github.com/obra/superpowers) - 開発ワークフローに特化した14スキル。TDD、体系的デバッグ、git worktrees、コードレビュー、計画策定、エージェントオーケストレーション。
- [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) - 12カテゴリ65以上のスキル。フルスタック対応（React, NestJS, Python, DevOps）。9つのプロジェクトワークフローコマンド、365以上の参照ファイル、Jira/Confluence連携。
- [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - 科学計算向け125以上のスキル。バイオインフォマティクス、ケモインフォマティクス、臨床研究、ML。PubMed, ChEMBL, UniProt, RDKit, Scanpy と連携。
- [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) - 4プラグインにまたがる15スキル：エンジニアリングワークフロー、コード操作、生産性、ビジュアルドキュメンテーション。ローカル Python 実行によるトークン効率（90-99%削減）が特徴。


## ドキュメント

- [docx](https://github.com/anthropics/skills/tree/main/skills/docx) - Word ドキュメントの作成・編集・分析。変更履歴、コメント、書式設定対応。`script-backed`
- [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf) - テキスト、テーブル、メタデータの抽出、PDF の結合・注釈付け。`script-backed`
- [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx) - スライドの読み取り、生成、レイアウト・テンプレートの調整。`script-backed`
- [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx) - スプレッドシート操作：数式、チャート、データ変換。`script-backed`
- [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill/tree/main) - Reveal.js HTML プレゼンテーションフレームワークを使った洗練されたプレゼンテーション生成。`script-backed`


## 開発・コードツール

- [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) - React, Tailwind CSS, shadcn/ui を使った、精巧なマルチコンポーネント claude.ai HTML アーティファクト作成ツール群。`script-backed`
- [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) - 機能実装やバグ修正時、実装コードを書く前に使用。`manifest-only`
- [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/) - スマートなディレクトリ選択と安全性検証付きの独立した git worktree を作成。`manifest-only`
- [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) - 明確な選択肢の提示と選択されたワークフローの処理による開発作業の完了ガイド。`manifest-only`
- [pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill) - PICT（ペアワイズ独立組合せテスト）を使った包括的テストケース設計。`script-backed`
- [aws-skills](https://github.com/zxkane/aws-skills) - CDK ベストプラクティス、コスト最適化 MCP サーバー、サーバーレス/イベント駆動アーキテクチャパターンによる AWS 開発。`integration-driven`
- [claude-starter](https://github.com/raintree-technology/claude-starter) - 8ドメインにわたる40の自動起動スキルを持つ本番対応 Claude Code 設定テンプレート、TOON フォーマットサポート。`rule-based`
- [move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill) - Move 2024 Edition 準拠のための公式 Move Book コード品質チェックリストに基づく Move 言語パッケージ分析。`rule-based`
- [claude-code-terminal-title](https://github.com/bluzername/claude-code-terminal-title) - 各 Claude Code ターミナルウィンドウに作業内容を示す動的タイトルを付与。`manifest-only`
- [charles-proxy-extract](https://github.com/wannabehero/charles-proxy-extract-skill) - Charles Proxy セッションファイルからの HTTP トラフィック抽出・分析。`script-backed`
- [plugin-authoring](https://github.com/ivan-magda/claude-code-plugin-template/tree/main/plugins/plugin-development/skills/plugin-authoring) - スキーマ、テンプレート、バリデーションワークフローによる Claude Code プラグインの作成・修正・デバッグのアンビエントガイダンス。`manifest-only`
- [claude-skills](https://github.com/jeffallan/claude-skills) - プログレッシブディスクロージャによる65のフルスタック開発スキル。React, NestJS, Python, DevOps, 30以上のフレームワーク対応。`rule-based`
- [jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules) - バグ修正、ドキュメント、テスト、機能実装のための Google Jules AI エージェントへのコーディングタスク委譲。`integration-driven`
- [hashicorp-agent-skills](https://github.com/hashicorp/agent-skills) - HashiCorp 公式の Terraform ワークフローおよびインフラ自動化向け Claude スキル。`integration-driven`


## データ・分析

- [root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing) - 実行の深部でエラーが発生し、元のトリガーまで遡る必要がある場合に使用。`manifest-only`
- [csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) - CSV の自動分析：カラム、分布、欠損データ、相関。`script-backed`
- [postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) - マルチコネクション対応の PostgreSQL データベースに対する安全な読み取り専用 SQL クエリ実行。`integration-driven`


## 科学・研究ツール

- [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - バイオインフォマティクス、ケモインフォマティクス、臨床研究、機械学習向け125以上の科学スキル。`rule-based`
- [materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) - 計算材料科学：数値安定性、タイムステッピング、線形ソルバー、メッシュ生成、シミュレーション検証。`manifest-only`
- [deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research) - 市場分析、競合調査、文献レビューのための Gemini Deep Research Agent を使った自律的マルチステップリサーチ実行。`integration-driven`
- [manus](https://github.com/sanjay3290/ai-skills/tree/main/skills/manus) - 深いリサーチ、市場分析、製品比較、包括的レポート生成のための Manus AI エージェントへの複雑タスク委譲。`integration-driven`


## ライティング・リサーチ

- [article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) - Web ページから記事全文とメタデータを抽出。`script-backed`
- [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) - リサーチ、引用追加、フック改善、アウトライン反復による高品質コンテンツ作成支援。`manifest-only`
- [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms) - 社内コミュニケーション作成（ステータスレポート、リーダーシップアップデート、社内ニュースレター、FAQ、インシデントレポート）。`manifest-only`
- [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming) - 構造化された質問と代替案の探索を通じて、ラフなアイデアを完全なデザインに変換。`manifest-only`
- [family-history-research](https://github.com/emaynard/claude-family-history-research-skill) - 家族史・系図研究プロジェクトの計画支援。`manifest-only`


## 学習・ナレッジ

- [tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry) - 関連ドキュメントをナレッジネットワークとして相互リンク・要約。`manifest-only`
- [ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next) - フィードバックループに基づいて次に構築・学習すべきことを反復。`manifest-only`


## メディア・コンテンツ

- [youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) - YouTube 動画からトランスクリプトを取得し要約を作成。`script-backed`
- [video-downloader](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/video-downloader) - YouTube等のプラットフォームからオフライン視聴、編集、アーカイブ用に動画をダウンロード。`script-backed`
- [image-enhancer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/image-enhancer) - 画像（特にスクリーンショット）の品質向上。`script-backed`
- [imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) - UI モックアップ、アイコン、ビジュアルアセット用の Google Gemini 画像生成 API による画像生成。`integration-driven`
- [claude-epub-skill](https://github.com/smerchek/claude-epub-skill) - マークダウンドキュメント、チャット要約、リサーチレポートをダウンロード可能な epub ファイルに変換。`script-backed`
- [video-prompting-skill](https://github.com/Square-Zero-Labs/video-prompting-skill) - 動画生成モデル（LTX-2, Sora, Veo 3 等）向けプロンプトの作成・改良。`manifest-only`


## ヘルスケア・ライフサイエンス

- [claude-ally-health](https://github.com/huifer/Claude-Ally-Health) - 医療レポートの分析、健康指標の追跡、パーソナライズされたウェルネス提案。`manifest-only`


## コラボレーション・プロジェクト管理

- [git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing) - git 操作とリポジトリ操作の自動化。`manifest-only`
- [linear-claude-skill](https://github.com/wrsmith108/linear-claude-skill) - MCP ツール、SDK スクリプト、GraphQL フォールバックによる Linear イシュー、プロジェクト、チーム管理。`integration-driven`
- [linear-cli-skill](https://github.com/Valian/linear-cli-skill) - Claude に linear-CLI の使い方を教える、Linear MCP の代替スキル。`integration-driven`
- [meeting-insights-analyzer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/meeting-insights-analyzer/) - 会議のトランスクリプトをコミュニケーションパターンに関するアクショナブルなインサイトに変換。`script-backed`
- [review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing) - コード実装計画の評価と仕様との整合性確認。`manifest-only`
- [test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing) - 失敗テストの検出とパッチ・修正の提案。`manifest-only`
- [plannotator](https://github.com/backnotprop/plannotator) - ビジュアルアノテーション、オフライン共有、Obsidian/Bear 連携付きの Claude Code 対話型プランレビュー UI。`script-backed`
- [claude-skills](https://github.com/jeffallan/claude-skills) - Jira/Confluence 連携付きの9つのプロジェクトワークフローコマンド（ディスカバリ、計画、実行、振り返り）。`rule-based`
- [outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline) - Outline wiki インスタンス（クラウドまたはセルフホスト）でのドキュメント検索、閲覧、作成、管理。`integration-driven`
- [google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills) - Google Workspace 統合スイート：Gmail、カレンダー、チャット、ドキュメント、スプレッドシート、スライド、ドライブ。`integration-driven`


## セキュリティ・Webテスト

- [defense-in-depth](https://github.com/obra/superpowers/blob/main/skills/defense-in-depth) - 多層テストとセキュリティベストプラクティスの実装。`manifest-only`
- [ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) - Claude と FFUF（ファジング）を統合し、脆弱性の結果を分析。`integration-driven`
- [owasp-security](https://github.com/agamm/claude-code-owasp) - OWASP Top 10:2025、ASVS 5.0、Agentic AI セキュリティ。20以上の言語向けコードレビューチェックリストとセキュアパターン。`rule-based`
- [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging) - バグ、テスト失敗、予期しない動作に遭遇した際、修正提案前に使用。`manifest-only`
- [Trail of Bits Security Skills](https://github.com/trailofbits/skills) - CodeQL/Semgrep による静的解析、バリアント分析、コード監査、修正検証のためのセキュリティスキル。`rule-based`
- [varlock-claude-skill](https://github.com/wrsmith108/varlock-claude-skill) - Claude セッション、ターミナル、ログ、git コミットにシークレットが表示されないことを保証する安全な環境変数管理。`manifest-only`
- [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) - Playwright を使ったローカル Web アプリケーションの操作・テストツールキット。`script-backed`


## ユーティリティ・自動化

- [file-organizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) - コンピュータ全体のファイルとフォルダをインテリジェントに整理。`script-backed`
- [invoice-organizer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/invoice-organizer/SKILL.md) - 確定申告のための請求書・領収書の自動整理。`script-backed`
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - 新しい Claude スキルを構築するためのテンプレート/ヘルパー。`manifest-only`
- [template-skill](https://github.com/anthropics/skills/tree/main/template) - 新しいスキルプロジェクト構造の最小限のスケルトン。`manifest-only`
- [agentfund-mcp](https://github.com/RioTheGreat-ai/agentfund-mcp) - AI エージェント向けクラウドファンディング。Base チェーン上のマイルストーンベースエスクロー。`integration-driven`
- [pinme](https://github.com/glitternetwork/skills/tree/main/pinme) - ゼロコンフィグのフロントエンドデプロイツール。サーバー不要、アカウント不要、セットアップ不要。`script-backed`


## 参考資料

- [Agent Skills specification](http://agentskills.io)
- [Creating custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [anthropics/skills template](https://github.com/anthropics/skills/tree/main/template)
- [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills)
