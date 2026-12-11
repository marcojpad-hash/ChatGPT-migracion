# Operación autónoma — 2026-12-11, corte 00:05 CDMX

## Descubrimiento GitHub y memoria

**EJECUTADO / VERIFICADO**
- Consultadas las dos conexiones GitHub y sus instalaciones.
- `marcojpad-hash`: una instalación visible (ID 174841554, selección `all`); 11 repositorios visibles.
- `marcosabines-hash`: cero instalaciones y cero repositorios visibles; la consulta respondió sin error.
- Tres repositorios de alcance principal: `ChatGPT-migracion/main`, `capcot-capsulas-imaginantes/feature/capcot-video-discovery-continuity` y `motor-u6-storage/main`.
- Ocho adicionales clasificados `DESCUBIERTO_ADICIONAL`, solo lectura: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- Leídos el protocolo, índice y política de privacidad de memoria compartida; hechos consultados pertinentes. Leído el contrato multi-modelo y capacidades de orquestador-central en solo lectura.
- **Discrepancia de visibilidad:** `orquestador-central` aparece como público en GitHub, mientras la documentación de continuidad previa lo describe como privado. Se mantiene solo lectura y no se escriben datos operativos allí. `motor-u6-storage` aparece privado, consistente con la política de memoria consultada.

## CAPCOT

**EJECUTADO**
- Leídos Plan Maestro, Receta, Flujo Externo, contrato Grok, QA narrativo en frío, contrato operativo unificado, `scripts/tendencias.py`, `scripts/registro_editorial.py`, workflow de dispatch y registros de rotación/publicación.
- Reconciliados árboles recursivos de feature y main. Main contiene proyectos posteriores, incluidos 10-dic y paquetes futuros del 12, 14, 16, 18, 20, 21, 22 y 24-dic; no aparece proyecto fechado 11-dic. Feature no contiene paquete del 11-dic. No se encontró ocupación del slot fijo 23:30 del 11-dic en los inventarios consultados.
- RSS de Nature, Phys.org y Google Trends RSS México no accesibles desde esta herramienta. Se registraron literalmente los errores en el radar. Se consultó el respaldo oficial de Google Trends México (últimas 24 h); las tendencias visibles fueron mayoritariamente deportivas, videojuegos, personas y peso mexicano, sin señal científica directa.
- Investigación de cuatro candidatos recientes: incendios y estado de vegetación en ecosistemas contrastantes; relación EEG de superficie/actividad intracraneal; estimación ML de resistencia de rocas; diferencias transcriptómicas/estrógeno en modelo celular de esquizofrenia.
- Se intentó Crossref/resolvedor para los DOI disponibles; respuesta: `URL is not accessible via this tool`. No se etiquetó ningún DOI como verificado.
- **No se creó storyboard ni se promovió nada a cola.** Se creó únicamente el radar `docs/briefs/2026-12-11_RADAR_CAPCOT.md` en feature.
- Commit de creación: `cd2e448021bd5bb5599853034c04810dcf87e9eb`. Lectura de vuelta: blob `66cdb59b0c2283857bf9db8645534be2b751a295`; contenido coincide con el archivo creado.
- Estado: investigación registrada; **PENDING_CROSSREF / PENDING_SOURCE para storyboard y handoff**. No se creó estado Grok, no se disparó workflow, no se enviaron webhooks, no se generaron medios y no se modificó `data/*.json` ni `main`.

## Motor U7 (repositorio histórico motor-u6-storage)

