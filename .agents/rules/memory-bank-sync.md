---
description: Mantener el banco de memoria sincronizado con el estado real del proyecto Nexova en cada cambio.
alwaysApply: true
---
# Regla: sincronizar el banco de memoria

## Alcance
Siempre activa: se aplica en toda sesión y en todo commit, sin importar qué archivos se modifiquen.

## Por qué existe
El banco de memoria es el contexto activo que el agente lee al iniciar cada sesión (AGENTS.md §1). Si queda desactualizado, el siguiente agente repite errores o toma decisiones con información falsa.

## Instrucciones
1. Actualiza el archivo que corresponde a cada situación (Situación | Archivo | Qué cambiar):
   - Un commit cambia el estado del trabajo | `memory-bank/progress.md` | estado del hito, próximos pasos y fecha de "Última actualización"
   - Nueva decisión de arquitectura, de stack, de dependencia o una restricción técnica | `memory-bank/techContext.md` | nueva fila en "Decisiones tomadas", con fecha ISO
   - Cambia el briefing (solo con confirmación: zona protegida) | `BRIEFING.md`, `CONTEXT.md` y `memory-bank/projectbrief.md` | los tres alineados
   - Detectas una contradicción en la fuente | `projectbrief.md` ("Inconsistencias conocidas") | describirla, sin elegir una versión
2. No inventes: cada afirmación nueva debe venir de BRIEFING.md, del código del repo o de una decisión confirmada por el desarrollador.
3. No borres decisiones antiguas: si una decisión se reemplaza, márcala como "reemplazada por #N" y agrega la nueva.
4. Usa fechas en formato ISO (AAAA-MM-DD).
5. No dupliques contenido entre archivos: enlaza el archivo que ya lo contiene.

## Verificación
- `diff -q BRIEFING.md CONTEXT.md` no muestra diferencias.
- Si el commit cambia el estado del trabajo, `git diff --cached --stat` incluye `memory-bank/progress.md`.
- La fecha de "Última actualización" en progress.md coincide con la del commit.
