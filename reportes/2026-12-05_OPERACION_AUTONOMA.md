# Operación autónoma — 2026-12-05 05:58 CDMX

## Resumen verificable

### GitHub: cuentas e inventario
- Se consultaron las dos conexiones GitHub visibles. `marcojpad-hash`: instalación 174841554 con selección `all`; inventario de 12 repositorios. `marcosabines-hash`: cero instalaciones y cero repositorios.
- Repositorios principales confirmados: `ChatGPT-migracion/main`, `capcot-capsulas-imaginantes/feature/capcot-video-discovery-continuity`, `motor-u6-storage/alterno/cameo-pesos` (main sigue solo consulta).
- Adicionales observados en el inventario: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`. No se escribieron.
- **Discrepancia de privacidad:** el inventario de GitHub devuelve `orquestador-central` como `public`; la continuidad anterior lo describía como privado. Se mantiene solo lectura y no se transmite información operativa sensible allí. No se cambiaron permisos.

### CAPCOT
- **EJECUTADO y VERIFICADO:** creado `docs/briefs/2026-12-05_RADAR_CAPCOT.md` en `feature/capcot-video-discovery-continuity`; commit `d72424a97c3f6f61432b94d757912cfc0a15f18`; lectura de vuelta blob `f2ac924014b57f8b29f8a8103bc65eae64bab12b`.
- El radar documenta tres artículos primarios publicados el 4-dic-2026: riesgo genómico de base editors (DOI 10.1038/s41467-026-79558-7), detección guiada de coronavirus/paramixovirus en colecciones de murciélagos (10.1038/s41467-026-78789-y) y plasticidad de nanofibras peptídicas (10.1038/s41565-026-02322-x). Las páginas de Nature muestran título, fecha y DOI; Crossref/resolvedor no quedó verificado porque la API no fue accesible desde la herramienta web (`Internal Error: URL is not accessible via this tool`).
- No se ejecutó `scripts/tendencias.py`: esta sesión no tiene runtime de repositorio. Por tanto, RSS científicos y Google Trends RSS México quedan sin consulta confirmada.
- Feature tiene borrador Bennu del 3-dic con QA narrativo FAIL (43/100, 147 palabras, flags de apertura/transiciones/límite/payoff). No se reescribió ni promovió. La ruta `cola/estado/2026-12-03_bennu-fosfoesteres.json` devolvió 404: recepción no confirmada.
- Feature contiene un único directorio en `cola/entrada/` además de `.gitkeep`; la rama tiene bloqueados/salidas históricas. No se completó auditoría recursiva de ambas profundidades ni de los 12 IDs históricos.
- **Conflicto de fecha:** main ya contiene `2026-12-05_animal-dian-fossey` y `2026-12-05_asch-conformidad`. No se asignó slot adicional, no se creó storyboard ni se promovió nada. Los proyectos de main se consultaron solo para evitar duplicación.

### Motor U7 (slug histórico motor-u6-storage)
- Se leyó el contrato único vigente `docs/CONTRATOS_OPERATIVOS_V7.md` en `alterno/cameo-pesos`. Declara Motor U7; el archivo raíz `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado y no es autoridad.
- El issue #465 permanece abierto y pendiente; su cuerpo aún llama al motor U6, mientras el contrato y `DELEGACIONES.md` de la rama activa identifican U7. Se conserva la orden como autorización histórica de investigación/ejecución condicionada, sin ignorar el contrato actual.
- Cambio relevante: la rama activa ya contiene `casos/fabrica/preparar_entrada_solo.py`, sus pruebas y `.github/workflows/ejecutar-biografico-z90-entry-only.yml`. El script escribe solo `entrada.json` y `entrada.sha256`; las pruebas cubren rechazo de fuentes secundarias, claves de destino, duplicados, traversal y ausencia de importación del módulo de destinos. El workflow exige una única entrada nueva y ejecuta runner estándar, con permisos `contents: read`, recibo/CEB/manifiestos y artifact.
- **No ejecutado:** no se preparó entrada porque F007 sigue sin ser cohorte independiente apta: las semillas visibles conservan ocho sujetos y referencias secundarias, y no hay entrega confirmada de custodia independiente. No se escribió en `entradas_solo/`, porque el push dispararía automáticamente el workflow. No se abrió `destinos_lote_F007.py`, ninguna carpeta de custodia ni desenlaces.
- Última auditoría Actions consultada: run `47510843790`, job `auditar`, completed/success. Es auditoría de Actions, no corrida del motor.
- PR #8 sigue abierto; PR #11 y #9 también aparecen abiertos. No se modificaron PRs, ramas, pesos, motores canónicos, catálogo, candados, main ni secretos. No se ejecutó ninguna corrida ni se incrementó n.

## Estado
- **EJECUTADO:** radar CAPCOT y lecturas de contratos, estados, ramas, Issues, inventarios y Actions.
- **VERIFICADO:** lectura de vuelta del radar; estado de inventario GitHub; dos proyectos CAPCOT del 5-dic en main; QA FAIL del borrador Bennu; contrato U7 y nueva ruta entry-only; issue #465 abierto; auditoría Actions exitosa.
- **INFERENCIA:** no es seguro asignar otro slot CAPCOT para el 5-dic mientras main tiene dos proyectos de esa fecha y no se han reconciliado los slots.
- **PENDIENTE:** runtime para RSS/Trends; Crossref; auditoría recursiva CAPCOT completa; recepción Grok; cohorte nueva con fuentes primarias y custodio independiente; ejecución U7 solo después de entrada válida y custodia.
