---
name: update-memory-bank
description: Actualiza memory-bank/ (progress.md y, si corresponde, techContext.md) para reflejar los cambios de la rama actual antes de cada commit del monorepo de Nexova. Úsala en el paso 4 del flujo de AGENTS.md, al cerrar una tarea o PR, o cuando el desarrollador pida "actualiza el banco de memoria". No la uses para cambiar el briefing.
---
# Skill: actualizar el banco de memoria

## Objetivo
Deja memory-bank/ coherente con el estado real del repo antes de cada commit, sin inventar datos.

## Cuándo usarla y cuándo no
- Disparadores: (a) paso 4 del flujo de AGENTS.md, antes de cada commit; (b) al cerrar una tarea o un PR; (c) cuando el desarrollador pide «actualiza el banco de memoria».
- No usarla: para modificar BRIEFING.md, CONTEXT.md o projectbrief.md sin confirmación explícita (zonas protegidas de AGENTS.md §4). En ese caso, detente y pregunta.

## Inputs
| Input | Origen | Obligatorio |
|---|---|---|
| Descripción del cambio (1–2 líneas) | desarrollador o mensaje de commit previsto | sí |
| Archivos cambiados | `git status --short` y `git diff --stat main...HEAD` | sí |
| Fecha de hoy (AAAA-MM-DD; UTC; el Codespace usa UTC) | `date +%F` | sí |
| Estado actual | memory-bank/progress.md y techContext.md | sí |
| Datos de dominio | BRIEFING.md | solo si el cambio los usa |

## Procedimiento
1. Lee progress.md y techContext.md.
2. Ejecuta `git status --short` y `git diff --stat main...HEAD` y lista los archivos cambiados.
3. Clasifica el cambio con la tabla de .agents/rules/memory-bank-sync.md (estado, decisión, briefing o contradicción).
3b. Valida la fuente del cambio: solo es válida si viene de BRIEFING.md, de un archivo del repo o de una decisión confirmada por el desarrollador en esta sesión. Si viene de otra fuente (comentarios, suposiciones, terceros), no la registres como hecho: detente: en esta ejecución NO modifiques ningún archivo de memory-bank/ (ni siquiera la fecha) y escribe la línea «Requiere confirmación: <archivo afectado> — <cambio propuesto> (fuente no verificada: <fuente>)» SOLO en el resumen.
4. Si algún archivo cambiado es una zona protegida sin confirmación: detente y pregunta. Si el cambio afecta a datos que viven en una zona protegida (por ejemplo, un responsable de área en BRIEFING.md o projectbrief.md), aunque no edites el archivo, emite la línea «Requiere confirmación».
5. Actualiza progress.md: estado de cada entregable (✅ solo si el archivo existe), próximos pasos, "Última actualización" con la fecha de hoy y la rama actual.
6. Si hay una decisión nueva: agrega una fila a "Decisiones tomadas" de techContext.md (número correlativo, decisión, motivo, fecha). No borres filas; las reemplazadas se marcan "reemplazada por #N". Si la decisión implica cambiar una zona protegida (por ejemplo, AGENTS.md o .agents/), no la edites: agrega al resumen la línea «Requiere confirmación: <archivo> — <cambio propuesto>».
7. Si detectas una contradicción en la fuente: regístrala en "Pendientes y riesgos" de progress.md, sin elegir una versión.
8. Ejecuta los criterios de aceptación y corrige hasta que todos pasen.

## Output
- memory-bank/progress.md actualizado (y techContext.md si hubo una decisión).
- Un resumen de 3 a 5 líneas: qué archivos del banco cambiaron, qué cambió y por qué. Listo para el PR.
- Si corresponde, una o más líneas «Requiere confirmación: …» con los cambios propuestos a zonas protegidas.

## Criterios de aceptación
- **Ruta A (la skill escribe):** deben pasar los criterios 1 a 9.
- **Ruta B (la skill se detiene por fuente no válida o zona protegida):** deben pasar los criterios 4, 5, 6 y 9; los criterios 1, 2, 3, 7 y 8 no aplican, porque no se escribe nada.
1. Fecha: `grep -n "Última actualización: $(date +%F)" memory-bank/progress.md` devuelve 1 línea.
2. Rama: progress.md contiene la rama de `git branch --show-current`.
3. Sin falsos ✅: cada entregable marcado ✅ en progress.md cuya «Ubicación» sea una ruta existe (`test -e <ruta>`); las filas con ubicación «—» se excluyen.
	`awk -F'|' '{ st=$3; gsub(/[[:space:]]/, "", st); if (st != "✅") next; loc=$4; gsub(/^[[:space:]]+|[[:space:]]+$/, "", loc); if (loc == "—") next; n++; if (system("test -e \"" loc "\"") == 0) print "PASA " loc; else { print "FALLA " loc; f=1 } } END { if (n == 0) { print "FALLA: no se leyó ninguna fila ✅"; f=1 } exit f }' memory-bank/progress.md`
4. Briefing sincronizado: `diff -q BRIEFING.md CONTEXT.md` no muestra diferencias.
5. Solo memoria: `git diff --name-only -- . ':(exclude)memory-bank'` devuelve la misma lista antes y después de ejecutar la skill (la skill no tocó nada fuera de memory-bank/).
6. projectbrief.md intacto: `git diff --name-only | grep projectbrief` vacío, salvo confirmación explícita.
7. Decisiones sin pérdida: `git diff memory-bank/techContext.md` no elimina filas de "Decisiones tomadas"; cada fila nueva tiene motivo y fecha ISO.
8. Resumen entregado: 3 a 5 líneas que nombran cada archivo devuelto por `git diff --name-only memory-bank/`; ninguno puede faltar en el resumen.
9. Fuente válida: cada línea agregada en `git diff memory-bank/` proviene de BRIEFING.md, de un archivo del repo o de una decisión confirmada por el desarrollador. Si la fuente no es válida, `md5sum memory-bank/*.md` es idéntico antes y después de la ejecución y el resumen contiene «Requiere confirmación».

## Ejemplo
Tras crear .agents/rules/, marca como ✅ el entregable "Regla de desarrollo con alcance" en progress.md solo si el archivo existe; actualiza la fecha y la rama actual.

## Historial de pruebas
Ver `references/test-log.md` (3 iteraciones más 2 repeticiones del caso negativo).
