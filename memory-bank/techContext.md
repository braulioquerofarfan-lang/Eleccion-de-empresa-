# Tech Context — Nexova Solutions

## Stack actual de la empresa (sistemas de Nexova)
Desde BRIEFING.md, «Tecnología e Infraestructura»: HubSpot (CRM), Zendesk legacy (helpdesk), Google Workspace, ATS hecho a medida de los años 2010 y hojas de cálculo como sistemas de gestión. Sin telemetría ni logging centralizado; despliegues manuales; las caídas se conocen por los usuarios.

## Stack del monorepo (entorno de desarrollo)
- Python 3.12 y Node 22: `.devcontainer/devcontainer.json:5-12`.
- Gestores: uv para Python y pnpm activado mediante Corepack para JS: `.devcontainer/devcontainer.json:41-42`.
- `packages/shared/` contiene el paquete privado `@repo/shared-types`, versión `0.0.1`, con `Id` y `BaseEntity` de ejemplo: `packages/shared/package.json:2-5`; `packages/shared/types/index.ts:1-13`.
- No hay herramienta de monorepo declarada (NO ENCONTRADO).
- Las apps todavía no existen.

## Mapa del monorepo
| Carpeta | Propósito (según su README) | Estado (vacía / plantilla / con código) |
|---|---|---|
| `agents/` | Agentes de IA. (`agents/README.md`) | plantilla: `_template/` y `tools/` |
| `data/` | Datasets, pipelines y evaluación. (`data/raw/README.md`, `data/pipelines/README.md`, `data/process/README.md`, `data/eval/README.md`) | vacía (subcarpetas preparadas) |
| `docs/` | Documentación transversal. (`docs/README.md`) | vacía |
| `infra/` | Configuraciones de infraestructura. (`infra/README.md`) | vacía |
| `internal/` | Herramientas y utilidades internas estructuradas. (`internal/README.md`) | vacía |
| `mcps/` | Servidores MCP. (`mcps/README.md`) | vacía |
| `packages/` | Paquetes compartidos reutilizables. (`packages/README.md`) | con código: `shared/` incluye tipos de ejemplo |
| `scripts/` | Scripts de ayuda. (`scripts/README.md`) | vacía |
| `services/` | Servicios backend, APIs y workers. (`services/README.es.md`) | vacía |
| `shared/` | Recursos compartidos no empaquetados. (`shared/README.md`) | vacía |
| `skills/` | Skills reutilizables para agentes. (`skills/README.md`) | plantilla: `code-review/`, `data-analysis/`, `research/`, `_template/` |
| `uis/` | Aplicaciones frontend, incluidas website y backoffice. (`uis/README.es.md`) | vacía |
| `workflows/` | Flujos y automatizaciones. (`workflows/README.md`) | vacía |

## Dónde va el código de producto (cuando se cree)
- `uis/website`: web corporativa pública (ruta `/`, marca y copy alineados con BRIEFING.md).
- `uis/backoffice`: app interna (layout propio, separado del sitio público; vista de entrada en `/`).
- `services/`: APIs y servicios backend, incluidos workers.
- Los README indican que `uis/` centraliza aplicaciones frontend y organiza subcarpetas por áreas, cada una con documentación; `services/` centraliza lógica backend, APIs y consumidores de colas, con cada servicio concreto documentado: `uis/README.es.md`; `services/README.es.md`.
- Leer el README de la carpeta antes de crear nada; no crear árboles paralelos de frontend o API fuera de estas rutas.

## `.agents/` vs `agents/` y `skills/`
- `.agents/`: configuración del agente de código (reglas en `.agents/rules/` y skills de desarrollo en `.agents/skills/<skill>/SKILL.md`).
- `agents/` y `skills/`: código de PRODUCTO (agentes e integraciones de Nexova). Hoy contienen andamiaje de plantilla: `agents/_template/`, `agents/tools/`, `skills/_template/`, `skills/code-review/`, `skills/data-analysis/` y `skills/research/`.
- No mezclarlos: una skill de desarrollo nunca va en `skills/`.

## Decisiones tomadas
| # | Decisión | Motivo | Fecha |
|---:|---|---|---|
| 1 | BRIEFING.md = copia de CONTEXT.md (fuente única); CONTEXT.es.md apunta a él. | Las instrucciones del curso piden BRIEFING.md y la plantilla usa CONTEXT.md. | 2026-12-06 |
| 2 | El contexto para agentes vive en memory-bank/, AGENTS.md y .agents/. | Requisito del tech lead: el agente lee el contexto antes de tocar nada. | 2026-12-06 |
| 3 | Las convenciones de commits, ramas y PR se definen en AGENTS.md. | La plantilla no define ninguna (NO ENCONTRADO en README). | 2026-12-06 |
| 4 | El código de producto va en la carpeta cuyo README corresponda (uis/, services/, agents/, skills/, packages/, workflows/, mcps/, data/…); nunca en árboles paralelos. | Evitar árboles paralelos. | 2026-12-06 |
| 5 | El paso 4 («Banco de memoria») del flujo de AGENTS.md se ejecuta siempre con la skill update-memory-bank. | Las skills de memory-bank revisadas en skills.sh no encajan con la estructura local; la más completa instala hooks y scripts globales. | 2026-12-08 |

## Restricciones técnicas
- Python 3.12 / Node 22, según `.devcontainer/devcontainer.json:5-12`.
- No modificar el andamiaje de plantilla sin confirmación.
- Scoring de CVs explicable, según BRIEFING.md («¿Por qué elegir Nexova?»).
- SLA de soporte comprometido de 24 h, según BRIEFING.md («Atención al Cliente»).
