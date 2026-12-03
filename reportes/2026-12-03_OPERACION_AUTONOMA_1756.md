# Operación autónoma — 2026-12-03, corte 17:56 CDMX

## CAPCOT — inspección y corrección mecánica

- Se consultó la rama `feature/capcot-video-discovery-continuity` y el commit más reciente observado en el repositorio CAPCOT: `4bc4f20c78627db0a7897ac8b9f39aaa1997a451` (paquete Bennu del 3-dic).
- El paquete `2026-12-03_bennu-fosfoesteres` tiene copia en `proyectos/` y copia heredada en `cola/entrada/<id>/`. La copia de cola incluye `programacion.json` para YouTube/TikTok, privacidad `private`, hora CDMX 17:15 (UTC 23:15). Por procesamiento/programación preexistente: `PROCESAMIENTO_PREEXISTENTE_NO_REDISPATCHAR`. No se duplicó, canceló ni modificó la cola.
- `cola/estado/2026-12-03_bennu-fosfoesteres.json` devolvió HTTP 404 de GitHub Contents: registrar exactamente `RECEPCION_GROK_NO_CONFIRMADA`.
- La ruta de entrada es anidada. El workflow inspeccionado en `.github/workflows/capcot-grok-dispatch.yml` selecciona JSON planos en `cola/entrada/*.json` tanto para push como para dispatch; esta ruta anidada no coincide con el selector. No se disparó workflow.
- Inspección estructural del storyboard de proyecto (no ejecución del validador): 8 escenas, 150 palabras de narración, duración declarada 85 s, voz `es-MX-JorgeNeural` +7% / -2Hz. Incumple el mínimo de 170 palabras. También carecía de mapa/dato-gráfico verificables, tenía rutas `asset_filename` en las escenas y `export.filename`; no se encontró `narrative_qa`.
- No se pudo efectuar QA narrativo independiente en frío: durante la inspección inicial se conocieron metadatos fuera de la narración. No se simula revisión; estado narrativo no aprobado y sin promoción.
- Corrección mecánica ejecutada únicamente en `proyectos/2026-12-03_bennu-fosfoesteres/storyboard.json`, commit CAPCOT `b25682a809ffd250d070e7973255a086f84a967d`: eliminados `asset_filename`, `asset_type` y `asset_path` de escenas; `approved_assets=[]`; `export.render_status=NOT_GENERATED` sin nombre/ruta; `publicacion.status=PENDIENTE_DECISION_GROK`. Lectura de vuelta por el mismo commit confirmó cero rutas de medios. No se reescribió narración ni claims. El JSON sigue sin ser apto para handoff.
- El radar del 3-dic ya contiene cuatro candidatos científicos de Nature publicados el 2-dic; esta ejecución verificó de forma primaria adicional el estudio de tardígrados: Nogales Moral et al., Nature, DOI `10.1038/s41586-026-11365-y`, publicado 2-dic-2026. La fuente primaria describe un modelo ex vivo de células de almacenamiento de `Ramazzottius varieornatus`; no extrapolar a todos los tardígrados. Crossref REST no se consultó y no se declara DOI verificado por Crossref. El radar existente no se duplicó y no se asignó un slot.
- Horarios `main:data/horarios.json` consultados: ventana tarde activa 16:30–18:00; 23:30 sigue como slot fijo del dato del día según flujo externo, pero no se creó otro storyboard porque los slots del 3-dic ya tienen procesamiento/programación en main y no se completó reconciliación de rotación/publicaciones.

## Motor U7 (slug histórico U6)

- Se releyeron `DELEGACIONES.md`, `docs/CONTRATOS_OPERATIVOS_V7.md`, `avances/REGLAS.md`, `docs/CEB_INVESTIGAR_Y_RESOLVER.md`, `PROTOCOLO_EJECUCION_Y_LECTURA_LLM.md`, arranque de main, issue #465 y protocolo de memoria.
- La autoridad contractual activa consultada es `docs/CONTRATOS_OPERATIVOS_V7.md` en `alterno/cameo-pesos`; el archivo histórico `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` no se usó para sobreescribir la autoridad actual.
- Issue #465 sigue siendo orden permanente; no se encontró entrega nueva de cohorte sellada en el material consultado. No se ejecutaron casos, no se abrió custodia, no se contó n nuevo ni se afirmó calibración.
- No se ejecutó suite local: el conector GitHub permite lectura/escritura de contenidos pero no proporciona shell/runner de este repositorio. No se dispararon Actions.
- El repositorio `motor-u6-storage` aparece como público en el inventario de GitHub, en contradicción con documentación que lo describe como privado. Por política de minimización, no se escribió en el repositorio U7 ni en repositorios adicionales; no se publicó información operativa sensible ni se cambió privacidad.

## Cuentas y repositorios

- Cuenta conectada `marcojpad-hash`: 11 repositorios devueltos en la consulta de inventario.
- Cuenta conectada `marcosabines-hash`: cero repositorios devueltos.
- Ocho repositorios no principales continúan clasificados como DESCUBIERTO_ADICIONAL / solo lectura. No se consultó el contenido de repositorios adicionales más allá de documentos obligatorios de memoria y coordinación.

## Clasificación

- **EJECUTADO:** lecturas de contratos, issue, archivos de CAPCOT, inventario de repositorios y corrección mecánica del storyboard de proyecto.
- **VERIFICADO:** commit CAPCOT `b25682a809ffd250d070e7973255a086f84a967d` leído de vuelta; cero rutas de medios en la copia de `proyectos/`.
- **INFERENCIA:** la ruta anidada no será seleccionada por el workflow inspeccionado, porque sus filtros explícitos son de profundidad 1.
- **PENDIENTE:** auditoría integral de salidas/publicaciones/12 IDs y Actions/logs si aparecen cambios posteriores; ejecución real del validador estructural y Crossref; revisión narrativa independiente sin contaminación; resolver la recepción/estado de Grok con el actor responsable; cohorte U7 con fuentes primarias, separación preparador-custodio y runner/custodia verificables; resolver discrepancia de privacidad U7.
