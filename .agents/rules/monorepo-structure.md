---
description: Dónde va cada tipo de código en el monorepo de Nexova y cómo crear carpetas sin romper la estructura.
alwaysApply: false
globs: ["uis/**", "services/**", "agents/**", "skills/**", "packages/**", "workflows/**", "mcps/**", "data/**", "infra/**", "shared/**", "scripts/**", "internal/**", "docs/**"]
---
# Regla: estructura del monorepo

## Alcance
Por patrón de archivo: se aplica cuando el agente crea o modifica archivos en cualquiera de las rutas de `globs`. No se aplica a `.agents/` ni a `memory-bank/` (tienen su propia regla o protocolo).

## Por qué existe
El tech lead pidió no inventar árboles paralelos: las apps y servicios de Nexova deben vivir en las carpetas que ya define la plantilla (techContext.md, decisión 4).

## Instrucciones
1. Antes de crear un archivo o una carpeta, lee el README de la carpeta destino (README.es.md si existe).
2. Ubica el código según esta tabla (Tipo de código | Carpeta):
   - Web corporativa pública (ruta `/`, marca y copy alineados con BRIEFING.md) | `uis/website/`
   - App interna de Nexova (layout propio; vista de entrada en `/`) | `uis/backoffice/`
   - APIs, servicios backend y workers | `services/<servicio>/`
   - Agentes de IA de producto | `agents/<agente>/`, partiendo de `agents/_template/`
   - Skills de producto | `skills/<skill>/`, partiendo de `skills/_template/`
   - Tipos, librerías y SDKs compartidos | `packages/`
   - Automatizaciones y orquestación | `workflows/`
   - Servidores MCP | `mcps/`
   - Datasets, pipelines y evaluación | `data/`
   - Infraestructura (Docker, despliegue) | `infra/`
   - Recursos compartidos sin empaquetar (plantillas, esquemas, assets) | `shared/`
   - Scripts simples de automatización y mantenimiento | `scripts/`
   - Herramientas internas estructuradas para el equipo de desarrollo | `internal/`
   - Documentación transversal (arquitectura, decisiones, convenciones) | `docs/`
3. No crees carpetas nuevas en la raíz ni un segundo árbol de frontend o API: detente y pregunta.
4. No modifiques el andamiaje de plantilla (`agents/_template/`, `agents/tools/`, `skills/_template/`, `skills/code-review/`, `skills/data-analysis/`, `skills/research/`, `packages/shared/`): cópialo a una carpeta nueva.
5. Toda carpeta nueva de app, servicio o agente lleva su propio README.md con su propósito.
6. Las skills de DESARROLLO (para el agente de código) van en `.agents/skills/`, nunca en `skills/`.

## Verificación
- `git status --short` no muestra carpetas nuevas en la raíz.
- Cada carpeta nueva bajo uis/, services/ o agents/ tiene README.md.
