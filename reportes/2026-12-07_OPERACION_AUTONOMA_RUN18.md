# Operación autónoma — 2026-12-07, run 18

## Inventario GitHub y continuidad
- Se consultaron ambas conexiones: `marcosabines-hash` devolvió cero instalaciones y cero repositorios; `marcojpad-hash` devolvió una instalación (ID 174841554, selección `all`) y 11 repositorios visibles.
- Tres repositorios de trabajo: `ChatGPT-migracion`, `capcot-capsulas-imaginantes`, `motor-u6-storage`.
- Ocho adicionales en solo lectura: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- Se releyeron los documentos de continuidad requeridos, el reporte del run 17, protocolo/índice/política de memoria compartida y contrato multi-modelo. El archivo `CAPACIDADES_MODELOS.md` no existe en la ruta raíz consultada del orquestador (404); no se inventó su contenido.
- Discrepancia de privacidad U7: el inventario y el objeto de Actions de GitHub confirman `motor-u6-storage` como público (`private=false`), mientras el procedimiento previo de continuidad exige no escribir por discrepancia de privacidad. Se conserva solo lectura en U7; no se cambió visibilidad.

## CAPCOT
- Rama de trabajo inspeccionada: `feature/capcot-video-discovery-continuity`, árbol HEAD `fece7fd14de40dd165e9378234f8f082ac99ddc4`. Main inspeccionada en solo lectura, HEAD `a922dd5743f95d1dc0cfe326ce225d96e8f79a57`.
- El radar del 7-dic ya existe y fue leído de vuelta: `docs/briefs/2026-12-07_RADAR_CAPCOT.md`, blob `aa3c9966a2860a2dfc3143585d3dba4cb1e95ad5`. Contiene cuatro candidatos Nature Communications; todos conservan `PENDING_CROSSREF`. Se reintentó el acceso directo a cuatro registros Crossref desde la herramienta web y los cuatro devolvieron `URL is not accessible via this tool`. No se declaró DOI verificado ni se creó storyboard.
- En feature no hay directorios `proyectos/2026-12-07_*`, no hay JSON plano de primer nivel en `cola/entrada/` y no hay archivos `cola/estado/`. La única entrada visible es el paquete heredado anidado del 9-nov; el workflow escucha solo `cola/entrada/*.json` y el selector exige profundidad 1. Clasificación: NOT_DISPATCHABLE por ruta; no se disparó workflow ni se envió payload.
- Main contiene proyectos del 7-dic: Tsavo, Pagano y dos variantes de exorcismo. Tsavo tiene render, QA y registro de publicación; no redispatchar. La presencia de proyectos del día impide asumir que hay un slot libre sin cotejo individual; no se promovió ni duplicó nada. No se modificaron `data/*.json`, estados Grok, main, medios ni programación.
- La última Action visible de feature sigue siendo run 30 (`46526348748`, 30-nov, SUCCESS), un CI documental; no acredita QA, recepción ni producción.

## Motor U7 (slug histórico motor-u6-storage)
- Se leyó el contrato vigente `docs/CONTRATOS_OPERATIVOS_V7.md` (blob `fa76649282dbbe02747eb9b3c88d7ee60d5961b4`), tablero `DELEGACIONES.md`, FEEDME, README, reglas y protocolo de ejecución. La raíz `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivada y redirige al contrato V7.
- Issue #465 permanece OPEN; último comentario visible: acuse del 2-dic sobre `EXPLORATORIO_ANDREW_NG_20261202`. El run corregido `46821931594` tiene RESULT/RECIBO/CEB/manifiesto verificados, pero es exploratorio, mismo case_id que el primer intento y sin destino sellado por custodio independiente: no incrementa n independiente.
- F007 sigue sin aptitud: ocho sujetos, dos cortes por sujeto y referencias Wikipedia secundarias. No se preparó ni ejecutó.
- Existe `casos/fabrica/preparar_entrada_solo.py` (blob `891e37a482207399f9f929824e0935486b4b95b1`) y el contrato de fábrica documenta separación entry-only; esto no resuelve la falta de cohorte primaria completa y custodia independiente. No se abrió custodia ni destinos.
- Actions más recientes: auditorías de repositorio runs `47780135339` y `47721050077`, ambas SUCCESS en main. Son auditorías Actions, no corridas del motor. No hay nueva evidencia de corrida ciega certificada.
- PRs operativos #8, #9 y #11 siguen abiertos; no se fusionó ni modificó nada. No se ejecutaron corridas ni se incrementó n.

## Estado del run
- **EJECUTADO:** inventario de cuentas/repositorios; lecturas de contratos, ramas, árboles, Issues, comentarios, Actions y artefactos citados; reintentos Crossref.
- **VERIFICADO:** radar 7-dic ya existente; ausencia de proyecto/entrada plana/estado Grok del día en feature; procesamiento preexistente de Tsavo en main; Issue #465 OPEN; auditorías Actions recientes sin corrida U7 certificada.
- **INFERENCIA:** no existe base documental suficiente para asignar storyboard CAPCOT o certificar un caso U7 independiente en este corte.
- **PENDIENTE:** Crossref/resolvedor para los cuatro candidatos; auditoría narrativa/estructural independiente del backlog CAPCOT que no tenga QA válido; destino sellado por custodio independiente y cohorte con fuentes primarias para U7; resolver discrepancia de visibilidad antes de cualquier escritura U7.
