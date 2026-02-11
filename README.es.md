# Catálogo de Claude Skills

[English](README.md) | [日本語](README.ja.md) | [中文](README.zh.md) | [한국어](README.ko.md) | **Español** | [Français](README.fr.md)

Análisis del ecosistema de Claude Skills.

## Tabla de contenidos
- [Anatomía de un Skill](#anatomía-de-un-skill)
- [Patrones de implementación](#patrones-de-implementación)
- [Colecciones principales](#colecciones-principales)
- [Documentos](#documentos)
- [Desarrollo y herramientas de código](#desarrollo-y-herramientas-de-código)
- [Datos y análisis](#datos-y-análisis)
- [Herramientas científicas y de investigación](#herramientas-científicas-y-de-investigación)
- [Escritura e investigación](#escritura-e-investigación)
- [Aprendizaje y conocimiento](#aprendizaje-y-conocimiento)
- [Medios y contenido](#medios-y-contenido)
- [Salud y ciencias de la vida](#salud-y-ciencias-de-la-vida)
- [Colaboración y gestión de proyectos](#colaboración-y-gestión-de-proyectos)
- [Seguridad y pruebas web](#seguridad-y-pruebas-web)
- [Utilidades y automatización](#utilidades-y-automatización)
- [Referencias](#referencias)


## Anatomía de un Skill

Un skill es una carpeta con un `SKILL.md` en su raíz. El `SKILL.md` tiene frontmatter YAML e instrucciones en markdown.

```yaml
---
name: my-skill
description: Qué hace este skill y cuándo usarlo
---

# Instrucciones que Claude sigue cuando este skill está activo
```

Opcionalmente puede incluir `rules/`, `scripts/`, `assets/` y archivos de referencia junto al SKILL.md.

## Patrones de implementación

- **Manifest-only** - Solo SKILL.md. Todo el skill es ingeniería de prompts en un solo archivo. Para guías de comportamiento, convenciones de código, listas de verificación de flujo de trabajo.
- **Rule-based** - SKILL.md como manifiesto + `rules/*.md` para conjuntos de instrucciones modulares. Para dominios grandes donde cargar todo a la vez es ineficiente.
- **Script-backed** - SKILL.md + scripts ejecutables (Python, Node, Bash). Para manipulación de archivos binarios, ejecución de herramientas externas o cálculos pesados.
- **Agent-orchestration** - Skills que despachan y coordinan subagentes para flujos de trabajo paralelos o secuenciales.
- **Integration-driven** - Skills que envuelven APIs externas, servidores MCP o herramientas CLI. Frecuentemente incluyen configuración de autenticación y manejo de errores específicos de API.


## Colecciones principales

- [anthropics/skills](https://github.com/anthropics/skills) - Oficial. Skills de documentos (docx, pdf, pptx, xlsx), creativo/diseño, desarrollo (webapp-testing, web-artifacts-builder), empresarial (internal-comms). La implementación de referencia para la estructura de skills.
- [obra/superpowers](https://github.com/obra/superpowers) - 14 skills enfocados en flujo de trabajo de desarrollo. TDD, depuración sistemática, git worktrees, revisión de código, escritura de planes, orquestación de agentes.
- [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) - Más de 65 skills en 12 categorías. Cobertura full-stack (React, NestJS, Python, DevOps). 9 comandos de flujo de proyecto, más de 365 archivos de referencia, integración con Jira/Confluence.
- [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - Más de 125 skills para computación científica. Bioinformática, quimioinformática, investigación clínica, ML. Integración con PubMed, ChEMBL, UniProt, RDKit, Scanpy.
- [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) - 15 skills en 4 plugins: flujo de ingeniería, operaciones de código, productividad, documentación visual. Destaca por la eficiencia de tokens (reducción del 90-99% mediante ejecución local de Python).


## Documentos

- [docx](https://github.com/anthropics/skills/tree/main/skills/docx) - Crear, editar, analizar documentos Word con control de cambios, comentarios, formato. `script-backed`
- [pdf](https://github.com/anthropics/skills/tree/main/skills/pdf) - Extraer texto, tablas, metadatos, combinar y anotar PDFs. `script-backed`
- [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx) - Leer, generar y ajustar diapositivas, diseños, plantillas. `script-backed`
- [xlsx](https://github.com/anthropics/skills/tree/main/skills/xlsx) - Manipulación de hojas de cálculo: fórmulas, gráficos, transformaciones de datos. `script-backed`
- [revealjs-skill](https://github.com/ryanbbrown/revealjs-skill/tree/main) - Generar presentaciones pulidas usando el framework de presentaciones HTML Reveal.js. `script-backed`


## Desarrollo y herramientas de código

- [web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) - Suite de herramientas para crear artefactos HTML elaborados y multicomponente en claude.ai usando React, Tailwind CSS, shadcn/ui. `script-backed`
- [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) - Usar al implementar cualquier funcionalidad o corrección de bug, antes de escribir código de implementación. `manifest-only`
- [using-git-worktrees](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/) - Crea worktrees git aislados con selección inteligente de directorio y verificación de seguridad. `manifest-only`
- [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) - Guía la finalización del trabajo de desarrollo presentando opciones claras y gestionando el flujo elegido. `manifest-only`
- [pypict-claude-skill](https://github.com/omkamal/pypict-claude-skill) - Diseñar casos de prueba exhaustivos usando PICT (Prueba Combinatoria Independiente por Pares). `script-backed`
- [aws-skills](https://github.com/zxkane/aws-skills) - Desarrollo AWS con mejores prácticas CDK, servidores MCP de optimización de costos y patrones de arquitectura serverless/event-driven. `integration-driven`
- [claude-starter](https://github.com/raintree-technology/claude-starter) - Plantilla de configuración Claude Code lista para producción con 40 skills de activación automática en 8 dominios, soporte de formato TOON. `rule-based`
- [move-code-quality-skill](https://github.com/1NickPappas/move-code-quality-skill) - Analiza paquetes del lenguaje Move según el checklist oficial de calidad de código del Move Book para cumplimiento de Move 2024 Edition. `rule-based`
- [claude-code-terminal-title](https://github.com/bluzername/claude-code-terminal-title) - Asigna a cada ventana de terminal de Claude Code un título dinámico que describe el trabajo en curso. `manifest-only`
- [charles-proxy-extract](https://github.com/wannabehero/charles-proxy-extract-skill) - Extraer y analizar tráfico HTTP de archivos de sesión de Charles Proxy. `script-backed`
- [plugin-authoring](https://github.com/ivan-magda/claude-code-plugin-template/tree/main/plugins/plugin-development/skills/plugin-authoring) - Guía ambiental para crear, modificar y depurar plugins de Claude Code con esquemas, plantillas, flujos de validación. `manifest-only`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 65 skills de desarrollo full-stack con divulgación progresiva, cubriendo React, NestJS, Python, DevOps y más de 30 frameworks. `rule-based`
- [jules](https://github.com/sanjay3290/ai-skills/tree/main/skills/jules) - Delegar tareas de codificación al agente Google Jules AI para correcciones de bugs, documentación, pruebas e implementación de funcionalidades asíncronas. `integration-driven`
- [hashicorp-agent-skills](https://github.com/hashicorp/agent-skills) - Skills de Claude mantenidos oficialmente por HashiCorp para flujos de trabajo Terraform y automatización de infraestructura. `integration-driven`


## Datos y análisis

- [root-cause-tracing](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing) - Usar cuando ocurren errores profundos en la ejecución y necesitas rastrear hasta el disparador original. `manifest-only`
- [csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) - Analiza automáticamente CSVs: columnas, distribuciones, datos faltantes, correlaciones. `script-backed`
- [postgres](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) - Ejecutar consultas SQL de solo lectura seguras contra bases de datos PostgreSQL con soporte multiconexión. `integration-driven`


## Herramientas científicas y de investigación

- [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) - Más de 125 skills científicos para bioinformática, quimioinformática, investigación clínica y aprendizaje automático. `rule-based`
- [materials-simulation-skills](https://github.com/HeshamFS/materials-simulation-skills) - Ciencia computacional de materiales: estabilidad numérica, paso temporal, solucionadores lineales, generación de mallas, validación de simulación. `manifest-only`
- [deep-research](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research) - Ejecutar investigación autónoma multietapa usando Gemini Deep Research Agent para análisis de mercado, panorama competitivo y revisiones de literatura. `integration-driven`
- [manus](https://github.com/sanjay3290/ai-skills/tree/main/skills/manus) - Delegar tareas complejas al agente Manus AI para investigación profunda, análisis de mercado, comparación de productos y generación de informes completos. `integration-driven`


## Escritura e investigación

- [article-extractor](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) - Extraer texto completo de artículos y metadatos de páginas web. `script-backed`
- [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) - Asiste en la escritura de contenido de alta calidad mediante investigación, citas, mejora de ganchos e iteración de esquemas. `manifest-only`
- [internal-comms](https://github.com/anthropics/skills/tree/main/skills/internal-comms) - Crear comunicaciones internas (informes de estado, actualizaciones de liderazgo, boletines de empresa, FAQs, informes de incidentes). `manifest-only`
- [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming) - Transformar ideas preliminares en diseños completos a través de preguntas estructuradas y exploración de alternativas. `manifest-only`
- [family-history-research](https://github.com/emaynard/claude-family-history-research-skill) - Asistencia en la planificación de proyectos de historia familiar y genealogía. `manifest-only`


## Aprendizaje y conocimiento

- [tapestry](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry) - Interconectar y resumir documentos relacionados en redes de conocimiento. `manifest-only`
- [ship-learn-next](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/ship-learn-next) - Iterar sobre qué construir o aprender a continuación, basado en ciclos de retroalimentación. `manifest-only`


## Medios y contenido

- [youtube-transcript](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) - Obtener transcripciones de videos de YouTube y preparar resúmenes. `script-backed`
- [video-downloader](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/video-downloader) - Descargar videos de YouTube y otras plataformas para visualización offline, edición o archivo. `script-backed`
- [image-enhancer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/image-enhancer) - Mejorar la calidad de imágenes, especialmente capturas de pantalla. `script-backed`
- [imagen](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) - Generar imágenes usando la API de generación de imágenes de Google Gemini para mockups de UI, iconos y activos visuales. `integration-driven`
- [claude-epub-skill](https://github.com/smerchek/claude-epub-skill) - Convertir documentos markdown, resúmenes de chat o informes de investigación en archivos epub descargables. `script-backed`
- [video-prompting-skill](https://github.com/Square-Zero-Labs/video-prompting-skill) - Redactar y perfeccionar prompts para modelos de generación de video (LTX-2, Sora, Veo 3, etc.). `manifest-only`


## Salud y ciencias de la vida

- [claude-ally-health](https://github.com/huifer/Claude-Ally-Health) - Analizar informes médicos, rastrear métricas de salud y proporcionar sugerencias de bienestar personalizadas. `manifest-only`


## Colaboración y gestión de proyectos

- [git-pushing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/git-pushing) - Automatizar operaciones git e interacciones con repositorios. `manifest-only`
- [linear-claude-skill](https://github.com/wrsmith108/linear-claude-skill) - Gestionar issues, proyectos y equipos de Linear con herramientas MCP, scripts SDK y fallbacks GraphQL. `integration-driven`
- [linear-cli-skill](https://github.com/Valian/linear-cli-skill) - Enseña a Claude a usar linear-CLI, pensado como reemplazo de Linear MCP. `integration-driven`
- [meeting-insights-analyzer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/meeting-insights-analyzer/) - Transforma transcripciones de reuniones en insights accionables sobre patrones de comunicación. `script-backed`
- [review-implementing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/review-implementing) - Evaluar planes de implementación de código y alinear con especificaciones. `manifest-only`
- [test-fixing](https://github.com/mhattingpete/claude-skills-marketplace/tree/main/engineering-workflow-plugin/skills/test-fixing) - Detectar pruebas fallidas y proponer parches o correcciones. `manifest-only`
- [plannotator](https://github.com/backnotprop/plannotator) - UI interactiva de revisión de planes para Claude Code con anotación visual, compartición offline e integración con Obsidian/Bear. `script-backed`
- [claude-skills](https://github.com/jeffallan/claude-skills) - 9 comandos de flujo de proyecto (descubrimiento, planificación, ejecución, retrospectivas) con integración Jira/Confluence. `rule-based`
- [outline](https://github.com/sanjay3290/ai-skills/tree/main/skills/outline) - Buscar, leer, crear y gestionar documentos en instancias Outline wiki (nube o autoalojado). `integration-driven`
- [google-workspace-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills) - Suite de integraciones Google Workspace: Gmail, Calendar, Chat, Docs, Sheets, Slides y Drive. `integration-driven`


## Seguridad y pruebas web

- [defense-in-depth](https://github.com/obra/superpowers/blob/main/skills/defense-in-depth) - Implementar pruebas multicapa y mejores prácticas de seguridad. `manifest-only`
- [ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) - Integrar Claude con FFUF (fuzzing) y analizar resultados de vulnerabilidades. `integration-driven`
- [owasp-security](https://github.com/agamm/claude-code-owasp) - OWASP Top 10:2025, ASVS 5.0 y seguridad de IA Agéntica. Checklists de revisión de código y patrones seguros para más de 20 lenguajes. `rule-based`
- [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging) - Usar al encontrar cualquier bug, fallo de prueba o comportamiento inesperado, antes de proponer correcciones. `manifest-only`
- [Trail of Bits Security Skills](https://github.com/trailofbits/skills) - Skills de seguridad para análisis estático con CodeQL/Semgrep, análisis de variantes, auditoría de código y verificación de correcciones. `rule-based`
- [varlock-claude-skill](https://github.com/wrsmith108/varlock-claude-skill) - Gestión segura de variables de entorno asegurando que los secretos nunca aparezcan en sesiones de Claude, terminales, logs o commits git. `manifest-only`
- [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) - Kit de herramientas para interactuar y probar aplicaciones web locales usando Playwright. `script-backed`


## Utilidades y automatización

- [file-organizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) - Organiza inteligentemente archivos y carpetas en tu computadora. `script-backed`
- [invoice-organizer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/invoice-organizer/SKILL.md) - Organiza automáticamente facturas y recibos para preparación de impuestos. `script-backed`
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - Plantilla / ayudante para construir nuevos skills de Claude. `manifest-only`
- [template-skill](https://github.com/anthropics/skills/tree/main/template) - Esqueleto mínimo para la estructura de un nuevo proyecto de skill. `manifest-only`
- [agentfund-mcp](https://github.com/RioTheGreat-ai/agentfund-mcp) - Crowdfunding para agentes IA. Escrow basado en hitos en la cadena Base. `integration-driven`
- [pinme](https://github.com/glitternetwork/skills/tree/main/pinme) - Herramienta de despliegue frontend sin configuración. Sin servidores, sin cuentas, sin setup. `script-backed`


## Referencias

- [Agent Skills specification](http://agentskills.io)
- [Creating custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [anthropics/skills template](https://github.com/anthropics/skills/tree/main/template)
- [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills)
