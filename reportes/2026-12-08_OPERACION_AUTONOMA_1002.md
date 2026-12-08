# 2026-12-08 — Operación autónoma, inspección y actualización de estado

## Alcance inspeccionado
- GitHub: consultadas ambas conexiones instaladas. `marcosabines-hash`: cero repositorios devueltos. `marcojpad-hash`: 11 repositorios visibles; además de los tres repositorios principales, quedan clasificados como DESCUBIERTO_ADICIONAL: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`. Sin escrituras en adicionales.
- Continuidad: leídos CONTINUIDAD_CHATGPT, ESTILO_DE_TRABAJO, BOT_DOT_AUTONOMIA, PROYECTOS_Y_ESTADO y MAPA_HERRAMIENTAS. El checklist de migración y la auditoría transversal más reciente no quedaron localizados en esta inspección.
- Memoria compartida: leídos protocolo, índice, política de privacidad y hechos de estado/decisiones pertinentes.
- CAPCOT: leídos README, Plan Maestro, Contrato Operativo Unificado, Receta, Guía, QA narrativo en frío, contrato Grok, plantilla vertical, validador estructural, flujo de producción, workflow de dispatch y scripts/tendencias.py.
- U7: leídos arranque, sidecar, protocolo de ejecución, CEB, mapa de autoridad, reglas de avances, contrato operativo V7 en rama alterna, DELEGACIONES y plan del lote independiente. Consultados Issue #465 y sus comentarios recientes. No se abrió custodia ni destinos.

## Hallazgos nuevos verificados

### CAPCOT
- La autoridad editorial y técnica está en `docs/CONTRATO_OPERATIVO_UNIFICADO.md` y `docs/PLAN_MAESTRO_AUTOMATICO.md`.
- La ventana de producción autorizada descrita por el Plan es mañana 06:30–07:30, tarde 16:30–18:00 y slot fijo 23:30; la ventana 13:00–14:30 es experimental y 19:00–21:00 está retirada.
- El workflow `.github/workflows/capcot-grok-dispatch.yml` se activa por push limitado a `cola/entrada/*.json` o workflow_dispatch. No se disparó.
- La auditoría completa de inventario, proyectos, cola, salidas, historial, programación y los 12 IDs no pudo completarse con las lecturas puntuales disponibles. No se emitió QA ni se promovió ningún storyboard. No se creó radar: faltaba comprobar slots y rotación en las fuentes de datos vigentes y verificar DOI de candidatos.

### Motor U7
- Corrección importante frente a la ficha histórica: el contrato activo es `docs/CONTRATOS_OPERATIVOS_V7.md`; `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado y no es autoridad.
- El comentario más reciente disponible de #465 (2026-12-03) acredita un caso exploratorio Andrew Ng con RESULT/RECIBO/CEB/manifiesto auditados, pero no una cohorte ciega F007 independiente y no incrementa n.
- Ese comentario también informa que existe `preparar_entrada_solo.py` con separación de entrada/destino probada y que la gate Z90 actual calcula Z90 desde nacimiento/muerte y valida primer/último corte y ventanas. Esto sustituye el diagnóstico técnico antiguo de bloqueo absoluto de separación y gate incompleta.
- F007 independiente sigue en 0 según ese acuse; las fuentes y la custodia independiente del lote siguen sin acreditarse. No se ejecutó ni se incrementó n. No se abrieron custodia, destinos ni casos C01–C20.
- Issue #465 continúa abierto y su DELEGACIONES refleja la orden como pendiente.

## Estado de ejecución
- EJECUTADO: consultas GitHub, lectura de contratos y lectura de #465/comentarios.
- VERIFICADO: ramas y rutas leídas; hashes de blobs obtenidos; contenido del Issue #465 y comentario del 3-dic recuperados.
- INFERENCIA: no se puede certificar estado de cada proyecto CAPCOT ni aptitud de slots sin inventario completo y lectura de main/rotación/salidas.
- PENDIENTE: auditoría integral CAPCOT; lectura del checklist/auditoría transversal; comprobación actual de workflow runs/logs; verificación directa de runner y pruebas de `preparar_entrada_solo.py` y gate Z90 en U7; obtención de cohorte nueva con fuentes primarias y custodia independiente.

## Restricciones respetadas
No se modificaron `data/*.json`, estados Grok, cola, secretos, permisos, ramas, main de U7, motores canónicos, catálogo 244, pesos, FREEZE ni evidencia congelada. No se publicaron medios, no se dispararon workflows y no se consumieron créditos.
