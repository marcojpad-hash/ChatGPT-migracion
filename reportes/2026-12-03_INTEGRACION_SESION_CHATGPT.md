# Integración de sesión ChatGPT — 2026-12-03

## Identificación de esta ficha
- Modelo visible: GPT-6.
- Interfaz observada: aplicación ChatGPT para Android.
- Sesión: conversación actual; no se presume que otras sesiones hereden sus conexiones.
- Fecha de comprobación: 2026-12-03, America/Mexico_City.

## Capacidades comprobadas en esta sesión
| Capacidad | Estado | Evidencia / límite |
|---|---|---|
| GitHub: lectura | CONFIRMADO | Lectura de archivos en ChatGPT-migracion/main y memoria-compartida/main; también se consultaron contratos de orquestador-central/main. |
| GitHub: escritura | CONFIRMADO | Se creó esta ficha en ChatGPT-migracion/main; commit 25b323a3e0376f27c773b81c5decdd732ad13403. |
| Web/investigación | CONFIRMADO | Herramienta de búsqueda web disponible en esta sesión. |
| Ejecución local de código | DISPONIBLE, no probada en esta tarea | Python y herramientas de contenedor están expuestas; no equivalen a ejecución en los runners de los repositorios. |
| GitHub Actions / runner de Motor U6 o CAPCOT | NO_PROBADO | No se ejecutó ningún workflow ni runner en esta comprobación. |
| MCP vivo de los proyectos | NO_PROBADO | No hay herramienta MCP de los proyectos expuesta en esta sesión. |
| Dot nativo / agente persistente 24/7 | NO_DISPONIBLE en esta sesión | No hay conexión directa de Dot expuesta. |
| Automatizaciones existentes | NO_REVALIDADO | No se consultó su estado ni se atribuye actividad a ningún run. |
| Canva, vidIQ, Runway, Dropbox, Notion, n8n | NO_REVALIDADO en esta sesión | No se presume conexión por aparecer en documentación histórica. |

## Fuentes de autoridad leídas
- ChatGPT-migracion: README.md, AGENTS.md, CONTINUIDAD_CHATGPT.md, ESTILO_DE_TRABAJO.md, BOT_DOT_AUTONOMIA.md, DOT_EQUIVALENTE_OPERATIVO.md, PROYECTOS_Y_ESTADO.md, docs/MAPA_HERRAMIENTAS_POR_PROYECTO.md, docs/PROTOCOLO_MEMORIA_COMPARTIDA_ENTRE_MODELOS.md y docs/CHECKLIST_MIGRACION_FIN_DE_PROMOCION.md.
- Memoria compartida: PROTOCOLO_MEMORIA_COMPARTIDA_OBLIGATORIA.md, INDICE.md, POLITICA_PRIVACIDAD_MINIMIZACION_HUELLA.md, hechos/proyectos.md, hechos/decisiones.md y hechos/estado.md.
- Orquestador Central: docs/CONTRATO_TRABAJO_MULTI_MODELO.md y docs/CAPACIDADES_MODELOS.md, consultados solo para respetar su contrato y formato de capacidades.

## Arquitectura respetada
- ChatGPT-migracion conserva continuidad transversal, handoffs y registro operativo; no contiene código canónico de los proyectos.
- memoria-compartida es el gate universal y la memoria durable.
- motor-u6-storage conserva la autoridad del proyecto cuyo nombre operativo vigente es Motor U7 (el slug U6 se conserva por compatibilidad); la rama operativa es alterno/cameo-pesos. FEEDME_ACTUALIZADO.md y docs/CONTRATOS_OPERATIVOS_V7.md son la entrada y autoridad actuales; el archivo CONTRATO_OPERATIVO_RAMA_VIGENTE.md está archivado y explícitamente no es autoridad.
- capcot-capsulas-imaginantes conserva la autoridad CAPCOT; se comprobó lectura de AGENTS.md y README.md en feature/capcot-video-discovery-continuity. El README asigna a ChatGPT investigación/preproducción textual y montaje de respaldo bajo sus límites; no autoriza sustituir a Grok ni publicar.
- orquestador-central permanece fuera del alcance de escritura. No se ha afirmado que esté desplegado ni que coordine workers.

## Acceso especializado comprobado
- Motor U7: lectura confirmada de AGENTS.md, FEEDME_ACTUALIZADO.md y docs/CONTRATOS_OPERATIVOS_V7.md en alterno/cameo-pesos. El contrato vigente se identifica como Motor U7, consolidado el 2026-11-26; el slug motor-u6-storage es histórico/de compatibilidad. El archivo CONTRATO_OPERATIVO_RAMA_VIGENTE.md se declara archivado y no operativo.
- CAPCOT: lectura confirmada de AGENTS.md y README.md en feature/capcot-video-discovery-continuity. No se ejecutó ni modificó ningún flujo CAPCOT.

## Resultado de integración
- Se recuperaron y leyeron las reglas transversales y los contratos pertinentes en GitHub.
- Esta ficha documenta lo que esta sesión puede y no puede hacer; no declara migración completa.
- No se creó ni se envió un handoff a otro modelo: no hay destinatario conectado con acuse observable en esta sesión.
- No se ejecutaron corridas U6, procesos CAPCOT, publicaciones, automatizaciones ni workflows.
- No se modificaron permisos, secretos, ramas protegidas ni repositorios especializados.

## Pendientes verificables
1. Releer esta ficha desde GitHub después de la escritura; la creación fue aceptada y devolvió el commit indicado.
2. Completar un handoff real con otra sesión/modelo y acuse observable.
3. Probar desde otra sesión la lectura de los tres repositorios principales.
4. Revalidar automatizaciones y conectores externos en el entorno donde se usan.
5. No declarar migración completa hasta superar las pruebas anteriores.

## Referencias
- https://github.com/marcojpad-hash/ChatGPT-migracion
- https://github.com/marcojpad-hash/memoria-compartida
- https://github.com/marcojpad-hash/orquestador-central