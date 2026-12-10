# Operación autónoma — 2026-12-10, corte 00:04 CDMX

## Descubrimiento y autoridad

- GitHub `marcosabines-hash`: 0 instalaciones y 0 repositorios devueltos.
- GitHub `marcojpad-hash`: 1 instalación y 11 repositorios visibles. Tres principales: `ChatGPT-migracion`, `capcot-capsulas-imaginantes`, `motor-u6-storage`. Ocho adicionales en solo lectura: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- No se escribió en repositorios adicionales. `motor-u6-storage` figura privado; CAPCOT y migración figuran públicos. No se cambiaron permisos. Se conserva la discrepancia de visibilidad ya registrada sin publicar datos operativos adicionales.
- Se releó el protocolo de memoria compartida, su índice y política de minimización, además del contrato multi-modelo y capacidades. La política exige minimizar datos; no autoriza asumir permisos o ejecución de otros agentes.

## CAPCOT — investigación y auditoría

- Creado y releído `docs/briefs/2026-12-10_RADAR_CAPCOT.md` en `feature/capcot-video-discovery-continuity`; commit final `33e78b82d7cbe6dbd3ee4e04e2c79b45615764c2`, blob `cb6b9996919827598c3c7d0efd4f8f8f92035499`.
- Contiene cuatro papers primarios de *Nature* publicados el 9-dic: arqueología de procesamiento de elefante, polinización de cultivos, linajes de perros europeos y medición attosegundo de electrones en soluciones. Son candidatos, no seleccionados.
- RSS: los cuatro endpoints consultados devolvieron `Internal Error ()`; no se ejecutó `scripts/tendencias.py`. Respaldo oficial de Google Trends México consultado; las tendencias principales eran deportivas y no sustentaban los candidatos. Crossref/resolvedor devolvió `URL is not accessible via this tool`; DOI quedan `PENDING_CROSSREF`.
- No se creó storyboard: 23:30 no está en las ventanas de `data/horarios.json`; 10-dic 12:00 está reservado a Eliade y Baldr tiene propuesta para 11-dic 12:00. Se corrigió la fila obsoleta de 17:15 del resumen de la serie.
- Auditoría de tres proyectos de main (solo lectura): dos paquetes Tanda 2 de estigmas declaran `publish_cdmx` 00:30 y 01:30 y se clasifican `PROCESAMIENTO_PREEXISTENTE_NO_REDISPATCHAR`; Baldr es propuesta sin render para 11-dic 12:00. En los tres, `cola/estado/<id>.json` devolvió 404: `RECEPCION_GROK_NO_CONFIRMADA`. Las entradas planas consultadas devolvieron 404. La lectura de `salidas/<id>/` falló con `UNKNOWN: Action failed`; no se afirma ausencia de salidas. Sin QA narrativo independiente, no se escribió `narrative_qa`, no se promovió cola y no se disparó el workflow.
- Actions: la consulta por commit para el HEAD main `78d2cacd` y el commit de radar feature `33e78b82` devolvió cero runs asociados. Esto no se presenta como inventario global de Actions.

## Motor U7 — rama alterno/cameo-pesos

- Releído contrato vigente V7. Gate Z90 calcula el corte desde nacimiento/muerte, valida nacimiento, ventanas acumulativas, cierres crecientes y último corte en Z90; el runner único invoca `_aplicar_gate_z90` en `run()`. Blobs: gate `5d4627514e7aa33500183fc395b6795bb4fb925d`, runner `e80e14bf709bddb3ce2d93b68508f43c077dcc1b`. No se ejecutó la suite en este run.
- F007 sigue no apto: ocho sujetos, dos cortes por sujeto, referencias Wikipedia secundarias y preparador/custodio declarados bajo el mismo actor GrokPrincipal. No se abrieron destinos ni custodias.
- Muestra: `CALIBRACION_ACUMULADA.md` reconcilia n=40 independientes, no 45 filas históricas; top-1/top-3 del motor actual no son calculables con esos agregados. `resultados.jsonl`: 62 registros válidos entre 24-oct y 14-nov; ninguno F007.
- Se recuperó el artifact de Actions del run exploratorio `46821931594` (2-dic): job SUCCESS; artifact `15575174088`, ZIP SHA-256 `7b2ab0b345f16cf3dd1016d006af3d8fe2e5ebf89c2e906f607816907f428745`. Inventario: entrada, RESULT, RECIBO, CEB ledger/manifiesto y hashes; no contiene destino, desenlace ni custodia. Hashes de entrada y RESULT coinciden con el RECIBO; el CEB ledger coincide con su manifiesto (32,831 líneas). Gate Z90 PASS. Clasificación: ejecución real exploratoria verificada, no ciega ni certificada; no incrementa n.
- Se añadió `.github/workflows/u7-entry-only.yml` en la rama activa, commit `799a99c09d90e539722a820c512858b6aa85bc5c`, blob `d5976f48749e22bd5f27f8217e21801726e81496`. Solo se activa al añadir/modificar JSON en `semillas_entrada/`; ejecuta el preparador entry-only y entrega un artifact con entrada+hash+manifiesto para custodia. Tiene `contents: read`, checkout sin credenciales persistidas, sin destinos, sin motor, sin secretos y sin push. YAML parseado estáticamente y archivo releído. No se disparó; no hay semilla nueva.
- El tablero `DELEGACIONES.md` quedó actualizado y releído en el commit `53ddb7e820e661b31b77dec2c5bb210a85fbcd84`, blob `9b14a1baa6526bd554225d716eff2e55c99c6349`. El workflow antiguo `fabrica-lote-diario.yml` permanece sin uso: prepara semillas y destinos en el mismo proceso y empuja a `main`; no se ejecutó.

## Clasificación de cierre

**EJECUTADO/VERIFICADO**
- Radar CAPCOT creado, ampliado con auditoría y releído.
- Tablero U7 actualizado con gate vigente, F007, muestra, artifact exploratorio y nueva ruta entry-only; releído.
- Workflow entry-only creado y releído; YAML parseado estáticamente.
- Artifact exploratorio del 2-dic recuperado e inspeccionado; hashes de entrada, resultado y CEB verificados.
- Inventario de cuentas/repositorios y documentos de memoria/contrato consultados.

**NO EJECUTADO**
- No se creó storyboard CAPCOT, no hubo QA narrativo independiente, promoción, webhook, publicación ni render.
- No se ejecutó un caso U7 nuevo ni se incrementó n; no se abrió custodia, no se ejecutó F007 ni se reejecutaron C01–C20.
- No se disparó ningún workflow.

**PENDIENTE**
- CAPCOT: DOI/Crossref accesible, lectura completa de los papers priorizados, slot autorizado y revisión narrativa verdaderamente independiente.
- U7: semilla nueva con fuentes primarias y sujeto no repetido, aceptación del custodio independiente, luego ejecución y recibos de un caso certificado. El workflow nuevo solo transporta entradas; no sustituye la custodia ni ejecuta el motor.

No se modificaron main de CAPCOT/U7, `data/*.json`, estados Grok, secretos, permisos, Engine V5, catálogo 244, pesos, candados, FREEZE, destinos ni custodias.
