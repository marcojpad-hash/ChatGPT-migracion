# Operación autónoma — 2026-12-12, run 11

## GitHub, alcance y memoria

**EJECUTADO / VERIFICADO**
- Consultadas instalaciones y repositorios en ambas conexiones GitHub:
  - `marcosabines-hash`: 0 instalaciones y 0 repositorios visibles.
  - `marcojpad-hash`: instalación 174841554, selección all; 11 repositorios visibles.
- Repositorios principales: `ChatGPT-migracion` (main), `capcot-capsulas-imaginantes` (feature), `motor-u6-storage` (main + rama operativa alterna).
- Adicionales, solo lectura: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- Visibilidad observada: CAPCOT público; Motor U6 privado; orquestador-central público. La documentación histórica que lo describe privado está desactualizada frente a GitHub; se conserva solo lectura. No se escribieron repositorios adicionales.
- Leídos protocolo, índice, política de privacidad y hechos pertinentes de memoria compartida; contrato multi-modelo y capacidades de orquestador-central. No se transmitieron secretos ni datos personales.

## CAPCOT

**EJECUTADO**
- Leídos Plan Maestro, Receta, Guía, Flujo Externo, contrato unificado, QA narrativo en frío, `AGENTS.md`, `scripts/tendencias.py`, `scripts/registro_editorial.py`, estilos, workflow de dispatch y registros de control/rotación/publicación.
- Reconciliados los inventarios de `proyectos/`, `cola/entrada/`, `cola/bloqueados/`, `salidas/`, briefs y `data/` en feature; también proyectos y entradas de main.
- Main ya contiene cuatro proyectos del 12-dic: `2026-12-12_animal-keiko`, `2026-12-12_lang-mitos-sol`, `2026-12-12_tanda2-07_vudu_dato`, `2026-12-12_tanda2-08_vudu_ciencia`. Se inspeccionaron los cuatro storyboards. No se asignó un quinto slot ni se duplicó contenido.
- La cola feature contiene una carpeta heredada anidada del 9-nov; el workflow escucha únicamente `cola/entrada/*.json` y el selector exige JSON plano de primer nivel. No es dispatchable por esa ruta. No se disparó Actions, no se envió webhook y no se creó estado Grok.
- Se creó `docs/briefs/2026-12-12_RADAR_CAPCOT.md` en feature. Incluye cuatro candidatos (entrelazamiento electrón-fotón, larvas de Drosophila y levaduras del vino, patrones de rocas lunares y prueba de pulsos para desgaste de baterías), fuentes, límites y recomendación. Commit `7e1d55277b52a652c0f32d3210ff12ca798c3d4d`; lectura de vuelta blob `1d3fc8428473bdfca139c18f3c245c9a8ea8e582`.
- DOI/Crossref no se marcó como verificado: las páginas editoriales/institucionales aportan DOI en algunos candidatos, pero el endpoint Crossref no fue accesible desde la herramienta web. El candidato lunar queda PENDING_SOURCE primario y baterías depende aún de localización secundaria.
- No se creó storyboard, narrative_qa, entrada de cola, medio, placeholder, publicación ni programación. No se modificó `data/*.json` ni main.

**PENDIENTE**
- Lectura íntegra de artículos primarios y Crossref/resolvedor para los candidatos antes de cualquier storyboard.
- Auditoría individual restante del inventario histórico de 99 storyboards; el control del 11-dic ya delimitó backlog prioritario y relectura 12/12 del lote 5–7 nov, con 2 PASS existentes y 10 FAIL. No se reescribieron narraciones ni QA.

## Motor U7 (slug histórico motor-u6-storage)

