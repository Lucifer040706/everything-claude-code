# Plan Ambicioso ECC 2.0 — Fases 2 al 7

> **Última actualización:** 18 de mayo de 2026
> **Autor:** Revisión completa con investigación de repositorios verificados de GitHub
> **Estado de Fase 1:** EN CURSO — no se toca hasta que termine (deadline: 24 mayo 2026)

---

## Estado Actual — Fase 1 (No se modifica)

Estás en la **Fase 1: Lanzamiento GA, Naming y Publicación de Plugins**.

| Elemento | Estado |
|---|---|
| Cola de PRs e Issues | ✅ 0 abiertos |
| Harness audit | ✅ 70/70 |
| Observability readiness | ✅ 21/21 |
| Naming matrix rc.1 | ✅ Completo |
| Preview pack ECC 2.0 | ⚠️ Necesita aprobación final |
| Publicación plugin Claude/Codex | ⚠️ Necesita aprobación explícita |
| Billing gate Marketplace Pro | ❌ Bloqueado por ITO-61 |
| Social y anuncios | ❌ Necesitan URLs reales |

---

## Errores Encontrados y Corregidos

Estos son los problemas que el chat normal no detectó:

### Error 1 — Fecha Imposible en Fase 7
La Fase 7 tenía fecha objetivo **15 junio**, que es 6 días **antes** que la Fase 6 (21 junio). Cronológicamente imposible.
- **Corrección:** Fase 7 movida al **12 julio 2026**.

