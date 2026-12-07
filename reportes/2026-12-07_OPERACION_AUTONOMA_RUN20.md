# Operación autónoma — 2026-12-07, run 20

## Punto de partida y no duplicación
- El último resultado terminal de esta automatización fue el run 19, completado 2026-12-07 16:00:15Z. El run 20 aparece `in_progress` desde 18:04:16Z; no se atribuyó el contenido del run 19 al actual.
- Se consultaron ambas conexiones GitHub: `marcosabines-hash` devolvió 0 repositorios y 0 instalaciones; `marcojpad-hash` devolvió 11 repositorios y una instalación (ID 174841554, selección all). Los repositorios adicionales permanecen solo lectura: orquestador-central, red-teaming-safety-u6, agente-cero-costo, baterias-tokens, baterias-memoria, memoria-compartida, microserie-heredera-sadtalker y microserie-heredera-voces.
- Se releen las fuentes de continuidad del run anterior y se consulta el bus #465 en solo lectura.

## CAPCOT
- Releídos README, Plan Maestro, Receta, Guía externa, Flujo Externo, contrato unificado, contrato de estado Grok, QA narrativo en frío, AGENTS, workflow de dispatch y scripts/tendencias.py en `feature/capcot-video-discovery-continuity`.
- Confirmación de workflow: el push escucha únicamente `cola/entrada/*.json` a profundidad 1. No se disparó workflow ni se envió payload.
- El contrato vigente confirma staging en `proyectos/<id>/storyboard.json`, QA narrativo separado, y Crossref/DOI como compuerta independiente. El investigador no crea narrative_qa ni escribe en cola.
- Issues abiertos observados: #16 (pendientes de Imaginantes del 25-nov) y #11 (auditoría narrativa de cuásares); no se actuó sobre ellos porque requieren entrega/acción de otro actor o revisión separada.
- Se intentó leer `docs/briefs/2026-12-07_CONTROL_COLA.md` en la rama feature; GitHub devolvió 404. No se trató como prueba de que no exista un control equivalente en main ni se creó un duplicado.
- No se promovió ni redactó paquete nuevo: el run 19 ya documentó producción/programación en main para Tsavo y tres proyectos del mismo día, y aún falta reconciliación completa main/feature y auditoría del backlog histórico. Se preserva la decisión de no duplicar.
- No se ejecutó `scripts/tendencias.py`: el conector GitHub permite leer el script, no ejecutar Python remoto ni recuperar directamente sus RSS. No se inventan errores RSS ni candidatos.

## Motor U7 — inspección vigente
- Leído `FEEDME_ACTUALIZADO.md`, `INICIO_SESION_CHATGPT.md`, `LLM_STARTUP_SIDECAR.md`, `PROTOCOLO_EJECUCION_Y_LECTURA_LLM.md`, CEB, mapa de autoridad y reglas de avances en main.
- La ruta archivada `alterno/cameo-pesos/CONTRATO_OPERATIVO_RAMA_VIGENTE.md` redirige expresamente a `docs/CONTRATOS_OPERATIVOS_V7.md`; se leyó el contrato V7 en la rama de trabajo. No se usó el archivo archivado como autoridad.
- Leídos `DELEGACIONES.md`, issue #465 (solo lectura), plan de lote independiente, semillas F007, fábrica y runner estándar.
- F007 sigue sin ser cohorte independiente: 8 sujetos, dos cortes cada uno y fuentes declaradas como Wikipedia/secundarias; el propio archivo etiqueta el lote como histórico. No se abrió ningún archivo de destinos ni custodia.
- `correr_estandar.py` contiene la función `_guardian_z90`; `gate_z90.py` identifica implementación `Z90_BIRTH_DEATH_WINDOWS_V2_20261123`. PR #8 sigue OPEN y sin merge según consulta del issue. La presencia de código/PR no acredita que el runner de la rama activa haya superado la suite actual ni autoriza una corrida.
- No se invocó `fabrica.py preparar-z`, `fabrica.py correr` ni el runner: no hay cohorte nueva con fuentes primarias y custodia independiente entregada. No se incrementó n ni se declararon corridas.
- Error de lectura registrado: `motor-u6-storage/memoria-compartida/PROTOCOLO_MEMORIA_COMPARTIDA_OBLIGATORIA.md` devolvió 404; se leyó la fuente correcta en el repositorio separado `memoria-compartida`, junto con INDICE y política de privacidad.

## Estado
- **EJECUTADO:** consultas de cuentas/instalaciones, lectura de contratos y fuentes operativas, inspección del Issue #465, F007, fábrica, runner, gate Z90 y PR #8; revisión de issues abiertos CAPCOT.
- **VERIFICADO:** los hashes/blob SHAs devueltos por GitHub para los archivos consultados; ausencia de repositorio visible en la segunda cuenta; F007 no cumple independencia documental; ruta archivada del contrato U7 redirige a V7.
- **INFERENCIA:** no hay base segura en esta sesión para promover CAPCOT ni para declarar una nueva corrida U7.
- **PENDIENTE:** auditoría completa de los 12 IDs del 5–7 nov y backlog CAPCOT; cotejo de cada slot de feature contra main/salidas/publicaciones/estados Grok; ejecución real del validador/DOI cuando haya runtime compatible; cohorte U7 nueva con fuentes primarias, separación entry-only y custodio independiente.

No se modificaron datos CAPCOT, main de U7, motores canónicos, catálogo 244, custodia, secretos, permisos, publicaciones ni workflows.
