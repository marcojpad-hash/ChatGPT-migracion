# Operación autónoma — 2026-12-06, run 14

## Punto de partida y ejecución previa
- El último registro transversal disponible fue `reportes/2026-12-06_OPERACION_AUTONOMA_RUN13.md`; su commit de registro es `af1d11221d2e69dd67a3d38e89f76b2c1b6b25ff`.
- Se consultó el historial de la automatización Operador Único: el último resultado publicado corresponde al run 13 y estaba completado; el run actual aparece `in_progress`. No se atribuyó al run actual el contenido del resultado anterior.
- La automatización Auditor CAPCOT tuvo su última ejecución completada el 5-dic (`9e034d9e-d7f0-8332-a8b1-872bc4f78c15`). No se duplicó esa ejecución ni se disparó otra.

## GitHub: cuentas, instalaciones y repositorios
- Conexión `marcosabines-hash`: 0 instalaciones y 0 repositorios visibles.
- Conexión `marcojpad-hash`: 1 instalación visible (selección `all`); 11 repositorios listados, sin paginación adicional observada.
- En alcance: `ChatGPT-migracion`, `capcot-capsulas-imaginantes`, `motor-u6-storage`.
- `DESCUBIERTO_ADICIONAL`, solo lectura: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`.
- **Discrepancia de privacidad:** el inventario actual muestra `motor-u6-storage` como público, mientras sus documentos de privacidad describen restricciones de visibilidad. No se escribieron datos operativos en U7 ni se cambiaron permisos. `orquestador-central` también aparece público; permanece en solo lectura.

## CAPCOT — feature y main
- Se releyeron los contratos vigentes de operación, plan maestro, receta, guía, flujo externo, QA narrativo y catálogo de estilos. `data/horarios.json` de main fue consultado en solo lectura: ventanas activas 06:30–07:30 y 16:30–18:00; 23:30 es el dato del día; las ventanas experimentales/retiradas no autorizan producción.
- Árbol recursivo actual de feature: 1,399 entradas; último storyboard de proyecto fechado 3-dic (`2026-12-03_bennu-fosfoesteres`). No existe brief ni proyecto del 6-dic en esa rama. La entrada heredada del 9-nov sigue anidada; no hay JSON plano de primer nivel, ni estados individuales en `cola/estado/`.
- Main HEAD observado: `7dc8f83564bade944cc3e93e2e383fcc8e3d97b1`. Feature HEAD observado en el árbol: `cf4deb9ac4f1813da976fbb1f5fb617f3c69707d`.
- La auditoría del 5-dic ya dejó registrados los 12 IDs históricos (2 PASS existentes, 10 FAIL), 18 proyectos posteriores al 20-nov (8 PASS existentes, 10 FAIL), y las clasificaciones de recepción/dispatch. No se repitió un PASS narrativo válido ni se reescribieron claims. El backlog anterior al 21-nov sigue sin auditoría estructural integral.
- El borrador Bennu permanece FAIL/43 y 147 palabras; no se reescribió ni promovió.
- Workflow `capcot-grok-dispatch.yml` inspeccionado: solo selecciona JSON planos de primer nivel; la entrada anidada del 9-nov no es seleccionable por ese selector. El marker `handoffs/grok_inbox` no prueba recepción. Para los proyectos sin estado individual, la clasificación es `RECEPCION_GROK_NO_CONFIRMADA`.
- Actions feature: último validador visible #46526348748, SUCCESS del 30-nov, sobre Kuroshio; no acredita los storyboards posteriores ni DOI de otros proyectos. PRs abiertos observados: #3 feature→main, #15 fix de coordenadas→feature, #14 y #13→main, además de dependabot y PRs auxiliares. Ninguno se trató como integrado.
- Google Trends México: la página oficial Trending Now abrió y mostró tendencias de las últimas 24 horas; las búsquedas dominantes son principalmente deportivas y actualidad general. No se interpretaron como evidencia científica ni como autorización de slot. No se ejecutó el RSS científico, el script del repositorio ni Crossref en runtime; no se afirma validación DOI. No se creó radar/storyboard del 6-dic porque no hay slot libre demostrable y main ya contiene producción/programación de esa fecha, según run 13.

## Motor U7 — rama activa y orden #465
- Se leyó `docs/CONTRATOS_OPERATIVOS_V7.md` en `alterno/cameo-pesos`. El archivo raíz `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` declara estar archivado y remite a ese contrato; no se usó como autoridad activa.
- Se leyeron tablero `DELEGACIONES.md`, FeedMe, inicio, sidecar, protocolo de ejecución, CEB, mapa de autoridad y reglas de avances. El tablero conserva #465 en PENDIENTE.
- Issue #465 continúa OPEN; última actualización visible 2026-12-03 02:05:06Z. Su último comentario operativo confirma el caso exploratorio `EXPLORATORIO_ANDREW_NG_20261202`, run #46821931594, con RESULT/RECIBO/CEB/manifiesto verificados; el propio acuse lo clasifica exploratorio, no F007 ni ciego certificado. No incrementa n independiente.
- Actions de la rama: #46821931594 y #46821708052 son los dos runs más recientes, ambos SUCCESS del 2-dic, ambos exploratorios; el segundo es repetición/corrección del mismo case_id. No se contaron como casos nuevos independientes.
- La ruta entry-only existe, pero el transporte sigue bloqueado: `entradas_solo/` está ignorado por Git y el workflow posterior no ofrece `workflow_dispatch`. No se forzaron archivos ignorados ni se subió una entrada operativa por API. No se preparó entrada, no se abrió custodia/destinos, no se ejecutó el runner y no aumentó n.
- PRs U7 abiertos observados: #8 guardián Z90, #11 supervisor, #9 errata y PRs de dependabot; no se fusionó ni modificó ninguno. La revisión vigente es U7, no el contrato histórico U6.
- No se modificaron `main`, motores canónicos, catálogo 244, pesos, candados, FREEZE, secretos, permisos, ramas ni evidencia congelada.

## Clasificación y siguiente punto
- **EJECUTADO:** lectura de continuidad/memoria, inventario de cuentas y repositorios, relectura de contratos, árboles feature, Actions, PRs, issue #465 y revisión de Google Trends oficial.
- **VERIFICADO:** 11 repositorios visibles; estado de rama/PRs; ausencia de paquete feature del 6-dic; selector plano; última validación CAPCOT del 30-nov; issue #465 abierto; dos Actions exploratorios del 2-dic; transporte entry-only bloqueado.
- **INFERENCIA:** no es seguro añadir cápsula CAPCOT para el 6-dic ni iniciar corrida U7 sin compuertas superadas.
- **PENDIENTE:** auditoría recursiva integral del backlog CAPCOT anterior al 21-nov y validador/DOI real; runtime autorizado para RSS/Trends/Crossref; mecanismo explícito y autorizado de transporte entry-only; cohorte con fuentes primarias y custodia independiente entregada.
- **Siguiente paso mínimo:** continuar la auditoría histórica desde el inventario recursivo ya consultado y, en U7, resolver el canal de transporte con una decisión/mecanismo documentado que preserve separación de funciones y privacidad. Hasta entonces, no crear entradas ni contar casos.