### Error 2 — Issue #5 Sin Cuerpo
El bundle de Phase 1 listaba 5 issues (#421 al #425) pero solo tenía 4 cuerpos escritos. El Issue #425 *"Define governance and visibility past the tool call"* estaba completamente vacío.
- **Corrección:** Cuerpo completo redactado y añadido.

### Error 3 — WORKING-CONTEXT.md Obsoleto (40 días)
El archivo decía versión `v1.10.0` con fecha `8 abril 2026`. El proyecto está en `2.0.0-rc.1`.
- **Corrección:** Actualizado al estado real de mayo 2026 con instrucción de auto-regeneración semanal.

### Error 4 — Sin Integración Cross-Repo
El roadmap ignoraba completamente `superpowers` y `llmfit`, que son repositorios del mismo proyecto.
- **Corrección:** Cada fase 2-7 tiene metodología obligatoria con skills específicas de los 3 repos.

### Error 5 — Fases 3 y 4 Imposiblemente Comprimidas
Solo había 3 días entre el fin de Fase 3 (7 junio) y el fin de Fase 4 (10 junio). Imposible en la práctica.
- **Corrección:** Fase 4 movida al 17 junio. Resto de fases reajustadas.

---

## Repositorios Verificados Incorporados al Plan

Investigación realizada el 18 mayo 2026. Todos con más de 900 estrellas y actualizados esta semana.

### Para Observabilidad y HUD (Fase 3)
| Repositorio | Estrellas | Para qué sirve |
|---|---|---|
| `langfuse/langfuse` | 27,418 ⭐ | Trazas OpenTelemetry de sesiones de agente, datasets de evaluación, métricas |
| `Arize-ai/phoenix` | 9,731 ⭐ | Observabilidad de LLMs con evals y gestión de prompts |
| `Arize-ai/openinference` | 976 ⭐ | Instrumentación OTel para LangChain, MCP, OpenAI, Vercel AI SDK |
| `openlit/openlit` | 2,450 ⭐ | Observabilidad OTel-native con monitoreo de GPU y guardrails |
| `AgentOps-AI/agentops` | 5,561 ⭐ | Monitoreo de agentes, tracking de costos, benchmarking |
| `thedotmack/claude-mem` | 76,575 ⭐ | Contexto persistente entre sesiones para Claude Code, Codex, Gemini |

### Para Evaluación de Calidad (Fase 4)
| Repositorio | Estrellas | Para qué sirve |
|---|---|---|
| `promptfoo/promptfoo` | 21,372 ⭐ | Tests de prompts y agentes, red-teaming, escaneo de vulnerabilidades de IA. Usado por OpenAI y Anthropic |
| `confident-ai/deepeval` | 15,528 ⭐ | Métricas de evaluación de LLMs (faithfulness, relevancy, hallucination) |
| `vibrantlabsai/ragas` | 13,949 ⭐ | Evaluación de calidad de RAG (precisión de contexto, recall) |
| `mlflow/mlflow` | 25,993 ⭐ | Tracking de experimentos de IA, comparación entre versiones de modelos |
| `comet-ml/opik` | 19,335 ⭐ | Debug, evaluación y monitoreo de apps LLM y workflows agénticos |

### Para Seguridad (Fase 5)
| Repositorio | Estrellas | Para qué sirve |
|---|---|---|
| `Tencent/AI-Infra-Guard` | 3,743 ⭐ | Red teaming completo: Agent Scan, Skills Scan, MCP Scan, jailbreak evaluation |
| `splx-ai/agentic-radar` | 969 ⭐ | Escáner de seguridad para workflows agénticos y MCP |
| `msoedov/agentic_security` | 1,875 ⭐ | Fuzzing y scanning de vulnerabilidades LLM, kit de ataques de jailbreak |

### Para Workflows y Billing (Fase 6)
| Repositorio | Estrellas | Para qué sirve |
|---|---|---|
| `triggerdotdev/trigger.dev` | 14,965 ⭐ | Workflows de IA gestionados, jobs en background, scheduler, soporte MCP |
| `langgenius/dify` | 141,801 ⭐ | Plataforma de workflows agénticos en producción con 100+ integraciones LLM |
| `crewAIInc/crewAI` | 51,661 ⭐ | Orquestación de agentes autónomos con roles para tareas complejas |

### Para Descubrimiento de MCP (Fase 2)
| Repositorio | Estrellas | Para qué sirve |
|---|---|---|
| `appcypher/awesome-mcp-servers` | 5,544 ⭐ | Índice canónico de servidores MCP |
| `Pimzino/spec-workflow-mcp` | 4,183 ⭐ | Servidor MCP con dashboard en tiempo real para workflows de desarrollo |

---

## Metodología Obligatoria — Los 3 Repositorios del Proyecto

Todas las fases 2 al 7 usan esta secuencia obligatoria tomada de `superpowers`:

```
1. brainstorming        → Refinar alcance antes de escribir código
2. using-git-worktrees  → Worktree aislado, baseline de tests limpio
3. writing-plans        → Tareas de 2-5 minutos con rutas exactas de archivos
4. subagent-driven-dev  → Un subagente por tarea, revisión en 2 etapas
5. test-driven-dev      → RED → GREEN → REFACTOR sin excepciones
6. requesting-code-review → Checklist antes de abrir PR
7. finishing-branch     → Verificar suite completa, decidir merge/PR/descartar
```

Y antes de cualquier decisión de routing de modelos:
```bash
llmfit recommend --use-case coding --json --limit 5
llmfit recommend --use-case reasoning --json --limit 5
```

---

## Fase 2 — Matriz de Adaptadores + Hub de Integración MCP

**Fecha objetivo:** 31 mayo 2026
**Duración:** ~7 días desde inicio de Fase 2

### Qué se construye
Una matriz viva de compatibilidad entre harnesses, con health checks automatizados en CI, mapeo de servidores MCP por harness, y recomendaciones de modelos por hardware.

### Qué había antes
Solo un documento estático con una tabla de adaptadores.

### Nuevas capacidades

**1. Health Check CI Automatizado**
Cada PR que toque configuraciones de harness ejecuta un job que emite una tabla pass/fail por adaptador. Ya no se descubre que un adaptador está roto en producción.

**2. Sub-matriz de MCP**
Mapea qué servidores del índice `awesome-mcp-servers` son compatibles con cada harness, con ruta de instalación y clasificación de riesgo. Primer catálogo estructurado de MCP por plataforma.

**3. Recomendaciones de Modelos por Hardware**
Cada fila de la matriz incluye la recomendación de `llmfit recommend --json` para ese harness. Un operador con MacBook M2 y un operador con RTX 4090 ven recomendaciones diferentes para el mismo adaptador.

**4. API Pública del Scorecard**
Endpoint `/api/adapter-matrix` devuelve la matriz completa como JSON. Equipos pueden consumirlo en sus propios dashboards.

**5. Comando `npm run harness:adapter-health`**
Emite JSON con estado actual por adaptador y diff respecto al último run.

### Skills que se activan
- `superpowers/brainstorming` → enumerar todas las superficies antes de escribir filas
- `superpowers/writing-plans` → una tarea por fila de adaptador
- `superpowers/subagent-driven-development` → familias de adaptadores en paralelo
- `superpowers/test-driven-development` → health check CI escrito test-first
- `everything-claude-code/workspace-surface-audit` → detección automática de dirs de harness
- `everything-claude-code/agent-architecture-audit` → verificar límites de adaptador
- `llmfit recommend --json` → capturar baseline de hardware del operador

### Plan de contingencia
Si la sub-matriz MCP bloquea el deadline, entregar primero la matriz core y trackear MCP como fast-follow en ITO-60.

---

## Fase 3 — HUD Terminal, Observabilidad, Control de Sesiones y Telemetría de Costos

**Fecha objetivo:** 7 junio 2026
**Duración:** ~7 días

### Qué se construye
Un HUD de terminal completo para sesiones de Claude Code (brecha real en el ecosistema — no existe nada similar con más de 100 estrellas), integración con AgentOps para tracking de costos, trazas OpenTelemetry vía langfuse, y un panel web espejo.

### Qué había antes
Observabilidad básica en JSONL, snapshots de sesión, sin HUD interactivo.

### Por qué es una oportunidad
La investigación de repositorios confirmó que **no existe un HUD de terminal bien mantenido específicamente para Claude Code**. El repo más cercano (`AgentOps-AI/agentops`) es un SDK Python, no un TUI. Construirlo es una ventaja diferencial real para ECC.

### Nuevas capacidades

**1. Terminal HUD — `ecc hud`**
Dashboard interactivo navegable por teclado (mismo stack de `ratatui` que usa llmfit) que muestra en tiempo real:
- Agente activo y acción en curso
- Log de tool calls de la sesión
- Porcentaje de presupuesto de contexto consumido
- Costo acumulado de la sesión
- Worktrees activos y estado de cada uno
- Profundidad de cola de tareas
- Señales de riesgo (AgentShield findings activos)

**2. Integración AgentOps**
Emite eventos de sesión al SDK de AgentOps como backend opcional de telemetría: costo por sesión, conteo de tool calls, tasa de error, eventos de handoff entre agentes.

**3. Trazas OpenTelemetry → Langfuse**
Cada sesión de Claude Code exporta trazas OTel a langfuse: un span por tool call, span padre por turno de agente, span raíz de sesión. Habilita comparación entre sesiones y detección de regresiones.

**4. `ecc session snapshot --export json`**
Escribe un archivo de estado de sesión compatible con el contrato de session-adapter de Fase 1. Exportable para handoffs, Linear, y GitHub.

**5. Panel de Costos con llmfit**
La API REST de `llmfit serve` (puerto 8181) se integra en el panel del HUD mostrando tok/s y uso de VRAM para cualquier proveedor local activo (Ollama, MLX, llama.cpp) junto a los costos de la API de Claude.

**6. Dashboard Web — `ecc hud --web`**
Espejo web del HUD terminal en puerto 8181 para acceso remoto del operador, usando la misma capa de datos que el TUI.

### Skills que se activan
- `superpowers/using-git-worktrees` → worktree `hud-v1` antes de cualquier código de TUI
- `superpowers/subagent-driven-development` → capa de datos, TUI, AgentOps, langfuse y web en paralelo
- `superpowers/test-driven-development` → cada método de la capa de datos tiene unit test antes del TUI
- `everything-claude-code/dmux-workflows` → plano de control de sesión mapeado a primitivos dmux
- `everything-claude-code/context-budget` → panel de contexto del HUD usa este skill
- `everything-claude-code/strategic-compact` → formato de snapshot usa compresión estratégica
- `llmfit bench` → capturar baseline de tok/s antes de integrar panel de costos

### Plan de contingencia
El HUD terminal es el MVP. Si el desarrollo TUI se alarga, entregar solo el dashboard web y trackear el TUI `ratatui` como fast-follow.

---

## Fase 4 — Loop de Evaluación Auto-Mejora, Promptfoo y Quality Gates de Skills

**Fecha objetivo:** 17 junio 2026
**Duración:** ~10 días

> **Nota:** El target original era 10 junio — solo 3 días después de Fase 3. Imposible. Movido a 17 junio.

### Qué se construye
Un sistema de evaluación automatizado y respaldado por CI que prueba cada skill con promptfoo, mide calidad con deepeval, trackea experimentos con MLflow y crea un loop de auto-mejora donde los fallos de red-team alimentan nuevas reglas en `rules/`.

### Qué había antes
Un prototipo de evaluación read-only, sin integración CI, sin métricas automatizadas, sin feedback loop.

### Nuevas capacidades

**1. Tests de Skills con Promptfoo**
Cada skill en `skills/` tiene un `promptfooconfig.yaml` con mínimo 3 casos de test (happy path, edge case, adversarial). `npm run eval:skills` ejecuta todos y reporta tasa de pase.

**2. Gates de Métricas con DeepEval en CI**
PRs que toquen skills marcadas como `factual` requieren evidencia de deepeval:
- Faithfulness ≥ 0.80
- Answer Relevancy ≥ 0.85
- Hallucination ≤ 0.15

**3. Datasets Dorados en Langfuse**
Las 20 skills más usadas tienen trazas doradas almacenadas como datasets en langfuse. Se re-ejecutan en cada bump de versión mayor.

**4. Dashboard Pass@k**
Las skills se puntúan en 5 runs repetidos. Skills con pass@3 < umbral aparecen en el harness audit como "necesita revisión". La fiabilidad del agente se mide con datos reales.

**5. MLflow Experiment Tracking**
Todos los runs de evaluación se loggean como experimentos MLflow con artefactos de entrada, conteo de findings, distribución de severidad y tiempo de ejecución. Comparación entre versiones en `/dashboard/experiments`.

**6. Loop de Auto-Mejora (eval-to-rule pipeline)**
Los fallos de red-team de promptfoo retroalimentan `rules/` y `CLAUDE.md` a través de un pipeline estructurado. Ninguna regla se propone sin un run de evaluación confirmatorio. El loop sigue el patrón GAN del skill `gan-style-harness`: el generador propone cambios, el discriminador evalúa, ambos mejoran.

**7. Red-Team Gate en CI**
`npm run eval:red-team` ejecuta el corpus de inyección de AgentShield contra el surface activo de `CLAUDE.md` y reglas. Bloquea merge si algún escenario HIGH severity pasa.

### Skills que se activan
- `superpowers/brainstorming` → definir "qué es una skill que pasa" antes de escribir configuración
- `superpowers/test-driven-development` → el runner de evaluación se desarrolla test-first
- `superpowers/verification-before-completion` → re-ejecutar todas las evaluaciones en main antes de cerrar
- `everything-claude-code/eval-harness` → orquestador top-level; promptfoo y deepeval son invocados por él
- `everything-claude-code/mle-workflow` → convenciones de setup de MLflow
- `everything-claude-code/gan-style-harness` → pattern del loop adversarial
- `everything-claude-code/verification-loop` → gate de promoción del loop auto-mejora
- `everything-claude-code/agent-eval` → evaluación de calidad de agentes individuales
- `llmfit bench --provider ollama --quality` → seleccionar mejor modelo local para tareas de evaluación

### Plan de contingencia
Si promptfoo y deepeval se alargan, entregar datasets de langfuse y dashboard pass@k. MLflow y deepeval son fast-follow en ITO-62.

---

## Fase 5 — Plataforma de Seguridad AgentShield + Red-Team con IA + Cumplimiento OWASP LLM

**Fecha objetivo:** 24 junio 2026
**Duración:** ~7 días

> **Nota:** Target original era 14 junio. Movido a 24 junio para secuencia realista después de Fase 4.

### Qué se construye
Una plataforma de seguridad cross-validada contra tres frameworks independientes (AgentShield, AI-Infra-Guard de Tencent, agentic-radar) con cumplimiento de OWASP LLM Top 10, generación de SBOM con CycloneDX, y un gate de red-team en CI que bloquea merges ante ataques HIGH severity.

### Qué había antes
AgentShield con su propio corpus, SARIF output, policy packs, sin validación cruzada, sin cumplimiento OWASP formal, sin SBOM.

### Nuevas capacidades

**1. Checker de Cumplimiento OWASP LLM Top 10 (2025)**
GitHub Action que evalúa las 10 categorías de OWASP LLM Top 10:
- LLM01: Prompt Injection
- LLM02: Sensitive Information Disclosure
- LLM03: Supply Chain
- LLM04: Data and Model Poisoning
- LLM05: Improper Output Handling
- LLM06: Excessive Agency
- LLM07: System Prompt Leakage
- LLM08: Vector and Embedding Weaknesses
- LLM09: Misinformation
- LLM10: Unbounded Consumption

Cada categoría tiene ≥5 fixtures. La action emite score (pass/warn/fail) por categoría en cada PR.

**2. Corpus AI-Infra-Guard (Tencent)**
50+ nuevas reglas de detección integradas de AI-Infra-Guard incluyendo Agent Scan, Skills Scan y MCP Scan. El corpus de AgentShield se amplía sustancialmente con cobertura probada en entornos de producción de Tencent.

**3. Pack de Amenazas MCP (agentic-radar)**
Nuevo policy pack "MCP Threat" basado en los patrones de `splx-ai/agentic-radar`:
- Inyección de prompt vía MCP
- Hijacking de tool calls
- Suplantación de servidor MCP

**4. Corpus de Jailbreak (agentic_security)**
30+ variantes de jailbreak y ataques de confusión de roles de `msoedov/agentic_security` añadidos al benchmark de regresión de inyección de prompts.

**5. SBOM con CycloneDX**
`npm run sbom:generate` produce inventario de componentes legible por máquina para npm, pip y Rust crates. Se publica como artefacto de release y se verifica en Supply-Chain Watch.

**6. Red-Team Gate con Promptfoo**
`npm run security:red-team` ejecuta el corpus de inyección completo contra el surface activo. Bloquea merge si algún escenario HIGH severity pasa.

**7. Scoring de Confianza Cross-Scanner**
Los findings confirmados por ≥2 scanners se marcan como **HIGH confidence**. Los findings de solo un scanner se marcan como **REVIEW**. Elimina la fatiga de alertas y prioriza trabajo de remediación.

### Skills que se activan
- `superpowers/systematic-debugging` → para cada clase de falso positivo, proceso de 4 fases: reproducir, aislar, corregir, verificar
- `superpowers/test-driven-development` → nuevas reglas test-driven: fixture fallida → scanner no detecta → añadir regla → scanner detecta
- `superpowers/requesting-code-review` → sección de comparación cross-scanner requiere revisión dedicada
- `everything-claude-code/the-security-guide` → todas las nuevas reglas pasan el checklist del security guide
- `everything-claude-code/agent-architecture-audit` → pack de amenazas MCP revisado contra el contrato de session-adapter
- `everything-claude-code/santa-method` → clasificar cada patrón de AI-Infra-Guard como Bueno/Malo/Revisar antes de añadir al corpus
- `everything-claude-code/security-review` → nuevos policy packs pasan por el skill de security-review completo
- `llmfit recommend --use-case coding` → seleccionar modelo local óptimo para checker de cumplimiento OWASP

### Plan de contingencia
Checker OWASP y CycloneDX SBOM son MVPs. Si el scoring cross-scanner se alarga, lanzarlo como fast-follow en ITO-63.

---

## Fase 6 — ECC Tools: Billing, Análisis Profundo, PR Checks, Sync y Motor de Optimización de Costos

**Fecha objetivo:** 5 julio 2026
**Duración:** ~11 días

> **Nota:** Target original era 21 junio. Movido a 5 julio para secuencia realista.

### Qué se construye
El original más: un motor de optimización de costos impulsado por llmfit, sincronización bidireccional Linear ↔ GitHub (no solo unidireccional), un dashboard de telemetría de billing en tiempo real, y tracking de experimentos MLflow para todos los hosted analysis jobs.

### Qué había antes
Jobs de análisis hospedados, billing gate, PR checks, sync Linear unidireccional.

### Nuevas capacidades

**1. Motor de Optimización de Costos**
`npm run cost:optimize` llama a `llmfit recommend --json` contra los patrones de uso actuales y emite una lista rankeada de sustituciones de modelos que mantienen calidad mientras reducen costo de inferencia. Ningún cambio de routing se aprueba sin evidencia del motor.

**2. Sync Bidireccional Linear ↔ GitHub**
Los cambios de status en Linear se propagan a labels de issues de GitHub. Los merges de PRs en GitHub actualizan el status del issue en Linear. Implementado vía Linear webhooks + GitHub App, no polling.

**3. Dashboard de Telemetría de Billing en Tiempo Real**
En `/dashboard/billing` (mismo Cloudflare Worker): gasto diario por proveedor, modelo y tipo de job; alertas de anomalía cuando el costo supera en >20% la media de los últimos 7 días.

**4. MLflow en Hosted Analysis Jobs**
Cada uno de los 6 jobs hospedados (ci-diagnostics, security-evidence, harness-compat, ref-eval, ai-routing, team-backlog) logea cada run como experimento MLflow con artefactos de entrada, conteo de findings, distribución de severidad y tiempo de ejecución. Comparación entre runs en `/dashboard/experiments`.

**5. Tracking de Costos AgentOps**
Cada llamada a modelo en jobs de análisis hospedados emite un evento AgentOps con conteo de tokens, ID de modelo y estimación de costo.

### Skills que se activan
- `superpowers/executing-plans` → milestone con mayor conteo de tareas; ejecución por lotes con checkpoints humanos explícitos
- `superpowers/dispatching-parallel-agents` → los 6 jobs hospedados corren como subagentes en paralelo
- `superpowers/finishing-a-development-branch` → cambios de billing y pagos siguen el flujo completo con decisión explícita de merge
- `everything-claude-code/production-scheduling` → motor de optimización de costos usa patrones de rate limiting y gestión de cola
- `everything-claude-code/plan-orchestrate` → los 6 jobs orquestados con convenciones de `plan-orchestrate`
- `everything-claude-code/context-budget` → cada job trackea su propio presupuesto de contexto
- `everything-claude-code/cost-tracking` → reporting de costos usa el modelo contable de `cost-tracking`
- `everything-claude-code/token-budget-advisor` → decisiones de routing validadas contra umbrales de `token-budget-advisor`
- `llmfit recommend --use-case coding --json --limit 10` → datos semilla del motor de optimización, cacheados en `data/model-recommendations.json`

### Plan de contingencia
Si el billing gate no se verifica antes del deadline, entregar el motor de optimización de costos y el sync bidireccional primero. El anuncio de billing permanece bloqueado en ITO-61.

---

## Fase 7 — Auditoría de Legados, Salvage, Arqueología del Repo y Cierre de Deuda de Documentación

**Fecha objetivo:** 12 julio 2026
**Duración:** ~7 días

> **Error crítico corregido:** El target original era **15 junio** — 6 días ANTES que la Fase 6 (21 junio). Cronológicamente imposible. Corregido a **12 julio**.

### Qué se construye
Más que el original: detección automática de legados en CI, inventario de deuda de documentación, proceso de graduación de skills generadas a curadas, auto-regeneración de WORKING-CONTEXT.md, y verificación de consistencia cross-repo entre los 3 repositorios del proyecto.

### Qué había antes
Inventario manual de legados, política de salvage de PRs obsoletos, sin automatización.

### Nuevas capacidades

**1. CI de Detección de Legados Automatizado**
`npm run audit:legacy` escanea `legacy-command-shims/`, `~/.cluster-swarm/handoffs/` y directorios `_legacy-*` emitiendo un inventario legible por máquina con fecha de última modificación, tamaño y clasificación de salvage.

**2. Inventario de Deuda de Documentación**
`docs/debt-inventory.md`: todos los docs con más de 90 días sin PR vinculado se marcan. Los docs obsoletos se actualizan, archivan o eliminan con nota de salvage.

**3. Proceso de Graduación de Skills**
Skills generadas/importadas en `~/.claude/skills/` con ≥30 días en uso en producción se revisan contra los criterios del skill `writing-skills`. Las que pasan se promueven a `skills/` con metadatos de provenance completos:
- Origen
- Fecha de importación
- Run de validación
- Revisor

**4. Auto-Regeneración de WORKING-CONTEXT.md**
Tras el cierre de esta fase, el archivo se regenera desde el estado actual del repo usando `skill-stocktake` + `codebase-onboarding` como fuente de verdad. Cadencia: semanal, después de cada milestone mayor. **Nunca más editado a mano.**

**5. Purgador de Handoffs Huérfanos**
Entradas en `~/.cluster-swarm/handoffs/` con más de 60 días y sin link a issue Linear abierto o PR se archivan en `docs/handoffs/archive/` con entrada en el manifiesto.

**6. Check de Consistencia Cross-Repo**
Verificar que `superpowers`, `llmfit` y `everything-claude-code` están en versiones compatibles de dependencias compartidas (Node >=18, Rust stable) y que ningún repo tiene ramas `main` con divergencia activa del estado de release.

### Skills que se activan
- `superpowers/brainstorming` → sesiones de triage para el inventario de legados; nada se elimina sin triage
- `superpowers/writing-plans` → el plan de salvage documenta PR fuente, ruta de skill objetivo y adaptaciones requeridas
- `superpowers/receiving-code-review` → todos los ports de salvage requieren revisión que confirme que no hay leakage de runtime externo ni paths personales
- `everything-claude-code/skill-stocktake` → audit automatizado confirma que el conteo público de skills coincide con el surface de exportación de `agent.yaml`
- `everything-claude-code/codebase-onboarding` → regeneración de WORKING-CONTEXT.md usa el output de este skill
- `everything-claude-code/rules-distill` → items de deuda de documentación que representan reglas implícitas del proyecto se destilan en entradas explícitas de `rules/` en vez de eliminarse
- `llmfit recommend --use-case general --json` → si alguna graduación de skill involucra selección de LLM, capturar la recomendación por hardware como parte de los metadatos de provenance

### Plan de contingencia
Skills graduation y auto-regeneración de WORKING-CONTEXT.md son stretch goals. El entregable core es el inventario de legados, el purgador de handoffs y el inventario de deuda de documentación.

---

## Vista Rápida del Calendario

```
MAYO 2026
├─ 18 mayo  → Hoy (este plan creado)
└─ 24 mayo  → FASE 1 deadline (GA Release, Plugins, Billing gate)

JUNIO 2026
├─ 31 mayo  → FASE 2: Matriz Adaptadores + MCP Hub
├─ 07 jun   → FASE 3: Terminal HUD + Observabilidad
├─ 17 jun   → FASE 4: Eval Loop + Promptfoo + Quality Gates
└─ 24 jun   → FASE 5: AgentShield + OWASP + Red-Team

JULIO 2026
├─ 05 jul   → FASE 6: Billing + Deep Analysis + Cost Optimizer
└─ 12 jul   → FASE 7: Legacy Audit + Skills Graduation
```

---

## Resumen de Skills por Fase

| Fase | Superpowers | ECC Skills | llmfit |
|---|---|---|---|
| 2 | brainstorming, writing-plans, subagent-dev, TDD, code-review | workspace-surface-audit, agent-architecture-audit, skill-stocktake | `recommend --json` por adaptador |
| 3 | using-git-worktrees, subagent-dev, TDD | dmux-workflows, context-budget, strategic-compact | `serve` en HUD, `bench` baseline |
| 4 | brainstorming, TDD, verification-before-completion | eval-harness, mle-workflow, gan-style-harness, verification-loop, agent-eval | `bench --quality` para selección de modelo eval |
| 5 | systematic-debugging, TDD, requesting-code-review | the-security-guide, agent-architecture-audit, santa-method, security-review | `recommend` para checker OWASP |
| 6 | executing-plans, dispatching-parallel-agents, finishing-branch | production-scheduling, plan-orchestrate, context-budget, cost-tracking, token-budget-advisor | `recommend --json` weekly, caché en `data/` |
| 7 | brainstorming, writing-plans, receiving-code-review | skill-stocktake, codebase-onboarding, rules-distill | `recommend --general` para provenance de skills |

---

*Documento generado el 18 mayo 2026. Fase 1 no fue modificada. Este plan cubre exclusivamente las Fases 2-7.*