**EJECUTADO / VERIFICADO**
- Leídos FeedMe, inicio de sesión, README, contrato de carpetas, instrucciones de continuidad, sidecar, protocolo de ejecución/lectura, CEB, mapa de versiones, reglas de avances, contrato operativo V7 vigente, tablero `DELEGACIONES.md`, README de fábrica, preparador entry-only, su suite de pruebas, semillas F007, gate Z90 y plan de siguiente lote.
- `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado; la autoridad vigente es `docs/CONTRATOS_OPERATIVOS_V7.md`. Rama operativa: `alterno/cameo-pesos`; main solo consulta. Último commit observado en rama activa: `f79817f6466eb834d2254324b29f9ab66a791330`. Main: `b26d923bc2a8d10a9e73ea19711a2394e8d6cb9b`.
- Hallazgo nuevo: la rama activa ya tiene una ruta real entry-only, `casos/fabrica/preparar_entrada_solo.py`, y suite `test_preparar_entrada_solo.py`. El código declara escritura exclusiva de entrada + SHA; no carga destinos ni corre el motor. **No se ejecutó** porque no hay cohorte nueva apta y sellada.
- F007 se revalidó: ocho sujetos, dos cortes y referencias Wikipedia secundarias; no es cohorte independiente. No se abrió `destinos_lote_F007.py`, custodia ni desenlaces. No se preparó ni ejecutó ningún caso.
- Gate Z90 R8 está implementada en la rama activa; el propio módulo advierte que no prueba independencia humana del custodio ni semántica de ventanas. No se declara corrida biográfica certificada.
- Issue maestro #465 sigue OPEN. Último acuse leído, 11-dic 00:01:45Z, reporta 0 corridas F007+ independientes y 0 incremento de n; el caso Andrew Ng de 2-dic sigue siendo exploratorio, no ciego certificado.
- Se detectó una reparación reciente distinta de las corridas: PR #42 fusionado a `alterno/cameo-pesos` como `511deab43689366040a768673b819fc0ccaa8f3f`. Corrige cuatro fallos (B6/NO_APLICA, familia de banda fuera de candidatas, normalización/alineación TUSI, StinkBox sin vault) y agrega siete regresiones. Engine V5 y catálogo 244 permanecen protegidos.
- Verificación CI: run #124 `48951139459`, SUCCESS, 164 passed / 0 failed. Fue ejecutado sobre PR #43 de verificación, cuyo head está tres commits por delante del merge de PR #42 y modifica workflow, import de pruebas y registro; no modifica módulos de producción. PR #43 quedó cerrado sin merge. Por tanto, la suite CI sí ejecutó las siete regresiones sobre el código de producción ya integrado; no equivale a una corrida de casos U7 ni aumenta n.
- El archivo `avances/2026-12-12_ChatGPT_reparacion_cuatro_fallos.md` fue releído y contiene la actualización a 164/0. No se modificó ni se fusionó nada en este run.

**PENDIENTE**
- Cohorte nueva con sujetos/case_id independientes, fuentes primarias fechadas por corte, Z congelado antes de H1/H2 y destino sellado por custodio independiente.
- Solo después: ejecutar y verificar la ruta entry-only; luego runner y RESULT/RECIBO/CEB/manifiesto conforme al contrato. n independiente no aumenta en este run.

## Clasificación del resultado

- **EJECUTADO:** lecturas remotas, auditoría de inventarios priorizados y creación del radar CAPCOT.
- **VERIFICADO:** lectura de vuelta del radar; estado del issue #465; PR #42/#43, merge commit, run CI #124, archivos de preparación U7 y autoridad de rama.
- **INFERENCIA:** la fecha 12-dic no admite un storyboard adicional sin riesgo de duplicación; se basa en cuatro proyectos ya existentes en main, no en un registro de publicación.
- **NO EJECUTADO:** scripts RSS locales, Crossref API, validadores Python/pytest locales, preparador entry-only, runner U7, workflows de dispatch CAPCOT, webhook, QA narrativo independiente, medios y publicación.

## Siguiente paso mínimo
1. CAPCOT: recuperar artículos primarios y cerrar Crossref; luego auditar el backlog restante sin repetir PASS válido.
2. U7: no usar F007; recibir cohorte nueva y custodia independiente. La ruta entry-only ya existe, pero no debe ejecutarse sobre datos inválidos.
