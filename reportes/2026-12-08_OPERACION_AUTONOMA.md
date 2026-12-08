# Operación transversal — 2026-12-08

## Alcance y método
Lectura de GitHub en las ramas declaradas, memoria compartida y contratos adicionales obligatorios. No se dispararon workflows, no se enviaron payloads, no se publicaron contenidos, no se modificaron ramas adicionales ni se tocaron secretos, permisos o archivos canónicos.

## Cuentas e instalaciones GitHub
- Cuenta conectada `marcosabines-hash`: 0 repositorios y 0 instalaciones devueltos.
- Cuenta conectada `marcojpad-hash`: una instalación (ID 174841554, selección `all`) y 11 repositorios visibles: `motor-u6-storage`, `capcot-capsulas-imaginantes`, `ChatGPT-migracion`, `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- Los tres repositorios principales se mantienen en alcance. Los otros ocho se clasifican `DESCUBIERTO_ADICIONAL`; solo lectura. `memoria-compartida`, `orquestador-central` y `agente-cero-costo` se consultaron por ser dependencias expresas del protocolo.
- La instalación devuelve selección `all`, pero el repositorio `motor-u6-storage` aparece público, mientras la documentación de continuidad lo describe como privado. Discrepancia de visibilidad vigente; no se escribieron datos operativos en U6.

## CAPCOT — rama feature/capcot-video-discovery-continuity
### Observado
- Último commit devuelto para el repositorio: `1b8bf55cc1964bf8179b3ff81cbefc6a8e83f4b3` (`Orquestador: reporte diario`, 2026-12-08 02:49 UTC). La búsqueda de commits no garantiza por sí sola que pertenezca a la rama feature.
- El último control de cola recuperado, `docs/briefs/2026-12-07_CONTROL_COLA.md` (blob `4b598d4ff2516a16f6a104d5b47b149b0302e88a`), auditó commit `d30814995de642e3b6100d19d968115264a3d690`: reporta 88 storyboards en proyectos, sin paquete con fecha 7-dic en la rama feature, sin JSON plano en cola y un paquete anidado 9-nov que no coincide con trigger/selector. Reporta ausencia de estados individuales Grok y recepción no confirmada.
- Ese mismo control identifica actividad del 7-dic en `main`, incluido `2026-12-07_diamantes-cuanticos`, como actividad de otra rama y no como recepción de Grok ni como trabajo del auditor feature.
- El historial de commits devuelve `a07708b96a52e67adeb3e20cb72d8abc1c828e7f` y `2ba0b65cfde14067114889324f8769b5fed82f30` para el paquete diamantes-cuánticos del 7-dic; no se pudo recuperar con las rutas planas probadas el storyboard/estado/QA desde la API de contenidos (404). No inferir ruta ni estado a partir del mensaje de commit.
- El archivo `docs/briefs/2026-12-08_RADAR_CAPCOT.md` no existe en la rama consultada (404). Tampoco se obtuvo un control de cola del 8-dic en las rutas probadas.
- Contratos leídos: README, Plan Maestro, Receta, Guía externa, Flujo Externo, contrato Grok, QA narrativo en frío y `scripts/tendencias.py`. La regla vigente exige auditor separado, lectura solo de narración, PASS con siete checks y score >=85, validación estructural y verificación DOI independiente antes de promover.
### Ejecutado / verificado
- Se comprobó la existencia del último control de cola del 7-dic y se releyó su contenido desde GitHub.
- No se creó radar ni storyboard: no quedó demostrado un slot libre de 8-dic en la rama activa y faltan inventario/rotación actuales verificables. No se inventó tema, slot ni recepción.
### Pendiente concreto
- Recuperar el árbol completo vigente de feature y main, el inventario de proyectos/entrada/bloqueados/salidas y los estados individuales; la API de archivos consultada no expuso un listado de árbol. Después, auditar producción previa y conflictos de slot antes de cualquier promoción.

## Motor — autoridad actual U7 en alterno/cameo-pesos
### Observado
- En `main`, el commit más reciente devuelto es `a445ad7c14fb59ec0da1f6ba92b06b21d8c5f369` (`audit: snapshot de corridas Actions`, 2026-12-08 08:13 UTC). Se leyó main solo como consulta.
- `alterno/cameo-pesos/CONTRATO_OPERATIVO_RAMA_VIGENTE.md` es un documento archivado y prohíbe usarlo como autoridad. La autoridad vigente indicada por ese archivo es `docs/CONTRATOS_OPERATIVOS_V7.md` (blob `fa76649282dbbe02747eb9b3c88d7ee60d5961b4`); el proyecto operativo se denomina Motor U7 y conserva el slug U6 por compatibilidad.
- `DELEGACIONES.md` en la rama activa es el tablero de U7. Se leyó `casos/fabrica/README.md`: existe la ruta entry-only `preparar_entrada_solo.py`, pero la misma documentación prohíbe usar F007 actual y declara que no existe proceso custodial independiente verificable. La ruta `fabrica.py correr` abre desenlaces y queda reservada al custodio.
- El issue bus #465 fue leído en solo lectura. Su último update visible es 2026-12-03. El issue [BUS] hecho #1663 del 2-dic informa una corrida exploratoria Andrew Ng, run Actions `46821931594` COMPLETED, con RESULT/RECIBO/CEB/manifiesto comprobados, pero sin destino/desenlace sellado: ensayo exploratorio, no caso ciego certificado; F007 independientes certificables = 0; n independiente no cambia. También informa discrepancia de privacidad que impidió actualizar DELEGACIONES.
- La gate Z90 vigente documenta cálculo desde nacimiento/muerte, cortes acumulativos, primero en nacimiento y último exactamente en Z90. Esto reemplaza la descripción antigua de gate incompleta del addendum inicial.
- `avances/REGLAS.md` exige archivo de avance por cambio y pruebas reales; no se hicieron cambios de código en este run.
### Ejecutado / verificado
- Se leyeron el contrato U7, tablero, plan de lote, README de fábrica, gate Z90, protocolo de ejecución, CEB, reglas de avances, feedme y sidecar.
- Se verificó que no hay base para afirmar una corrida ciega independiente nueva ni incremento de n. No se ejecutó `preparar-z`, `preparar_entrada_solo.py` ni `correr`; faltan cohorte nueva apta y entrega sellada independiente.
- No se abrió ninguna custodia ni destino; no se tocaron Engine V5, catálogo 244, pesos, FREEZE ni resultados congelados.
### Pendiente concreto
- Obtener lote nuevo con sujetos y fuentes primarias aptas, Z congelado antes de H1/H2 y custodio independiente con destino sellado; luego validar la separación real del runner/recibo antes de contar casos. La meta diaria no justifica rellenar con exploratorios o reejecuciones.

## Continuidad y privacidad
- Se leyeron el protocolo, índice y política de privacidad de `memoria-compartida`, así como el contrato multi-modelo y capacidades en `orquestador-central`, ambos solo lectura.
- Migración no está completa: el checklist aún conserva pendientes de handoff real entre modelos/sesiones y reconexiones de servicios. El acceso GitHub de esta sesión sí quedó verificado en la cuenta marcojpad-hash.
- No se actualizaron archivos de estado del proyecto porque la evidencia disponible no permite cerrar inventario ni custodia; este documento es la bitácora de este corte, no una declaración de cierre global.

## Clasificación final
- **EJECUTADO:** consultas de cuentas/repositorios, lectura de contratos y controles citados, inspección de commits/issues, verificación de errores 404 en rutas consultadas.
- **VERIFICADO:** resultados de lectura de vuelta de los archivos citados; estado exploratorio #1663 no certificable como corrida independiente.
- **INFERENCIA:** la actividad reciente de CAPCOT parece concentrarse en main mientras la rama feature está retrasada; se requiere comparación de refs antes de afirmar divergencia cuantitativa.
- **PENDIENTE:** inventario completo CAPCOT de ambas ramas y lote U7 nuevo con custodia independiente.
