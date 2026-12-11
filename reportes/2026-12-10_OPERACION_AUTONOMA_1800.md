# Operación autónoma — 2026-12-10, corte 18:00 CDMX

## Fuentes revisadas
- GitHub: dos conexiones consultadas. `marcojpad-hash`: una instalación visible y 11 repositorios en el listado devuelto. `marcosabines-hash`: cero instalaciones y cero repositorios devueltos. Los tres repositorios de alcance están visibles; `orquestador-central`, `memoria-compartida`, `agente-cero-costo`, `red-teaming-safety-u6`, `baterias-tokens`, `baterias-memoria`, `microserie-heredera-sadtalker` y `microserie-heredera-voces` permanecen DESCUBIERTO_ADICIONAL / solo lectura.
- Memoria compartida: protocolo, índice, política de privacidad y hechos pertinentes leídos. Contrato multi-modelo y capacidades verificadas de orquestador-central leídos en solo lectura.
- CAPCOT: Plan Maestro, Receta, Guía, Flujo Externo, contrato unificado, estilos, AGENTS, script de tendencias, workflow de dispatch y brief/control del 10-dic.
- U7: arranque y contratos de main consultados; contrato operativo vigente, tablero, gate Z90, runner estándar, fábrica, semillas F007 y ruta entry-only inspeccionados en `alterno/cameo-pesos`. Issue #465 y comentarios leídos.

## CAPCOT
- El radar 10-dic ya existe: cuatro candidatos con fuente primaria editorial; DOI/Crossref del candidato principal sigue sin verificación independiente. La consulta web adicional confirmó que Nature publicó artículos de investigación el 9-dic y 10-dic, pero no resolvió Crossref para el DOI revisado.
- El control de cola del 10-dic (corte 03:56) informa 99 storyboards en proyectos, una entrada JSON anidada no dispatchable, 28 bloqueados, 560 elementos/rutas en salidas y ningún storyboard 10-dic en feature. Main tiene dos paquetes con programación preexistente y una propuesta para 11-dic 12:00 fuera de ventanas activas. No se duplicó, promovió ni redispatchó.
- La pasada narrativa separada ya documentada para tres paquetes de main dio FAIL 71 a cada uno; no se repitió. Los 12 IDs del lote 5–7 nov conservaron sus SHA respecto al corte anterior.
- No se ejecutó `scripts/tendencias.py` ni el workflow; no se crearon medios, estados Grok, cola, programación ni publicación. No hubo slot nuevo con compuertas suficientes para producir storyboard.

## Motor U7
- La gate Z90 vigente contiene R8 para biografía cerrada: cálculo desde nacimiento/muerte, ventanas desde nacimiento, primer corte en nacimiento, cierres crecientes y último corte exactamente en Z90.
- Existe `casos/fabrica/preparar_entrada_solo.py` y existe `.github/workflows/u7-entry-only.yml`. El workflow usa permisos contents:read y prepara un artifact de entrada sin destino ni ejecución. No se disparó ni se probó en este run.
- F007 sigue sin aptitud independiente: ocho sujetos, dos cortes y referencias secundarias Wikipedia. No se abrió custodia ni destinos.
- El acuse del 2-dic documenta un caso exploratorio Andrew Ng con RESULT/RECIBO/CEB/manifiesto verificados; no es caso ciego certificado y no incrementa n independiente. No hay corrida independiente F007+ nueva verificada en este corte.
- Se actualizó `alterno/cameo-pesos/DELEGACIONES.md` y se leyó de vuelta. Commit: `1ee36f31a32bb9b3aac3df73391d53c820c1275a`. El acuse diario autorizado quedó publicado y releído en issue #465: [comentario](https://github.com/marcojpad-hash/agente-cero-costo/issues/465#issuecomment-7604752387).
- La visibilidad actual de `motor-u6-storage` es private; la discrepancia anotada el 2-dic como pública no se reproduce en la consulta del 10-dic.

## Límites preservados
No se modificaron motores canónicos, catálogo 244, pesos, FREEZE, destinos/custodias, data/*.json, main de CAPCOT/U7, secretos, permisos, ramas, workflows ni publicaciones. No se abrieron C01–C20 ni custodia.

## Estado
- EJECUTADO y VERIFICADO: lectura de fuentes, revalidación de infraestructura U7, actualización/lectura de vuelta de DELEGACIONES, acuse diario en #465.
- OBSERVADO: control CAPCOT y radar 10-dic existentes; estado de repositorios y privacidad actuales.
- PENDIENTE: cohorte U7 nueva con fuentes primarias fechadas y destino sellado por custodio independiente; verificación Crossref/DOI para los candidatos CAPCOT y slot autorizado con todas las compuertas. No se simuló ninguna ejecución.
