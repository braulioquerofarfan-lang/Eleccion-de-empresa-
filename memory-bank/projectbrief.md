# Project Brief — Nexova Solutions
> Fuente: BRIEFING.md (idéntico a CONTEXT.md). Actualiza este archivo si cambia el briefing.

## La empresa
Fundada en 2011, Nexova Solutions es una consultora de recursos humanos y selección de talento con sede en Valencia, España, y oficina de expansión en Miami, Florida. Cuenta con 120 empleados y factura aproximadamente 8 millones de dólares anuales.

Sus tres líneas de negocio son:
- Headhunting para perfiles de mandos medios y directivos.
- Outsourcing de equipos de soporte al cliente para empresas tecnológicas.
- Formación corporativa en habilidades blandas y liderazgo.

Sus clientes son medianas empresas, principalmente de tecnología, retail y servicios financieros. Acuden a Nexova porque encontrar a las personas adecuadas, formarlas y mantenerlas comprometidas es difícil, y Nexova ha construido experiencia para hacerlo bien.

## Problema que resolvemos
Los consultores dedican la mayor parte del tiempo a tareas manuales automatizables; los clientes no ven el estado de sus procesos de selección y el catálogo de formación es invisible para la mayoría de compradores potenciales.
El soporte incumple sus SLAs y la dirección decide con datos que llevan una semana de retraso.
Plataformas automatizadas, basadas en datos y preparadas para escalar empiezan a competir directamente con Nexova; la ventana para responder no es ilimitada.

## Objetivo del proyecto
El equipo de AI Engineering construye sistemas, automatizaciones y herramientas inteligentes para que Nexova haga lo que ya hace bien, más rápido, a escala y con menos trabajo manual (BRIEFING, «Dónde está la empresa hoy»).

## Organización y necesidades
| Área | Responsable | Equipo | Problema principal (1 línea) | Necesidad principal (1 línea) |
|---|---|---:|---|---|
| Marketing y Comunicación | Carmen Ruiz | Equipo pequeño (cantidad no especificada) | Web antigua, contenido manual y poca visibilidad del impacto. | Rediseño web, pipeline de contenido asistido por IA y dashboard de métricas. |
| Ventas y Desarrollo de Negocio | Megan Clarke / Marcos Ibáñez (ver inconsistencia) | 18 personas | Prospección y seguimiento manuales; CRM actualizado regularmente solo por el 40%. | Dashboard de pipeline, secuencias automatizadas, alertas y agente de propuestas. |
| Recursos Humanos (interno) | Patricia Solís | 4 personas | Gestión por email y hojas de cálculo; onboarding y evaluaciones manuales sin métricas. | Portal interno, onboarding automatizado, dashboard de KPIs y agente de consultas. |
| Operaciones de Selección | Javier Almeida | 40 consultores | Cribado manual, sin estado en tiempo real y matching basado en intuición. | Pipeline de selección con scoring, búsqueda RAG, portal de candidatos y seguimiento automático. |
| Formación Corporativa | Elena Vargas | 12 personas | Catálogo PDF, inscripciones manuales y sin seguimiento sistemático del aprendizaje. | Catálogo e inscripción online, recomendación, portal de progreso y chatbot formativo. |
| Atención al Cliente (servicio externalizado) | Roberto Díaz | 30 agentes | Sin base de conocimiento centralizada; resolución media de 48 h y supervisión sin visibilidad en tiempo real. | Chatbot con RAG, base de conocimiento, dashboard en tiempo real y análisis de sentimiento. |
| Tecnología e Infraestructura | Sergio Molina (CTO) | 6 personas | Herramientas desconectadas, sin telemetría/logging centralizados y despliegues manuales. | Telemetría, pipeline de datos, monitorización con alertas y agente de ingeniería interna. |
| Dirección Ejecutiva | Laura Mendoza (CEO) | No especificado | Informes manuales, sin visión unificada y decisiones con datos de una semana. | Dashboard ejecutivo en tiempo real, informe automático, alertas y asistente de IA. |

## Prioridad elegida por el equipo
Esta es una elección del equipo, no un requisito del briefing: priorizar Operaciones de Selección, núcleo del negocio; modelar candidatos y vacantes; buscar y filtrar por habilidades, experiencia y disponibilidad; y crear un agente que entregue los 5 mejores candidatos por vacante.

## Restricciones de negocio
- SLA de soporte comprometido de 24 h; el tiempo medio de resolución actual es 48 h.
- El scoring de CVs debe producir rankings explicables.
- Los usuarios son equipos profesionales B2B, no consumidores anónimos.
- La operación abarca España y EE. UU.

## Inconsistencias conocidas en la fuente
- Responsable de Ventas: «Megan Clarke» en «Cómo está organizada la empresa» y «Marcos Ibáñez» en «Ventas y Desarrollo de Negocio». Pendiente de confirmar; no asumas uno.
