# Operación autónoma — 2026-12-12, 05:58 CDMX

## Alcance y fuentes verificadas

- GitHub: conexión `marcojpad-hash`, instalación 174841554 con selección `all`; 11 repositorios visibles. La conexión `marcosabines-hash` devolvió 0 instalaciones y 0 repositorios, sin error. Se clasifican como `DESCUBIERTO_ADICIONAL` los repositorios distintos de los tres principales; no se escribió en ellos.
- Repositorios adicionales observados: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker` y `microserie-heredera-voces`. El issue #465 de agente-cero-costo se consultó en solo lectura.
- Se leyó la política de privacidad compartida. `orquestador-central` permanece solo lectura. No se transmitieron datos personales ni secretos.

## CAPCOT — feature/capcot-video-discovery-continuity

**EJECUTADO / VERIFICADO**
- HEAD de feature observado: `7e1d55277b52a652c0f32d3210ff12ca798c3d4d`; commit del radar 12-dic: `docs(CAPCOT): registrar radar científico 2026-12-12`.
- Se leyó `docs/briefs/2026-12-12_RADAR_CAPCOT.md`: cuatro candidatos documentados; DOI/Crossref no acreditado para ninguno. El radar indica expresamente `NO_CREAR_STORYBOARD`.
- Se inspeccionó el árbol de feature: 290 entradas bajo `proyectos/`, 99 storyboards históricos según el control del 11-dic; los últimos storyboards de feature llegan al 3-dic. No hay storyboard de feature para el 12-dic.
- Se cruzó contra `main` en solo lectura, HEAD `4fed4e999b83320a6d3a5c0df2fa4df52e7f77c3`. Main contiene cuatro proyectos con prefijo 12-dic: `animal-keiko`, `lang-mitos-sol`, `tanda2-07_vudu_dato` y `tanda2-08_vudu_ciencia`. La fecha está ocupada entre ramas; no se crea otro paquete.
- `cola/entrada/` en feature tiene ocho entradas de árbol, sin JSON plano raíz; `cola/estado/` no existe en el árbol. El workflow `capcot-grok-dispatch.yml` solo acepta JSON plano en `cola/entrada/*.json` y el selector de push exige exactamente esa ruta. No se disparó el workflow ni se envió webhook.
- Se leyó el control del 11-dic y la relectura fría del lote 5–7 nov. Se conserva el estado previo: 12 IDs, 2 PASS narrativos y 10 FAIL; no se reescribió QA ni narración. El control del 11-dic deja Bennu en FAIL/43 y catorce campos hidrotermales en FAIL/68. No se repitió un PASS válido.
- El storyboard Bennu fue releído: 8 escenas, pero la auditoría anterior reporta 147 palabras y 78 s de escenas + 6 s de cortinilla = 84 s, debajo de 170–235 palabras y 75–90 s solo si se cuenta el total; aun así falla QA narrativo (43). No promover ni reescribir durante auditoría.

**PENDIENTE CON CAUSA**
- Crossref/resolvedor y lectura primaria integral de candidatos: el radar deja PENDING_CROSSREF/PENDING_SOURCE; sin eso no hay fuente apta para storyboard.
- QA narrativo independiente PASS, validación estructural y verificación DOI son compuertas separadas; no se satisface ninguna por el mero éxito de Actions.
- Recepción Grok: no hay `cola/estado/<project_id>.json`; no inferir recepción desde commits/markers. La falta de estado individual no autoriza crear uno.

## Motor U7 — motor-u6-storage / alterno/cameo-pesos

**EJECUTADO / VERIFICADO**
- Autoridad vigente comprobada: `docs/CONTRATOS_OPERATIVOS_V7.md`. `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado y no es autoridad. `main` queda solo consulta.
- `DELEGACIONES.md`, FeedMe, inicio de sesión y protocolo de ejecución/lectura fueron consultados. El tablero sigue mostrando la orden permanente #465 pendiente de corridas independientes.
- Se inspeccionó el workflow nuevo `.github/workflows/ejecutar-biografico-z90-entry-only.yml`: existe una ruta de ejecución aislada que exige una única adición de `casos/fabrica/entradas_solo/<case_id>/entrada.json`, ejecuta `motor/correr_estandar.py` y verifica RESULT, recibo, CEB y hashes antes de publicar artefactos de Actions. No se disparó.
- El árbol de la rama no contiene entradas bajo `entradas_solo/`; solo existen README y schema en `semillas_entrada/`. Por tanto, no hay input versionado que haya activado esa ruta en el estado inspeccionado.
- El README de fábrica mantiene F007 no apto: ocho sujetos, fuentes secundarias/fechas insuficientes y sin custodia independiente verificable. No se abrió `destinos_lote_F007.py`, custodia ni desenlaces; no se preparó ni ejecutó caso.
- Actions recientes: el último run visible en el endpoint de U7 fue auditoría automática sobre `main` (run 48966930781, SUCCESS, 12-dic 11:08Z). Es auditoría de Actions, no corrida U7. No se cuenta como caso ni incrementa n.
- PR #8 sigue OPEN/NOT MERGED; no se fusionó ni se tocó. La autoridad contractual actual es V7, por lo que no se usa el antiguo PR como prueba de corrida.

**HALLAZGO TÉCNICO PARA RESOLVER**
- El workflow entry-only se activa por push de un archivo bajo `entradas_solo/*/entrada.json`, pero el README y el esquema de preparación indican que esas entradas se excluyen de Git. El árbol remoto no contiene ninguna. Esta discrepancia deja el disparador sin evidencia de activación en el repositorio actual. No se cambió el workflow ni se forzó la inclusión de datos privados. Próximo paso técnico: definir una ruta explícita y segura para entregar una entrada autorizada al runner sin exponer datos sensibles y sin mezclar la custodia.

**PENDIENTE CON CAUSA**
- F007 no cumple fuentes primarias ni independencia; el custodio no entregó cohorte/destinos sellados por canal separado. No preparar ni ejecutar.
- No declarar n, precisión, top-1/top-3 ni calibración con registros históricos sin ranking y desenlace autorizado.

## Continuidad y cierre

- No se modificaron `data/*.json`, main de CAPCOT, motores canónicos, catálogo 244, pesos, FREEZE, C01–C20, custodia, secretos, permisos, ramas ni PRs.
- No se generaron medios, se publicaron contenidos, se enviaron mensajes externos ni se consumieron créditos.
- **Resultado material de este run:** radar del 12-dic ya existente y verificado; cruce de slot entre ramas confirmado; contrato U7 y nuevo workflow entry-only identificados; discrepancia de disparador/ignorancia Git documentada; ningún caso U7 válido nuevo.
- **Siguiente paso mínimo CAPCOT:** esperar fuente primaria/Crossref para candidato y mantener el slot del 12-dic cerrado.
- **Siguiente paso mínimo U7:** resolver el canal seguro de entrada al workflow y recibir cohorte nueva con fuente primaria y custodia independiente antes de cualquier corrida.
