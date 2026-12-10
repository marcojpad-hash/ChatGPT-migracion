# Operación autónoma — 2026-12-10, run 11

## Descubrimiento GitHub
- Cuenta conectada `marcosabines-hash`: cero instalaciones y cero repositorios.
- Cuenta conectada `marcojpad-hash`: una instalación (ID 174841554), selección all; 11 repositorios visibles en la primera página consultada.
- Tres principales: `ChatGPT-migracion`, `capcot-capsulas-imaginantes`, `motor-u6-storage`.
- Ocho adicionales en solo lectura: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- `motor-u6-storage` figura privado; CAPCOT y migración figuran públicos. No se cambiaron permisos ni se escribieron repositorios adicionales.

## Memoria y autoridad
- Leídos protocolo de memoria compartida, índice, hechos de estado/decisiones y política de minimización; contrato multi-modelo y README de orquestador-central en solo lectura.
- El archivo de protocolo U6 se encuentra en la raíz de `memoria-compartida/PROTOCOLO_MEMORIA_COMPARTIDA_OBLIGATORIA.md`; la ruta con prefijo `memoria-compartida/` dentro del repo devolvió 404 y se corrigió usando la ruta real.
- En U6, el archivo raíz `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado. La autoridad actual es `docs/CONTRATOS_OPERATIVOS_V7.md` en `alterno/cameo-pesos`; no se usó el contrato archivado como norma.

## CAPCOT
- Se creó y releyó `docs/briefs/2026-12-10_CONTROL_COLA.md` en `feature/capcot-video-discovery-continuity`; commit y blob se reportan en el cierre del run.
- Inventario feature: 99 storyboards en proyectos, cero JSON planos en entrada, un paquete anidado NOT_DISPATCHABLE, cero estados Grok, 28 storyboards bloqueados, 560 rutas en salidas.
- Main: dos proyectos Tanda 2 del 10-dic declaran programación 00:30/01:30 y se clasifican PROCESAMIENTO_PREEXISTENTE_NO_REDISPATCHAR; Baldr está explícitamente como propuesta sin render/programación para 11-dic 12:00, fuera de las ventanas activas. Los tres estados Grok dieron 404 (RECEPCION_GROK_NO_CONFIRMADA); los medios referenciados no aparecen en sus carpetas (MEDIOS_NO_VERIFICADOS_EN_REPOSITORIO).
- Los 12 IDs del lote 5–7 nov conservan exactamente los SHA auditados el 9-dic: 2 PASS narrativos y 10 FAIL. No se repitió QA ni se promovió.
- Actions visible más reciente de feature: Kuroshio, run 46526348748, SUCCESS del 30-nov; no es dispatch.
- No se creó storyboard nuevo, no se escribió narrative_qa, no se promovió, no se disparó workflow, no se envió webhook ni se generaron medios.

## Motor U7
- Rama activa y HEAD final de este run: `alterno/cameo-pesos`, commit `02b2e3d766a4ebcff2f35f1c7c601787d7e8f05a`. Se añadió y releyó la nota de seguimiento 10-dic en `DELEGACIONES.md` (blob `2826c42b1c2eebe039d9e63ed58f54c93af49076`); el HEAD previo era `53ddb7e820e661b31b77dec2c5bb210a85fbcd84`.
- Contrato vigente: `docs/CONTRATOS_OPERATIVOS_V7.md`. La gate Z90 actual calcula Z90 desde nacimiento/muerte y valida el primer corte en nacimiento, cierres crecientes, ventanas desde nacimiento y último corte en Z90. Blob observado `5d4627514e7aa33500183fc395b6795bb4fb925d`.
- Existe `casos/fabrica/preparar_entrada_solo.py` (blob `891e37a482207399f9f929824e0935486b4b95b1`) y su suite `test_preparar_entrada_solo.py` (blob `6faa007e40a41c4648262df81302907c6c57fde6`). El preparador escribe solo entrada + SHA y rechaza claves de destino; el código de test cubre entrada-only, fuente secundaria, campos de destino, duplicados, path traversal y no sobrescritura. No se ejecutó pytest en este run.
- Existe `.github/workflows/u7-entry-only.yml` (blob `d5976f48749e22bd5f27f8217e21801726e81496`), limitado a push de JSON nuevo/modificado en `semillas_entrada/*.json`, permiso `contents: read`, sin motor ni destino. No aparece entre los 10 runs recientes de Actions; no se disparó.
- F007 se revalidó leyendo solo `semillas_lote_F007.py`: ocho sujetos, fuentes marcadas secundarias/Wikipedia y `preparador_entrada` y `custodio_destino` asignados a `GrokPrincipal`. No es cohorte independiente apta. No se abrió `destinos_lote_F007.py`, ni `custodia/`, ni desenlaces.
- Issue maestro #465: 39 comentarios; último comentario 3-dic-2026. Confirma que el exploratorio Andrew Ng del 2-dic fue una ejecución real con artefacto/recibo/CEB, pero no ciega/certificada ni incremento de n; no registra entrega de destino sellado independiente. No hay nueva corrida certificada. PR #8, #9 y #11 siguen OPEN/NOT MERGED; no se hizo merge.
- Resultado U7: no se preparó ni ejecutó caso nuevo, no se incrementó n, no se corrieron C01–C20. La ruta entry-only ya existe, pero no sustituye fuente primaria apta, cohorte nueva, custodia independiente, ni ejecución con RESULT/RECIBO/CEB/manifiesto.

## Clasificación
**EJECUTADO/VERIFICADO:** descubrimiento de cuentas/repositorios; lectura de contratos/memoria; auditoría CAPCOT y revalidación de 12 IDs; verificación estática de preparador, gate, workflow y F007; lectura del bus #465 y Actions.

**NO EJECUTADO:** tests U7 en runtime, preparación de una nueva semilla, entrega a custodio, corrida certificada, QA narrativo independiente, promoción CAPCOT y workflows.

**PENDIENTE:** primer caso nuevo U7 que reúna evidencia primaria fechada y cohorte realmente nueva; custodio independiente que reciba y selle destino; luego runner y recibos. Para CAPCOT, revisor independiente, validación estructural/DOI y recepción Grok verificable. No se alteraron motores/catálogos/pesos/candados, data/*.json, main de CAPCOT/U7, secretos, permisos, ramas ni custodias.


## Complemento de verificación — 2026-12-10, 06:02 CDMX

### CAPCOT: lectura en frío de proyectos presentes solo en main

Se leyó la narración concatenada de los tres storyboards del 10-dic en main, sin consultar sus títulos, resúmenes, arcos, notas ni narrative_contract durante la evaluación:

- 2026-12-10_baldr-muerdago-frazer: 8 escenas, 206 palabras, 87 s; checks T/T/T/T/F/T/F; score 71, FAIL.
- 2026-12-10_tanda2-05_estigmas_dato: 7 escenas, 198 palabras, 88 s; checks T/T/T/T/F/T/F; score 71, FAIL.
- 2026-12-10_tanda2-06_estigmas_ciencia: 7 escenas, 201 palabras, 88 s; checks T/F/T/T/T/T/F; score 71, FAIL.

Los tres storyboards carecen de narrative_qa; dos terminan sin el cierre hablado exacto. No se escribieron campos QA en main, no se copiaron a feature y no se promovieron. La lectura y los flags detallados quedaron registrados en capcot-capsulas-imaginantes/feature/capcot-video-discovery-continuity/docs/briefs/2026-12-10_CONTROL_COLA.md, blob f3649620f8c2b4dec5fd69eb3ec8ba756f563293, commit 7b2fad4d73a91ff7ba801b90af213bfa1b655502.

### Motor U7: corrección de continuidad técnica

La gate Z90 de la rama alterno/cameo-pesos ya implementa R8; el bloqueo no es ausencia de código de Z90. F007 sí falla el contrato vigente: fechas parciales, sin nacimiento/muerte/Z90 ni ventanas desde nacimiento, fuentes secundarias Wikipedia y sin prueba de custodio independiente. No se abrió destino ni custodia.

La ruta entry-only existe (preparar_entrada_solo.py, suite y workflow), pero no se ejecutaron pytest ni Actions. No se creó semilla ni se incrementó n. El tablero DELEGACIONES.md quedó actualizado y releído en commit 02f08d86226868ee5194aca940321109cbd9396a, blob 174c5d6091340303a7880e47847fa3bac1b08482. PR #8, #9 y #11 siguen OPEN/NOT MERGED; no se fusionó nada.

### Cierre

EJECUTADO/VERIFICADO: lectura fría y reporte CAPCOT actualizado; revalidación de R8/F007 y existencia de ruta entry-only; actualización y lectura de vuelta de DELEGACIONES.md.

NO EJECUTADO: nuevas corridas U7, tests de entry-only, workflow, promoción CAPCOT, modificación de main o estados Grok. Issue #465 permanece abierto; su último comentario observado es del 3-dic, y no se emitió acuse fuera del cierre diario. No se modificaron motores canónicos, catálogo, pesos, data/*.json, custodias, secretos ni permisos.


## Cierre complementario — verificación de vuelta

- Se releyeron los 12 storyboard del lote 5–7 nov en CAPCOT feature; los 12 blob SHA coinciden con la tabla de 9-dic. No se repitió QA.
- Se inspeccionaron pasos y logs del último run CAPCOT visible, `46526348748` / job `142228281231`: valida el expediente Kuroshio en `storyboard_only`; no contiene `--check-doi` ni `narrative_qa`. SUCCESS no se usa como evidencia de esas compuertas.
- El informe CAPCOT quedó actualizado y releído en commit `dea8f9f07a2aa3727a6c43748a823125c3dceb1d`, blob `58291cf00f0d48317dff851e92d574a2ad4c66c3`.
- El workflow entry-only de U7 no tuvo run asociado al commit del tablero `02f08d86226868ee5194aca940321109cbd9396a`; ese commit solo modifica `DELEGACIONES.md`, no activa el filtro de semillas JSON. No se ejecutaron pruebas ni se disparó el workflow.
