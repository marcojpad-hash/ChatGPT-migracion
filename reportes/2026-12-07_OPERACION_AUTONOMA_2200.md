# Operación autónoma — 2026-12-07, corte 22:00 CDMX

## Resultado ejecutivo
- Se revisaron continuidad, memoria compartida, autoridad CAPCOT/U7, ramas, Issues, Actions y los registros vigentes disponibles.
- No se fabricaron corridas U7, QA independiente CAPCOT, recepción Grok ni publicación.
- Se identificó y documentó una pieza de producción preexistente en CAPCOT main que no debe redispatcharse.
- No se escribió en motor-u6-storage: el repositorio aparece **público** en GitHub, mientras memoria compartida y contratos de trabajo lo clasifican como **privado**. La discrepancia sigue abierta.

## GitHub: cuentas e inventario
- Conexión `marcosabines-hash`: instalación/cuentas/repositorios visibles = 0.
- Conexión `marcojpad-hash`: instalación activa y 11 repositorios visibles.
- Repositorios del alcance: `ChatGPT-migracion`, `capcot-capsulas-imaginantes`, `motor-u6-storage`.
- DESCUBIERTO_ADICIONAL, solo lectura: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- `orquestador-central` y el resto de adicionales no recibieron escrituras.

## CAPCOT
### Rama de trabajo
- Rama: `feature/capcot-video-discovery-continuity`.
- Radar 2026-12-07 ya existe: `docs/briefs/2026-12-07_RADAR_CAPCOT.md`, blob SHA `aa3c9966a2860a2dfc3143585d3dba4cb1e95ad5`.
- Control de cola 2026-12-07 ya existe: `docs/briefs/2026-12-07_CONTROL_COLA.md`, blob SHA `4b598d4ff2516a16f6a104d5b47b149b0302e88a`, commit auditado `d30814995de642e3b6100d19d968115264a3d690`.
- El control existente inventaría 88 storyboards en proyectos; no detecta storyboard del 7-dic en la rama feature. Para el lote obligatorio del 5–7 nov registra 2 PASS y 10 FAIL. Los PASS no equivalen a handoff porque no se acreditaron todas las compuertas.
- El workflow `.github/workflows/capcot-grok-dispatch.yml` escucha solo `cola/entrada/*.json`; el selector push usa `^cola/entrada/[^/]+\.json$` y el selector manual usa `-maxdepth 1`. No acepta paquetes anidados.

### Verificación adicional de main: 2026-12-07_diamantes-cuanticos
- En `main` existe `proyectos/2026-12-07_diamantes-cuanticos/` y una copia en `cola/entrada/2026-12-07_diamantes-cuanticos/storyboard.json`. Ambas tienen el mismo blob SHA `3f3f3063ae854a1ba4e7c4afe4f538e2544069e1`.
- `proyectos/2026-12-07_diamantes-cuanticos/programacion.json` existe (SHA `f22c5e044e220445c2d1e0e5e720d3d9cbe20f5f`): indica YouTube/TikTok, `publish_at=2026-12-07T23:15:00Z` (17:15 CDMX), estado `programado_para_montaje` y nota de que falta montar MP4. Esto acredita programación/preparación previa, **no publicación**.
- Clasificación: `PROCESAMIENTO_PREEXISTENTE_NO_REDISPATCHAR` y `CONFLICTO_DE_SLOT_ENTRE_RAMAS` (main ocupa la fecha/ventana; feature no contiene el proyecto del día).
- La copia está anidada, por lo que es `NOT_DISPATCHABLE` según el workflow actual. No se movió ni duplicó.
- `cola/estado/2026-12-07_diamantes-cuanticos.json`: 404; registrar `RECEPCION_GROK_NO_CONFIRMADA`. No crear estado.
- `salidas/2026-12-07_diamantes-cuanticos`, `proyectos/.../frames` y `publicaciones/`: 404/no presentes en las rutas consultadas. El storyboard referencia `asset_filename` bajo `frames/`; clasificar `MEDIOS_NO_VERIFICADOS_EN_REPOSITORIO`.
- La lista de `salidas/` no contiene una salida de este project_id. La cola main contiene 43 entradas (directorios/archivos), entre ellas el directorio anidado de diamantes; no hay JSON plano para ese proyecto.
- Actions más reciente observada en CAPCOT main: CodeQL dinámico run `47977056303`, éxito. No es evidencia de dispatch CAPCOT ni de recepción Grok.
- Issue CAPCOT #16 sigue abierto con encargos de subida/resubida externa; no se enviaron mensajes, archivos ni publicaciones.

## Motor U7
- Autoridad actual en `alterno/cameo-pesos`: `docs/CONTRATOS_OPERATIVOS_V7.md` (blob SHA `fa76649282dbbe02747eb9b3c88d7ee60d5961b4`). El archivo `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está explícitamente archivado y no es la autoridad.
- `DELEGACIONES.md` sigue mostrando la orden permanente como PENDIENTE.
- Issue bus #465: último acuse visible 2026-12-02. Se documenta una ejecución exploratoria `EXPLORATORIO_ANDREW_NG_20261202`, run Actions `46821931594`, COMPLETED con RESULT/RECIBO/CEB/manifiesto verificados; es el mismo case_id tras corrección de fuente, sin destino sellado independiente y **no incrementa n**.
- Revalidación del código: `casos/fabrica/preparar_entrada_solo.py` (blob SHA `891e37a482207399f9f929824e0935486b4b95b1`) es una ruta entry-only separada; escribe entradas, no destinos. No se ejecutó porque no hay cohorte elegible/custodio ni entrega de destino sellado.
- `motor/calibracion/gate_z90.py` (blob SHA `5d4627514e7aa33500183fc395b6795bb4fb925d`) incorpora `Z90_BIRTH_DEATH_WINDOWS_V2_20261123`: calcula Z90 desde nacimiento/muerte, valida primer corte en nacimiento, ventanas desde nacimiento, cierres crecientes y último corte exactamente en Z90. La gate ya no es el bloqueo técnico antiguo descrito en la ficha; la independencia del custodio y la evidencia primaria siguen siendo compuertas separadas.
- Actions de la rama `alterno/cameo-pesos`: el run más reciente listado es `46821931594` (2-dic, push, éxito). No hay corrida F007 independiente nueva acreditada.
- Dossiers consultados de Benjamin Franklin y Robert Louis Stevenson siguen PARCIAL/NO LISTO_ENTRADA; los comentarios #465 también describen pendientes de evidencia primaria para otros candidatos. No abrir custodia, destinos ni desenlaces; C01–C20 no se reejecutaron.
- **Bloqueo de privacidad:** GitHub devuelve `motor-u6-storage.private=false`, mientras `memoria-compartida/hechos/proyectos.md` y la documentación del stack lo describen como privado. No escribir en `DELEGACIONES.md`, avances ni Issues de ese repositorio hasta resolver visibilidad. Se continuó solo con lectura.

## Estados y siguientes pasos mínimos
- CAPCOT: mantener diamantes en estado de procesamiento preexistente/no redispatch; Grok solo puede confirmar recepción mediante estado individual auténtico. La rama feature requiere auditoría de los 12 IDs ya inventariados si cambia alguno; no repetir PASS válido sin cambio de narración.
- U7: custodio independiente debe entregar un destino sellado verificable para una cohorte con fuentes primarias y entradas válidas; después se podrá usar el runner existente. No usar la fábrica combinada ni aumentar n con exploratorios.
- Continuidad: este registro es una bitácora de lecturas y clasificación; no acredita publicación, recepción, QA ni corrida F007.
