# Operación autónoma — 2026-12-09, run 11

## Alcance y método
Consulta de las dos conexiones GitHub instaladas y lectura de fuentes de continuidad, memoria compartida, contratos vigentes, inventarios, ramas, issues y Actions. No se dispararon workflows, no se enviaron webhooks, no se consultaron secretos y no se modificaron datos operativos.

## GitHub: cuentas e inventario observado
- Conexión `GitHub` / cuenta `marcosabines-hash`: `list_installed_accounts`, `list_installations` y `list_repositories` devolvieron listas vacías.
- Conexión `marcojpad-hash`: una instalación de usuario, selección de repositorios `all`; inventario visible devuelto: `motor-u6-storage`, `capcot-capsulas-imaginantes`, `ChatGPT-migracion`, `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- Clasificación: los tres repositorios del mandato son principales; `agente-cero-costo`, `memoria-compartida` y `orquestador-central` son adicionales ya referenciados por los contratos; `red-teaming-safety-u6`, `baterias-tokens`, `baterias-memoria`, `microserie-heredera-sadtalker` y `microserie-heredera-voces` quedan DESCUBIERTO_ADICIONAL. No se modificó ningún repositorio adicional.
- El listado fue la primera página con page_size 100 y devolvió 11 repositorios. No se afirma inexistencia de otros repositorios fuera de esa visibilidad.

## CAPCOT — rama feature/capcot-video-discovery-continuity
- HEAD observado: `ef870e66b1ef095c7665c9eb0aacf0eca8f49f90`; commits recientes del 9-dic actualizan control de cola, radar y auditoría de proyectos/preprocesamiento ya existente en main.
- Se releyeron `docs/briefs/2026-12-09_CONTROL_COLA.md` y `docs/briefs/2026-12-09_RADAR_CAPCOT.md`. El propio control documenta: 99 storyboards en proyectos, cero JSON planos en cola/entrada, un paquete heredado anidado no dispatchable, cero estados Grok, 168 rutas/elementos en bloqueados y 560 en salidas. Para los 99 proyectos, recepción no confirmada por ausencia de estado individual.
- El control documenta los 12 IDs del 5–7 nov: 2 PASS narrativos y 10 FAIL; ninguno supera todas las compuertas de handoff. Los cuatro storyboards más recientes auditados (1–3 dic) incluyen un PASS ya existente y tres FAIL; no se repitió QA.
- El slot del 9-dic no se pudo reconciliar: main tiene un storyboard del día sin fecha_objetivo/slot_local. No se creó storyboard ni se reservó slot.
- Radar: cuatro candidatos recientes; Crossref/resolvedor permanece PENDING por error literal documentado `URL is not accessible via this tool`; no se ejecutó el RSS en runtime. No se redactó ni promovió nuevo paquete.
- Workflow leído: `.github/workflows/capcot-grok-dispatch.yml`; solo detecta JSON plano de primer nivel en `cola/entrada/*.json`. No se disparó.
- Verificación externa de Actions: el último run visible de CAPCOT en la consulta fue CodeQL de PR, SUCCESS; no constituye dispatch ni recepción de Grok.
- Sin cambios en CAPCOT durante este run.

## Motor U7 — autoridad y ejecución
- `motor-u6-storage/main` consultado como referencia; la rama de trabajo existe y se mantiene `alterno/cameo-pesos`. El archivo raíz `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` de esa rama se declara archivado; la autoridad vigente enlazada es `docs/CONTRATOS_OPERATIVOS_V7.md`, leída en la rama activa.
- Corrección de estado frente al addendum histórico: `motor/calibracion/gate_z90.py` en la rama activa ya implementa cálculo de Z90 desde nacimiento/muerte y validación estructural R8; no se debe seguir repitiendo como hecho actual que esa gate carece de cálculo. El contrato describe su cableado en `run()` cuando el caso declara gate Z o z_trabajo+modo_z.
- Existe workflow `.github/workflows/ejecutar-biografico-z90-entry-only.yml`: acepta una sola entrada nueva bajo `casos/fabrica/entradas_solo/<case_id>/entrada.json`, ejecuta `motor/correr_estandar.py` y verifica input, resultado, recibo, ledger CEB y hashes. La consulta del árbol no mostró entradas en esa ruta. El workflow no fue disparado.
- La última corrida real visible en la rama es `EXPLORATORIO_ANDREW_NG_20261202`, run #46821931594 SUCCESS, artefacto #15575174088 existente. El informe del caso confirma una corrida COMPLETED y 8,808 simulaciones Monte Carlo, pero también declara explícitamente que es exploratoria, pública/no ciega, no F007 y no incrementa n independiente. La corrida previa #46821708052 es la misma case_id y está supersedida; no se cuenta como segunda corrida.
- Revalidación de Benjamin Franklin del 2-dic: sigue PENDING_SOURCE; no hubo preparación ni ejecución.
- Actions consultadas en la rama activa: los dos runs exploratorios del 2-dic SUCCESS; no hay ejecución nueva posterior visible en la respuesta de Actions. No se cuenta simulación Monte Carlo como caso independiente.
- El tablero `DELEGACIONES.md` sigue mostrando la orden permanente como PENDIENTE; issue #465 se consultó en solo lectura. No se ejecutó ni se aumentó n: no se encontró cohorte nueva sellada de custodio independiente ni entrada nueva entry-only. No se abrió custodia ni `destinos_lote_F007.py`.
- La herramienta de búsqueda de issues de U6 no devolvió issues abiertos en ese repositorio. Esto no sustituye la lectura de PRs ni del bus adicional.

## Estado y siguiente paso mínimo
- EJECUTADO/VERIFICADO: inventario GitHub, ramas, lecturas de contratos y registros anteriores, revisión de la auditoría CAPCOT del 9-dic, lectura de workflow entry-only y revisión de artefacto/runs U7 existentes.
- PENDIENTE CAPCOT: ejecutar RSS en runtime autorizado; resolver DOI por Crossref/resolvedor; aclarar el slot del storyboard en main con su propietario; no crear paquete hasta superar rotación/slot/fuentes.
- PENDIENTE U7: incorporar una cohorte genuinamente nueva, fuentes primarias pre-Z, Z congelado y recibo de custodia independiente; preparar exclusivamente la entrada aislada autorizada y comprobar que el workflow puede ejecutarse con la separación de funciones exigida. No reutilizar Andrew Ng como n nuevo.
- No se modificaron main de U6, Engine V5, catálogo 244, pesos, candados, data CAPCOT, cola, estados Grok, secretos, permisos, workflows ni medios.
