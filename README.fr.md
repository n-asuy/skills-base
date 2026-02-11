# Catalogue Claude Skills

[English](README.md) | [日本語](README.ja.md) | [中文](README.zh.md) | [한국어](README.ko.md) | [Español](README.es.md) | **Français**

Analyse de l'écosystème Claude Skills.

## Table des matières
- [Anatomie d'un Skill](#anatomie-dun-skill)
- [Modèles d'implémentation](#modèles-dimplémentation)
- [Collections principales](#collections-principales)
- [Documents](#documents)
- [Développement et outils de code](#développement-et-outils-de-code)
- [Données et analyse](#données-et-analyse)
- [Outils scientifiques et de recherche](#outils-scientifiques-et-de-recherche)
- [Rédaction et recherche](#rédaction-et-recherche)
- [Apprentissage et connaissances](#apprentissage-et-connaissances)
- [Médias et contenu](#médias-et-contenu)
- [Santé et sciences de la vie](#santé-et-sciences-de-la-vie)
- [Collaboration et gestion de projet](#collaboration-et-gestion-de-projet)
- [Sécurité et tests web](#sécurité-et-tests-web)
- [Utilitaires et automatisation](#utilitaires-et-automatisation)
- [Références](#références)


## Anatomie d'un Skill

Un skill est un dossier contenant un `SKILL.md` à sa racine. Le `SKILL.md` comporte un frontmatter YAML et des instructions en markdown.

```yaml
---
name: my-skill
description: Ce que fait ce skill et quand l'utiliser
---

# Instructions que Claude suit lorsque ce skill est actif
```

Il peut optionnellement inclure `rules/`, `scripts/`, `assets/` et des fichiers de référence aux côtés du SKILL.md.

## Modèles d'implémentation

- **Manifest-only** - SKILL.md seul. L'intégralité du skill est de l'ingénierie de prompts dans un seul fichier. Pour les guides de comportement, conventions de code, listes de vérification de flux de travail.
- **Rule-based** - SKILL.md comme manifeste + `rules/*.md` pour des ensembles d'instructions modulaires. Pour les grands domaines où charger tout en une fois est inefficace.
- **Script-backed** - SKILL.md + scripts exécutables (Python, Node, Bash). Pour la manipulation de fichiers binaires, l'exécution d'outils externes ou les calculs lourds.
- **Agent-orchestration** - Skills qui distribuent et coordonnent des sous-agents pour des flux de travail parallèles ou séquentiels.
- **Integration-driven** - Skills encapsulant des APIs externes, serveurs MCP ou outils CLI. Incluent souvent la configuration d'authentification et la gestion d'erreurs spécifiques aux APIs.


## Collections principales

- [anthropics/skills](https://github.com/anthropics/skills) - Officiel. Skills documents (docx, pdf, pptx, xlsx), créatif/design, développement (webapp-testing, web-artifacts-builder), entreprise (internal-comms). L'implémentation de référence pour la structure des skills.
- [obra/superpowers](https://github.com/obra/superpowers) - 14 skills axés sur le flux de développement. TDD, débogage systématique, git worktrees, revue de code, rédaction de plans, orchestration d'agents.
- [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) - Plus de 65 skills dans 12 catégories. Couverture full-stack (React, NestJS, Python, DevOps). 9 commandes de flux de projet, plus de 365 fichiers de référence, intégration Jira/Confluence.
- [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - Plus de 125 skills pour le calcul scientifique. Bio-informatique, chémoinformatique, recherche clinique, ML. Intégration avec PubMed, ChEMBL, UniProt, RDKit, Scanpy.
- [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) - 15 skills répartis sur 4 plugins : flux d'ingénierie, opérations de code, productivité, documentation visuelle. Remarquable pour l'efficacité des tokens (réduction de 90-99% via l'exécution Python locale).


## Documents

- [docx](https://github.com/anthropics/skills/tree/main/skills/docx) - Créer, éditer, analyser des documents Word avec suivi des modifications, commentaires, formatage. `script-backed`
- [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf) - Extraire texte, tableaux, métadonnées, fusionner et annoter des PDFs. `script-backed`
- [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx) - Lire, générer et ajuster diapositives, mises en page, modèles. `script-backed`
- [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx) - Manipulation de feuilles de calcul : formules, graphiques, transformations de données. `script-backed`
- [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill/tree/main) - Générer des présentations soignées avec le framework de présentation HTML Reveal.js. `script-backed`


## Développement et outils de code

- [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) - Suite d'outils pour créer des artefacts HTML élaborés et multi-composants sur claude.ai avec React, Tailwind CSS, shadcn/ui. `script-backed`
- [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) - À utiliser lors de l'implémentation de fonctionnalités ou corrections de bugs, avant d'écrire le code d'implémentation. `manifest-only`
- [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/) - Crée des worktrees git isolés avec sélection intelligente de répertoire et vérification de sécurité. `manifest-only`
- [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) - Guide la finalisation du travail de développement en présentant des options claires et en gérant le flux choisi. `manifest-only`
- [pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill) - Concevoir des cas de test exhaustifs avec PICT (Test Combinatoire Indépendant par Paires). `script-backed`
- [aws-skills](https://github.com/zxkane/aws-skills) - Développement AWS avec bonnes pratiques CDK, serveurs MCP d'optimisation des coûts et modèles d'architecture serverless/event-driven. `integration-driven`
- [claude-starter](https://github.com/raintree-technology/claude-starter) - Modèle de configuration Claude Code prêt pour la production avec 40 skills à activation automatique dans 8 domaines, support du format TOON. `rule-based`
- [move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill) - Analyse des packages du langage Move selon la checklist officielle de qualité de code du Move Book pour la conformité Move 2024 Edition. `rule-based`
- [claude-code-terminal-title](https://github.com/bluzername/claude-code-terminal-title) - Attribue à chaque fenêtre de terminal Claude Code un titre dynamique décrivant le travail en cours. `manifest-only`
- [charles-proxy-extract](https://github.com/wannabehero/charles-proxy-extract-skill) - Extraire et analyser le trafic HTTP des fichiers de session Charles Proxy. `script-backed`
- [plugin-authoring](https://github.com/ivan-magda/claude-code-plugin-template/tree/main/plugins/plugin-development/skills/plugin-authoring) - Guidage ambiant pour la création, modification et débogage de plugins Claude Code avec schémas, modèles, flux de validation. `manifest-only`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 65 skills de développement full-stack avec divulgation progressive, couvrant React, NestJS, Python, DevOps et plus de 30 frameworks. `rule-based`
- [jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules) - Déléguer des tâches de codage à l'agent Google Jules AI pour corrections de bugs, documentation, tests et implémentation de fonctionnalités asynchrones. `integration-driven`
- [hashicorp-agent-skills](https://github.com/hashicorp/agent-skills) - Skills Claude maintenus officiellement par HashiCorp pour les flux Terraform et l'automatisation d'infrastructure. `integration-driven`


## Données et analyse

- [root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing) - À utiliser quand des erreurs surviennent profondément dans l'exécution et qu'il faut remonter au déclencheur original. `manifest-only`
- [csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) - Analyse automatique de CSVs : colonnes, distributions, données manquantes, corrélations. `script-backed`
- [postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) - Exécuter des requêtes SQL en lecture seule sécurisées sur des bases PostgreSQL avec support multi-connexion. `integration-driven`


## Outils scientifiques et de recherche

- [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - Plus de 125 skills scientifiques pour la bio-informatique, chémoinformatique, recherche clinique et apprentissage automatique. `rule-based`
- [materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) - Science computationnelle des matériaux : stabilité numérique, pas de temps, solveurs linéaires, génération de maillage, validation de simulation. `manifest-only`
- [deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research) - Exécuter une recherche autonome multi-étapes avec Gemini Deep Research Agent pour l'analyse de marché, le paysage concurrentiel et les revues de littérature. `integration-driven`
- [manus](https://github.com/sanjay3290/ai-skills/tree/main/skills/manus) - Déléguer des tâches complexes à l'agent Manus AI pour la recherche approfondie, l'analyse de marché, la comparaison de produits et la génération de rapports complets. `integration-driven`


## Rédaction et recherche

- [article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) - Extraire le texte intégral d'articles et les métadonnées de pages web. `script-backed`
- [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) - Aide à la rédaction de contenu de haute qualité via recherche, citations, amélioration des accroches et itération sur les plans. `manifest-only`
- [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms) - Créer des communications internes (rapports d'avancement, mises à jour de direction, newsletters d'entreprise, FAQs, rapports d'incidents). `manifest-only`
- [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming) - Transformer des idées brutes en designs aboutis via un questionnement structuré et l'exploration d'alternatives. `manifest-only`
- [family-history-research](https://github.com/emaynard/claude-family-history-research-skill) - Assistance à la planification de projets d'histoire familiale et de recherche généalogique. `manifest-only`


## Apprentissage et connaissances

- [tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry) - Interconnecter et résumer des documents liés en réseaux de connaissances. `manifest-only`
- [ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next) - Itérer sur ce qu'il faut construire ou apprendre ensuite, basé sur des boucles de rétroaction. `manifest-only`


## Médias et contenu

- [youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) - Récupérer les transcriptions de vidéos YouTube et préparer des résumés. `script-backed`
- [video-downloader](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/video-downloader) - Télécharger des vidéos de YouTube et d'autres plateformes pour visionnage hors ligne, montage ou archivage. `script-backed`
- [image-enhancer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/image-enhancer) - Améliorer la qualité des images, en particulier les captures d'écran. `script-backed`
- [imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) - Générer des images avec l'API de génération d'images Google Gemini pour maquettes UI, icônes et ressources visuelles. `integration-driven`
- [claude-epub-skill](https://github.com/smerchek/claude-epub-skill) - Convertir des documents markdown, résumés de chat ou rapports de recherche en fichiers epub téléchargeables. `script-backed`
- [video-prompting-skill](https://github.com/Square-Zero-Labs/video-prompting-skill) - Rédiger et affiner des prompts pour modèles de génération vidéo (LTX-2, Sora, Veo 3, etc.). `manifest-only`


## Santé et sciences de la vie

- [claude-ally-health](https://github.com/huifer/Claude-Ally-Health) - Analyser des rapports médicaux, suivre des indicateurs de santé et fournir des suggestions de bien-être personnalisées. `manifest-only`


## Collaboration et gestion de projet

- [git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing) - Automatiser les opérations git et les interactions avec les dépôts. `manifest-only`
- [linear-claude-skill](https://github.com/wrsmith108/linear-claude-skill) - Gérer les issues, projets et équipes Linear avec outils MCP, scripts SDK et fallbacks GraphQL. `integration-driven`
- [linear-cli-skill](https://github.com/Valian/linear-cli-skill) - Enseigne à Claude l'utilisation de linear-CLI, conçu pour remplacer Linear MCP. `integration-driven`
- [meeting-insights-analyzer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/meeting-insights-analyzer/) - Transforme les transcriptions de réunions en insights actionnables sur les schémas de communication. `script-backed`
- [review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing) - Évaluer les plans d'implémentation de code et aligner avec les spécifications. `manifest-only`
- [test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing) - Détecter les tests échoués et proposer des correctifs ou patches. `manifest-only`
- [plannotator](https://github.com/backnotprop/plannotator) - UI interactive de revue de plan pour Claude Code avec annotation visuelle, partage hors ligne et intégration Obsidian/Bear. `script-backed`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 9 commandes de flux de projet (découverte, planification, exécution, rétrospectives) avec intégration Jira/Confluence. `rule-based`
- [outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline) - Chercher, lire, créer et gérer des documents dans des instances Outline wiki (cloud ou auto-hébergé). `integration-driven`
- [google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills) - Suite d'intégrations Google Workspace : Gmail, Agenda, Chat, Docs, Sheets, Slides et Drive. `integration-driven`


## Sécurité et tests web

- [defense-in-depth](https://github.com/obra/superpowers/blob/main/skills/defense-in-depth) - Implémenter des tests multicouches et des bonnes pratiques de sécurité. `manifest-only`
- [ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) - Intégrer Claude avec FFUF (fuzzing) et analyser les résultats de vulnérabilités. `integration-driven`
- [owasp-security](https://github.com/agamm/claude-code-owasp) - OWASP Top 10:2025, ASVS 5.0 et sécurité IA Agentique. Checklists de revue de code et modèles sécurisés pour plus de 20 langages. `rule-based`
- [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging) - À utiliser face à tout bug, échec de test ou comportement inattendu, avant de proposer des corrections. `manifest-only`
- [Trail of Bits Security Skills](https://github.com/trailofbits/skills) - Skills de sécurité pour l'analyse statique avec CodeQL/Semgrep, analyse de variantes, audit de code et vérification de correctifs. `rule-based`
- [varlock-claude-skill](https://github.com/wrsmith108/varlock-claude-skill) - Gestion sécurisée des variables d'environnement garantissant que les secrets n'apparaissent jamais dans les sessions Claude, terminaux, logs ou commits git. `manifest-only`
- [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) - Boîte à outils pour interagir et tester des applications web locales avec Playwright. `script-backed`


## Utilitaires et automatisation

- [file-organizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) - Organise intelligemment les fichiers et dossiers de votre ordinateur. `script-backed`
- [invoice-organizer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/invoice-organizer/SKILL.md) - Organise automatiquement factures et reçus pour la préparation fiscale. `script-backed`
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - Modèle / assistant pour construire de nouveaux skills Claude. `manifest-only`
- [template-skill](https://github.com/anthropics/skills/tree/main/template) - Squelette minimal pour la structure d'un nouveau projet de skill. `manifest-only`
- [agentfund-mcp](https://github.com/RioTheGreat-ai/agentfund-mcp) - Financement participatif pour agents IA. Séquestre basé sur des jalons sur la chaîne Base. `integration-driven`
- [pinme](https://github.com/glitternetwork/skills/tree/main/pinme) - Outil de déploiement frontend zéro configuration. Sans serveur, sans compte, sans installation. `script-backed`


## Références

- [Agent Skills specification](http://agentskills.io)
- [Creating custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [anthropics/skills template](https://github.com/anthropics/skills/tree/main/template)
- [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills)
