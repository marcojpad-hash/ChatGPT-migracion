# Operación autónoma — 2026-12-05, corte incremental 08:27 CDMX

## Inventario y autoridad
- Consultadas ambas conexiones GitHub: `marcojpad-hash` devolvió 11 repositorios visibles; `marcosabines-hash` devolvió cero. Adicionales en el inventario: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`. Solo lectura fuera de los tres repositorios de trabajo.
- Se leyó el protocolo/índice/política de memoria y hechos pertinentes. Se leyó el contrato multi-modelo y capacidades de orquestador-central en solo lectura.
- Discrepancia persistente: `orquestador-central` figura público en el inventario actual; documentación previa lo describía privado. No se modificó ni se transmitió información operativa sensible.

## CAPCOT
- **VERIFICADO:** main contiene `proyectos/2026-12-05_animal-dian-fossey` y `proyectos/2026-12-05_asch-conformidad`; feature no contiene proyecto de esa fecha. Por tanto, no se creó un tercer storyboard ni se promovió nada.
- Dian Fossey: storyboard y producción preexistentes. `render.log` registra duración medida 88.77 s y aviso de cortinilla invadiendo zona segura. `publicacion.json` contiene YouTube ID `EDIwjV3_Dyw`, publicado 2026-11-29T00:23:12Z; `metadata.json` registra `publishAt=2026-12-05T18:00:00Z`. Clasificación: `PROCESAMIENTO_PREEXISTENTE_NO_REDISPATCHAR`; medios presentes en el árbol como referencias de producción, aunque el MP4 se declara local/no versionado en el resumen de serie. No se altera ni cancela.
- Asch: storyboard y guion presentes en main, fecha propuesta 5-dic 18:00 CDMX; no se obtuvo archivo `publicacion.json` en la ruta consultada. No asumir publicación. Se mantiene como conflicto de fecha/slot para cualquier nuevo paquete hasta reconciliar programación exacta.
- El radar 5-dic ya existe en feature (blob `ed4c84e670054eb14a14cb806b5e6a5cf8205de1`); no se duplicó. Los tres DOI siguen PENDING_CROSSREF. El RSS/Google Trends no se ejecutó porque no hay runtime de repositorio disponible; no se simula.
- No se auditó exhaustivamente cada subdirectorio de backlog ni los 12 IDs del lote 5–7 nov en este corte. No se declara auditoría integral de CAPCOT.

## Motor U7 (repositorio slug motor-u6-storage)
- **VERIFICADO:** autoridad activa en `alterno/cameo-pesos/docs/CONTRATOS_OPERATIVOS_V7.md`; contrato raíz archivado. `DELEGACIONES.md` conserva la orden #465 pendiente.
- **VERIFICADO:** F007 continúa basado en ocho sujetos y fuentes secundarias (Wikipedia); no es cohorte independiente certificable. No se abrió ningún archivo de destinos ni custodia.
- La ruta entry-only `casos/fabrica/preparar_entrada_solo.py` existe; el workflow `ejecutar-biografico-z90-entry-only.yml` acepta push de una sola entrada nueva y ejecuta el runner. No se usó: al escribir en `entradas_solo/` se dispararía el workflow y no hay cohorte apta ni recibo de custodia independiente entregado.
- **Ejecuciones Actions:** `avances/auditoria_corridas/ULTIMO_ESTADO.json` y `ULTIMO_ESTADO.md` muestran snapshots del workflow auditor, no corridas predictivas. El run de auditoría más reciente en el snapshot disponible es 47463692660, success, 4-dic 19:48 CDMX. El run exploratorio 46821931594 (2-dic) sí terminó success, pero el bus #465 lo clasifica explícitamente como ensayo sin destino/desenlace sellado; no incrementa n independiente.
- No se ejecutaron corridas nuevas ni se incrementó n; no se tocaron main, motores canónicos, catálogo, pesos, FREEZE, candados ni PRs. Issue #465 sigue abierto.

## Estado de esta ejecución
- **EJECUTADO:** consultas de inventario, lectura de contratos y continuidad, inspección de commits recientes, issue #465, snapshot Actions, archivos de producción y programación consultados.
- **VERIFICADO:** hashes/blob de los archivos leídos desde GitHub; producción/publicación preexistente de Dian Fossey; storyboard de Asch en main; radar 5-dic ya existente; estado de F007 y ruta entry-only.
- **INFERENCIA:** no es seguro asignar otro slot CAPCOT para 5-dic mientras los dos proyectos de main no tengan slots reconciliados con la programación y el historial.
- **PENDIENTE:** auditoría recursiva integral de backlog/12 IDs históricos; verificación individual de `cola/estado/<project_id>.json` para cada storyboard; RSS/Trends y Crossref mediante runtime/API accesible; cohorte F007 nueva con fuentes primarias y custodia independiente.
- **No se modificó** ningún archivo de CAPCOT ni Motor U7 en este corte.