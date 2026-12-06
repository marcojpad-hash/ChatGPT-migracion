# Operación autónoma — 2026-12-06, run 13

## Inventario y autoridad

- Se consultaron ambas conexiones GitHub: `marcosabines-hash` devolvió 0 repositorios y 0 instalaciones; `marcojpad-hash` devolvió 11 repositorios y 1 instalación (ID 174841554, selección all). Tres repositorios están en alcance; ocho quedan como `DESCUBIERTO_ADICIONAL`: `orquestador-central`, `red-teaming-safety-u6`, `agente-cero-costo`, `baterias-tokens`, `baterias-memoria`, `memoria-compartida`, `microserie-heredera-sadtalker`, `microserie-heredera-voces`. No se escribió en adicionales.
- Se leyeron los gates de memoria compartida, privacidad y el contrato multi-modelo en modo lectura; `CAPACIDADES_MODELOS.md` en orquestador-central devolvió 404 en la ruta raíz solicitada, por lo que no se atribuye su contenido.
- Últimos commits observados: migración `6bf8e0f` (run 12), CAPCOT feature `cf4deb9` (auditoría 5-dic), Motor U7 alterno `de59d03` (bloqueo transporte entry-only).

## CAPCOT

- Inventario recursivo de feature confirmado: no hay proyecto ni radar del 6-dic; el último storyboard nuevo es `proyectos/2026-12-03_bennu-fosfoesteres/storyboard.json`. La entrada heredada del 9-nov sigue anidada en `cola/entrada/`; el selector de dispatch acepta solo JSON planos de primer nivel. No se disparó workflow ni se envió payload.
- En main se verificaron dos proyectos con fecha de carpeta 6-dic. `2026-12-06_animal-koko` tiene producción existente y `render.log` declara MP4 de 87.10 s; el registro de YouTube da ID `WEh9gyURv0I` y `publishedAt=2026-11-29T00:23:18Z` (no se confundió con publicación del 6-dic). `2026-12-06_genovese-espectador` tiene `programacion.json` con privacidad private y `publishAt=2026-12-07T00:00:00Z`, equivalente a 6-dic 18:00 CDMX. Ambos son procesamiento/publicación preexistente; no redispatchar ni cancelar.
- Se releyó `data/horarios.json`, `data/temas_del_dia.json`, `data/publicaciones.json` y `data/rotacion.json` en main, sin modificarlos. No se asignó slot ni se creó storyboard: no hay slot libre respaldado en feature y ya existe programación del día en main.
- Estado de Actions: el workflow de validación CAPCOT más reciente listado en feature es run `46526348748`, completed/success, 30-nov, sobre Kuroshio; no acredita la auditoría del backlog ni DOI para otros proyectos. No se ejecutó `scripts/tendencias.py`; el conector GitHub no ofrece runtime del repo. No se afirma RSS, Google Trends ni Crossref ejecutados.
- Los estados individuales Grok de los proyectos del día no se crearon ni editaron. La recepción solo se considera confirmada por el estado Grok individual; sin lectura válida permanece `RECEPCION_GROK_NO_CONFIRMADA`.
- La auditoría completa del backlog y de los 12 IDs históricos no se repitió: el último control de feature consultado es `docs/briefs/2026-12-05_CONTROL_COLA.md`, que declara expresamente que no es auditoría estructural completa. No se registró QA nuevo ni PASS.

## Motor U7 (slug histórico motor-u6-storage)

- Se leyó el contrato vigente `docs/CONTRATOS_OPERATIVOS_V7.md` en `alterno/cameo-pesos`. El archivo raíz `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está marcado ARCHIVADO y no se usó como autoridad. `DELEGACIONES.md` conserva #465 como PENDIENTE.
- La ruta `casos/fabrica/preparar_entrada_solo.py` existe; su código prepara solo `entrada.json` y `entrada.sha256`, con pruebas para rechazar fuentes secundarias, campos de destino, IDs duplicados y traversal. No se ejecutó ni se generó una entrada real.
- El commit más reciente `de59d03` documenta el bloqueo de transporte: `entradas_solo/` está excluido por `.gitignore`, mientras `.github/workflows/ejecutar-biografico-z90-entry-only.yml` se activa solo por push y no tiene `workflow_dispatch`. Forzar archivos ignorados o subir entradas operativas por API no es una alternativa autorizada/segura. No se modificaron workflow, ignore, permisos ni visibilidad.
- Actions de U7: los dos runs más recientes listados en `alterno/cameo-pesos` son `46821931594` y `46821708052`, completed/success, 2-dic, con nombre de ejecución exploratoria. No se cuentan como cohorte ciega nueva F007+ ni como cumplimiento diario #465 sin case_id independiente, fuente primaria, custodia y recibos.
- Issue #465 permanece abierto; su última actualización visible es 2026-12-03 02:05:06Z. No se abrió destinos ni custodia, no se ejecutó el runner, no se reejecutaron C01–C20 y no se incrementó n.

## Clasificación

- **EJECUTADO:** inventario GitHub, lecturas de contratos y memoria, árboles recursivos, archivos de programación/publicación CAPCOT, workflows/Actions, tablero DELEGACIONES e issue #465.
- **VERIFICADO:** 11 repositorios visibles; dos paquetes CAPCOT del 6-dic con producción/publicación o programación preexistente; ausencia de proyecto 6-dic en feature; selector de cola plano; último CI CAPCOT 30-nov; U7 entry-only presente pero transporte bloqueado; últimos Actions U7 exploratorios del 2-dic; #465 abierto.
- **INFERENCIA:** no es seguro crear un paquete CAPCOT adicional para el 6-dic sin una asignación de slot demostrablemente libre en la rama autorizada.
- **PENDIENTE:** auditoría integral de backlog CAPCOT y lote histórico; ejecución RSS/Trends/Crossref desde runtime; mecanismo autorizado de transporte entry-only que preserve separación y privacidad; custodia independiente y cohorte primaria apta para #465.
- **Errores exactos:** `CAPACIDADES_MODELOS.md` en la ruta raíz de orquestador-central devolvió `NOT_FOUND: ... 404`; no se sustituyó por una suposición. Lecturas de storyboard/brief del 6-dic en feature también devolvieron `NOT_FOUND: ... 404`; el árbol recursivo confirmó que no están en esa rama.

## Continuidad

Siguiente paso mínimo: mantener CAPCOT en auditoría de backlog sin promoción y resolver el canal seguro de transporte de entradas U7 mediante un mecanismo documentado y autorizado; hasta entonces no preparar ni ejecutar casos empíricos nuevos.
