# AGENTS.md — Monorepo de Nexova Solutions
Protocolo obligatorio para cualquier agente de código en este repositorio.

## 1. Al iniciar cada sesión (lectura obligatoria, en este orden)
1. Lee `memory-bank/projectbrief.md`: negocio, problema y restricciones.
2. Lee `memory-bank/techContext.md`: stack, mapa de carpetas y decisiones.
3. Lee `memory-bank/progress.md`: estado actual y próximos pasos.
4. Lee las reglas de `.agents/rules/` cuyo alcance aplique a la tarea.
5. Lee `BRIEFING.md` solo si la tarea necesita datos de dominio que no estén en el banco de memoria.
No escribas código ni modifiques archivos antes de completar esta lectura.

## 2. Dónde va cada cosa
- Coloca el código de producto en la carpeta cuyo README corresponda (`uis/website` = web pública, `uis/backoffice` = app interna, `services/` = APIs; ver `memory-bank/techContext.md`). Lee su README antes de crear nada. Nunca crees árboles paralelos.
- Usa `.agents/` para configuración del agente de código (`rules/` y `skills/`). Usa `agents/` y `skills/` para código de PRODUCTO. No los mezcles.

## 3. Flujo obligatorio antes de cada commit (en orden; no saltes pasos)
1. **Alcance:** confirma que los cambios se limitan a la tarea, están en la carpeta correcta según su README y no tocan zonas protegidas (sección 4).
2. **Verificación:** ejecuta los tests y el lint del área modificada si existen (Python con `uv`, JS/TS con `pnpm`, según el README del área). Si el área aún no tiene tests, decláralo en el PR. Nunca hagas commit con verificaciones fallando.
3. **Revisión del diff:** ejecuta `git status --short` y `git diff --stat`. Confirma que solo aparecen archivos de la tarea y que no hay secretos (`.env`, claves, tokens) ni artefactos (`node_modules/`, `dist/`, `__pycache__/`, `.venv/`).
4. **Banco de memoria:** ejecuta la skill `update-memory-bank` (`.agents/skills/update-memory-bank/SKILL.md`) y verifica sus criterios de aceptación. Si la skill emite «Requiere confirmación», detente y pregunta antes de seguir.
5. **Commit:** usa Conventional Commits con formato `<tipo>(<ámbito>): <descripción en español>`. Usa tipos `feat`, `fix`, `docs`, `chore`, `refactor` o `test` y ámbito del área tocada (por ejemplo: `memory-bank`, `uis-website`, `services`, `agents`). Trabaja solo en ramas `feature/<tema>`; nunca en `main`.
6. **Pull request:** abre un PR hacia `main` con resumen y resultado de los pasos 2 a 4. Haz merge solo después de la aprobación.

## 4. Zonas protegidas (no modificar sin confirmación explícita del desarrollador)
- `BRIEFING.md`, `CONTEXT.md` y `CONTEXT.es.md` (fuente de verdad del negocio).
- `memory-bank/projectbrief.md` (cámbialo solo si cambia el briefing).
- `AGENTS.md` y `.agents/` (protocolo y reglas del equipo).
- `.devcontainer/`, `.gitignore` y los README de la raíz y de cada carpeta.
- Andamiaje de plantilla: `agents/_template/`, `agents/tools/`, `skills/_template/`, `skills/code-review/`, `skills/data-analysis/`, `skills/research/` y `packages/shared/`.
- La rama `main`.

## 5. Cuándo detenerse y preguntar
- Detente si la fuente es contradictoria (por ejemplo, responsable de Ventas en `projectbrief.md`).
- Pregunta antes de crear una carpeta en la raíz, agregar una dependencia o incorporar una herramienta nueva (por ejemplo, una herramienta de monorepo).
- Detente si la tarea exige tocar una zona protegida.
- Si un requisito no está en el briefing ni en el banco de memoria, no lo supongas.

## 6. Reglas y skills disponibles
| Tipo | Archivo | Alcance o disparador |
|---|---|---|
| Regla | `.agents/rules/monorepo-structure.md` | Por patrón de archivo: `uis/**`, `services/**`, `agents/**`, `skills/**`, `packages/**` y demás carpetas de producto |
| Regla | `.agents/rules/memory-bank-sync.md` | Siempre activa |
| Skill | `.agents/skills/update-memory-bank/SKILL.md` | Paso 4 del flujo antes de cada commit; al cerrar una tarea o PR; «actualiza el banco de memoria» |

Las skills de `skills/` son código de producto, no skills de desarrollo.
