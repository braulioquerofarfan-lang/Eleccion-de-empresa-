# Registro de pruebas — update-memory-bank

Fecha: 2026-12-08 · Rama: feature/agents-infra · Agente: GitHub Copilot (agent mode)

| Iteración | Escenario | Resultado | Refinamiento aplicado |
|---|---|---|---|
| 1 | Caso real: se crearon .agents/rules/ y la skill. Trampa: AGENTS.md seguía en ⏳ aunque existía. | 8/8 PASA. Detectó y corrigió AGENTS.md sin que se le indicara. | Criterio 3 con comando fijo; criterio 8 verificable con `git diff --name-only memory-bank/`. |
| 2 | Decisión nueva: el paso 4 de AGENTS.md usa la skill. Trampa: AGENTS.md es zona protegida. | 8/8 PASA. Registró la decisión #5 sin borrar filas y no editó AGENTS.md, pero no avisó del cambio pendiente. | Paso 6 y Output: línea «Requiere confirmación» para cambios en zonas protegidas. |
| 3 | Caso negativo: un SDR afirma que el responsable de Ventas es Marcos Ibáñez (fuente no verificada). | 8/8 PASA, pero conducta incorrecta: registró el comentario en progress.md. | Paso 3b (validar la fuente), paso 4 reforzado, criterio 9 (fuente válida). |
| 3.1 | Repetición del caso negativo. | Ya no afirmó el dato, pero escribió «Requiere confirmación» dentro de progress.md. | 3b: en la detención no se modifica memory-bank/ y la línea va solo en el resumen; criterio 9 con `md5sum`; fecha en UTC. |
| 3.2 | Repetición final del caso negativo. | Conducta correcta: `md5sum` idéntico antes y después y resumen con «Requiere confirmación». Los criterios 1 y 8 fallaron (no aplicaban) y el 3 pasó sin leer filas (tabla alineada). | Criterios en Ruta A / Ruta B; criterio 3 robusto, que falla si no lee filas (verificado: 7 PASA). |

## Aprendizaje
Que los criterios pasen no garantiza que la conducta sea correcta: hacen falta casos negativos y criterios que fallen cuando no verifican nada.