**EJECUTADO / VERIFICADO**
- Se comprobó que `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado y no es autoridad. El contrato vigente es `docs/CONTRATOS_OPERATIVOS_V7.md`.
- Rama de trabajo confirmada: `alterno/cameo-pesos`, HEAD `1ee36f31a32bb9b3aac3df73391d53c820c1275a`. `main` se mantiene como solo consulta.
- Leídos contrato U7, `DELEGACIONES.md`, ruta `casos/fabrica/preparar_entrada_solo.py`, semillas F007 y Issue maestro #465 en solo lectura. No se abrió `destinos_lote_F007.py`, custodia ni desenlaces.
- La ruta entry-only existe y su contrato/código declara que solo escribe entrada y hash; no ejecuta el motor ni carga destinos. El tablero documenta la suite de pruebas y workflow, pero no se ejecutaron pytest ni Actions en este corte.
- F007 continúa rechazado: ocho sujetos, dos cortes por sujeto, referencias secundarias Wikipedia, fechas parciales y ausencia de cohorte/destino independiente aptos. No se preparó semilla ni se invocó runner.
- Issue #465: última actualización observada 2026-12-11 00:01:45Z; acuse del 10-dic registra cero corridas F007+ independientes y cero incremento de n. Caso exploratorio histórico Andrew Ng del 2-dic no es cohorte ciega certificada y no aumenta n.
- Gate Z90 R8 y ruta entry-only existen en la rama activa; su existencia no demuestra por sí sola integración end-to-end ni corrida válida.
- **Resultado:** cero casos independientes nuevos; n no aumenta. No se modificaron motores canónicos, catálogo 244, pesos, FREEZE, C01–C20, destinos, custodia, ramas ni PRs.

## Pendientes persistentes y siguiente paso mínimo

1. **CAPCOT:** completar verificación Crossref/resolvedor y lectura íntegra de fuentes primarias antes de decidir si algún candidato merece storyboard. Después repetir comprobación de fecha+slot y duplicados. No promover sin QA narrativo independiente PASS y validador estructural + DOI.
2. **U7:** recibir sujeto/case_id nuevo con evidencia primaria fechada apta por corte y, por separado, destino sellado entregado por custodio independiente. Solo entonces usar la ruta entry-only; ejecutar únicamente tras confirmar custodia y runner.
3. **Migración:** handoff de segunda sesión/modelo y verificación de conectores desde esa sesión siguen sin prueba nueva en este corte.
4. **Privacidad:** mantener orquestador-central y demás repositorios adicionales en solo lectura mientras persista la discrepancia documental de visibilidad.

**Separación de estados:** EJECUTADO = consultas y creación del radar; VERIFICADO = lectura de vuelta del radar, refs/HEAD, issue y archivos; INFERENCIA = slot 23:30 sin ocupación según árboles/registros visibles; PENDIENTE = Crossref, QA/handoff Grok, cohorte U7 y custodia independiente.


## Ampliación de operación — 2026-12-11, corte 04:02 CDMX

### Revalidación

- Reconsultadas las dos conexiones GitHub. La cuenta `marcosabines-hash` devolvió cero repositorios; `marcojpad-hash` devolvió los mismos 11 repositorios visibles. Los ocho adicionales siguen en solo lectura.
- Releídos `docs/briefs/2026-12-11_RADAR_CAPCOT.md`, el workflow `.github/workflows/capcot-grok-dispatch.yml` y `docs/GROK_STATUS_CONTRACT.md`. Los blobs coinciden con la ficha de las 00:05. No hubo cambio de radar que justificara duplicarlo.
- La instrucción `ajustes_entre_modelos/PARA_CHATGPT_faltantes_ahora.md` es un documento operativo de noviembre, no un inventario actual de diciembre. No se usó para declarar completos los 12 IDs históricos ni para promover paquetes.
- El workflow CAPCOT se inspeccionó estáticamente: push a `cola/entrada/*.json` puede crear handoff; el webhook depende de ambos secretos. No se ejecutó.
- Consultado issue #465 en solo lectura. Sigue OPEN; el cuerpo mantiene la orden permanente. No se dejó comentario ni se creó un issue de acuse en esta ejecución.

### Corrección de autoridad U7

- Se leyó `alterno/cameo-pesos/CONTRATO_OPERATIVO_RAMA_VIGENTE.md`: se declara expresamente documento archivado y remite a `docs/CONTRATOS_OPERATIVOS_V7.md`, única autoridad contractual. Por ello prevalece U7; la etiqueta histórica U6 del repositorio no cambia la autoridad.
- El contrato V7 y `DELEGACIONES.md` describen el proyecto como Motor U7.
- Se releyó `casos/fabrica/semillas_lote_F007.py`: ocho sujetos, dos cortes por sujeto; las fuentes declaradas son Wikipedia/secundarias y los roles de preparador/custodio señalan al mismo actor. F007 no satisface independencia ni fuente primaria. No se abrió archivo de destinos ni custodia.
- `casos/fabrica/README.md` documenta la ruta entry-only JSON existente, pero también establece que F007 no debe procesarse por esa ruta y que la entrada no equivale a corrida ni a cohorte certificada.
- `motor/calibracion/gate_z90.py` en la rama activa implementa validación biográfica de Z90; el README fecha la revisión integral el 21-nov. Esto corrige la nota anterior que describía la gate como incompleta. No demuestra por sí solo que exista una corrida ciega certificada ni elimina la necesidad de custodio independiente.
- No se ejecutó ningún preparador, runner, prueba o workflow. No se incrementó n y no se reejecutaron C01–C20.

### Resultado incremental

**EJECUTADO / VERIFICADO:** consultas y lecturas de vuelta de los archivos anteriores; revalidación de autoridad U7, estado F007 y contrato Grok.

**NO EJECUTADO:** auditoría integral individual de todos los storyboards y los 12 IDs históricos; ejecución de `scripts/tendencias.py`; validación DOI/Crossref; QA narrativo independiente; preparación o corrida U7; workflows, webhook y publicación.

**Bloqueos precisos:** la herramienta GitHub disponible permite leer/escribir archivos, pero no ejecutar el script local CAPCOT ni correr pytest/runner en el repositorio. RSS y Crossref/resolvedor ya constan inaccesibles en el radar. La preparación U7 de F007 está excluida por fuentes secundarias y falta de custodia independiente; no se intentó eludir esa separación.

