# Reconciliación autónoma — 2026-12-10, actualización 12:00 CDMX

## Alcance y fuentes consultadas
- Cuentas GitHub conectadas: `marcojpad-hash` (instalación visible ID 174841554; listado de repositorios devolvió 12 repositorios en la primera respuesta) y `marcosabines-hash` (sin instalaciones ni repositorios devueltos).
- Repositorios principales confirmados: `ChatGPT-migracion/main`, `capcot-capsulas-imaginantes/feature/capcot-video-discovery-continuity`, `motor-u6-storage/main`; U7 se trabaja únicamente en `motor-u6-storage/alterno/cameo-pesos`.
- Adicionales descubiertos y mantenidos en solo lectura: `orquestador-central`, `memoria-compartida`, `agente-cero-costo`, `red-teaming-safety-u6`, `baterias-tokens`, `baterias-memoria`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`. No se hicieron escrituras en ellos.
- Se releyeron el protocolo e índice de memoria compartida, política de minimización, contrato multi-modelo y capacidades verificadas. `docs/CAPACIDADES_MODELOS.md` no existe en la raíz de orquestador-central; la ruta válida `docs/CAPACIDADES_MODELOS.md` sí se leyó. El contrato U7 vigente es `docs/CONTRATOS_OPERATIVOS_V7.md`; `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado y no gobierna.

## CAPCOT — expediente 2026-12-10 piel/eczema
**EJECUTADO / VERIFICADO:** se cotejaron los commits `3f0efae1e80ec0e106615ad409ef7532571a68ed`, `97f1ef75d4cf8d66ebfdb2b7ec40c057deb77b59`, `6010f41946ebbbf77270618057718da71b6710f2` y `8c3d3df8b3ed3916fa5ec0d2d402f195ad3b885a`, junto con el mismo paquete en `main`.
- El storyboard existe como `cola/entrada/2026-12-10_piel-mapa-eczema/storyboard.json` (no como archivo plano). La ruta anidada no coincide con el selector del workflow, que solo procesa `cola/entrada/*.json`: **NOT_DISPATCHABLE por ruta**.
- El estado individual `cola/estado/2026-12-10_piel-mapa-eczema.json` no se pudo leer (404): **RECEPCION_GROK_NO_CONFIRMADA**.
- La programación está registrada en ambas ramas: `publish_at=2026-12-10T23:15:00Z` = 17:15 CDMX. La misma programación en `main` y feature da **CONFLICTO_DE_SLOT_ENTRE_RAMAS**. También aplica **PROCESAMIENTO_PREEXISTENTE_NO_REDISPATCHAR**. No se movió, duplicó, canceló ni redispatchó el paquete.
- El JSON no cumple el contrato de storyboard-only: contiene `asset_filename` por escena y `export.filename`; el bloque de medios/estado no está en el formato sin assets requerido. Tiene 7 escenas y 82 s declarados más 6 s de cortinilla, pero la narración está por debajo del mínimo de 170 palabras y no se observan campos de mapa con coordenadas reales ni dato/gráfico estructurado. No hay base para declarar validador estructural PASS.
- QA narrativo: **FAIL, score 0, critical_flags=[REVISION_INDEPENDIENTE_AUSENTE]**. No se registra QA en el storyboard: la lectura disponible no constituye una revisión independiente posterior y verdaderamente ciega respecto de los metadatos.
- La fuente RSS y Trends del radar previo reportó errores de acceso; el brief 2026-12-10 mantiene los cuatro candidatos en PENDING_CROSSREF. No se ejecutó el script del repositorio ni se afirma que se haya parseado RSS. No se creó material audiovisual.

## Motor U7
- **EJECUTADO / VERIFICADO:** relectura del contrato vigente, `DELEGACIONES.md`, plan de lote independiente, gate Z90 y snapshot de Actions en main.
- Última auditoría automática observada: run `48404437392`, completado con éxito el 2026-12-09 15:02:34 CDMX; es auditoría de corridas, no corrida del motor.
- El tablero `DELEGACIONES.md` registra la revalidación del 2026-12-10: ruta `preparar_entrada_solo.py` y suite existen; no se ejecutaron pytest ni workflow; no se creó semilla. F007 continúa inválido (8 sujetos, fuentes secundarias/Wikipedia, fechas parciales y preparador/custodio sin independencia demostrada). No se abrió destino ni custodia.
- Issue maestro #465 fue leído en solo lectura; su última actualización visible es 2026-12-03. No hay nueva entrega custodial independiente acreditada. **Cero casos nuevos certificados en esta revisión; n independiente no aumenta.** No se invocó fábrica ni runner.
- La gate Z90 en la rama activa sí contiene R8 para calcular Z90 y validar extremos/ventanas. No se ejecutó su suite en esta revisión. No se modifica Engine V5, catálogo 244, candados ni resultados congelados.

## Continuidad y bloqueos concretos
- No se encontró una acción segura para promover o reparar el paquete CAPCOT: existe programación previa en ambas ramas y falta recepción Grok; tocarlo podría duplicar/cancelar una publicación ya preparada.
- Para U7, la ruta entry-only está disponible pero no se puede crear una semilla válida sin sujeto nuevo con fuente primaria fechada y custodio independiente. El siguiente paso mínimo es recibir ambos insumos; después se puede usar solo la ruta entry-only y esperar destino sellado.
- No se modificaron secretos, permisos, ramas, workflows, `data/*.json`, main de CAPCOT, ni repositorios adicionales.
