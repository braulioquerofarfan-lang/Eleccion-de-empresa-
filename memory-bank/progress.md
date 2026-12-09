# Progress — Nexova Solutions

> Última actualización: 2026-12-09 · Rama: feature/agents-infra

## Estado actual

- El monorepo contiene solo el andamiaje de la plantilla; no hay apps en uis/ ni services/ (ver techContext.md).
- Hito en curso: "Monorepo AI Setup" (infraestructura de agentes), pedido por el tech lead.

## Hito "Monorepo AI Setup"

| Entregable                                                            | Estado (✅ hecho / ⏳ pendiente) | Ubicación                                  |
| --------------------------------------------------------------------- | -------------------------------- | ------------------------------------------ |
| BRIEFING.md con el briefing de Nexova                                 | ✅                               | BRIEFING.md                                |
| CONTEXT.es.md sin placeholder                                         | ✅                               | CONTEXT.es.md                              |
| Banco de memoria (projectbrief, techContext, progress)                | ✅                               | memory-bank/                               |
| AGENTS.md (lectura inicial, flujo antes del commit, zonas protegidas) | ✅                               | AGENTS.md                                  |
| Regla de desarrollo con alcance                                       | ✅                               | .agents/rules/monorepo-structure.md        |
| Regla de sincronización del banco de memoria                          | ✅                               | .agents/rules/memory-bank-sync.md          |
| Skill de desarrollo con criterios de aceptación                       | ✅                               | .agents/skills/update-memory-bank/SKILL.md |
| Pull request y merge a main                                           | ⏳                               | —                                          |

## Próximos pasos previstos

1. Completar cualquier entregable pendiente del hito y abrir el PR.
2. Después del merge, siguiente línea de producto según la prioridad del equipo (company-choice.md): Operaciones de Selección: modelar candidatos y vacantes con interfaces, buscar y filtrar por habilidades, experiencia y disponibilidad, y un agente que entregue los 5 mejores candidatos por vacante. Es una prioridad del equipo, no un plan aprobado.

## Pendientes y riesgos
- Responsable de Ventas sin confirmar (Megan Clarke vs. Marcos Ibáñez; ver projectbrief.md).
- BRIEFING.md y CONTEXT.md deben mantenerse idénticos (decisión 1 de techContext.md).
- El paso 4 («Banco de memoria») de AGENTS.md se ejecuta siempre con la skill update-memory-bank (decisión 5 de techContext.md).

## Cómo mantener este archivo

- Actualizarlo en cada PR: estado del hito, próximos pasos y la fecha de "Última actualización".
- Un banco de memoria desactualizado deja de ser útil: si un cambio altera una decisión o una restricción, actualiza también techContext.md.
