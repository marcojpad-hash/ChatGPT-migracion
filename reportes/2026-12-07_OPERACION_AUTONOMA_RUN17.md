# Operación autónoma — 2026-12-07, run 17

## Inventario y continuidad
- Se consultaron las dos conexiones GitHub. `marcosabines-hash`: cero instalaciones y cero repositorios. `marcojpad-hash`: una instalación (ID 174841554, selección all) y 11 entradas de repositorio devueltas; el conector no expuso `full_name` en los objetos normalizados de esta respuesta. El inventario nominal anterior está en run16: tres repositorios en alcance y ocho adicionales en solo lectura.
- Se leyeron los siete documentos de continuidad requeridos y el run16. Se leyó además el protocolo y la política de memoria compartida, su índice, y el contrato multi-modelo/capacidades en el orquestador adicional (solo lectura).
- Se mantiene la discrepancia: `motor-u6-storage` aparece público en el inventario/documentación de continuidad, aunque su política operativa previa lo trata como privado. No se escribió en ese repositorio ni se alteraron permisos.

## CAPCOT
- Se releyeron contrato operativo unificado, Plan Maestro, Receta, Guía, Flujo Externo, QA narrativo en frío, `scripts/tendencias.py`, horarios y rotación.
- Se intentaron las diez URL RSS científicas del script y Google Trends RSS México. Cada una devolvió literalmente `URL is not accessible via this tool`. Esto solo demuestra inaccesibilidad desde esta herramienta, no caída del origen.
- **EJECUTADO y VERIFICADO:** creado `docs/briefs/2026-12-07_RADAR_CAPCOT.md` en `feature/capcot-video-discovery-continuity`; commit `fece7fd14de40dd165e9378234f8f082ac99ddc4`; lectura de vuelta blob `aa3c9966a2860a2dfc3143585d3dba4cb1e95ad5`. Contiene cuatro estudios primarios de Nature Communications publicados 6-dic: receptor de sabor alcalino en Drosophila, atlas espacial de amígdalas con mononucleosis, hidrogel de clara de huevo como bomba de protones y película flexible MOF para detección de amoníaco.
- Los DOI están mostrados en las páginas editoriales. Las consultas directas a `api.crossref.org/works/<doi>` y al resolvedor no fueron accesibles (`URL is not accessible via this tool`); quedaron `PENDING_CROSSREF`. Por tanto no se creó storyboard ni se asignó slot.
- Se verificaron artefactos en main para 7-dic: Tsavo tiene render registrado de 89.17 s y publicación programada 12:00 CDMX; existen otros proyectos/paquetes con programación o propuesta para esa fecha. Para cuatro IDs de proyectos del día, `cola/estado/<id>.json` devolvió 404 tanto en main como en feature: `RECEPCION_GROK_NO_CONFIRMADA`. No se infirió recepción ni se redispatchó.
- `data/*.json` no se modificaron. No se creó `narrative_qa`, cola, estado Grok ni medios; no se consumieron créditos. La auditoría completa del backlog y los 12 IDs del lote 5–7 nov no quedó cerrada en este run.

## Motor U7 (slug histórico U6)
- Se leyó el contrato vigente `docs/CONTRATOS_OPERATIVOS_V7.md` en `alterno/cameo-pesos`; confirma que el documento raíz `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado y que el contrato V7 es la autoridad vigente. Se leyó `DELEGACIONES.md`, FEEDME, inicio, sidecar, protocolo, CEB, mapa de autoridad y reglas de avances.
- Issue #465 sigue OPEN y actualizado 2026-12-03. El acuse del 2-dic verifica una ejecución exploratoria de Andrew Ng, pero es una sola identidad/caso y no cuenta como cohorte ciega independiente. Los comentarios más recientes muestran dossiers parciales; no hay entrega verificable de custodia independiente ni caso F007 certificable nuevo.
- Se inspeccionó estáticamente `casos/fabrica/preparar_entrada_solo.py`: salida declarada limitada a entrada y hash; no se ejecutó. La gate Z90 en la rama activa declara e implementa cálculo desde nacimiento/muerte, cortes crecientes y último corte en Z90. Esto actualiza el diagnóstico histórico de gate incompleta; no demuestra una cohorte elegible ni custodia.
- No se preparó entrada, no se abrió custodia ni destinos, no se ejecutó runner, no se reejecutó C01–C20 y no se incrementó n independiente. Bloqueo material: falta destino sellado/entrega de custodio independiente para un sujeto elegible con fuentes primarias completas por corte.
- No se escribió en U7 por la discrepancia de visibilidad pública. No se tocaron main, canónicos, catálogo 244, pesos, FREEZE, PRs, secretos, permisos ni workflows.

## Estado
- **EJECUTADO:** lecturas y búsquedas documentales; intentos de acceso RSS/Trends/Crossref; radar CAPCOT creado.
- **VERIFICADO:** radar leído de vuelta; errores exactos de acceso; 4 estados Grok 404 en ambas ramas; Issue #465 OPEN; contrato V7 y preparador entry-only presentes.
- **INFERENCIA:** no hay base para promover storyboard ni certificar nuevas corridas independientes.
- **PENDIENTE:** Crossref/resolvedor; deduplicación exhaustiva y auditoría backlog CAPCOT (incluidos 12 IDs); completar fuente primaria y custodia independiente U7; resolver discrepancia de privacidad antes de nuevas escrituras U7.

## Auditoría de handoff CAPCOT
- Workflow `.github/workflows/capcot-grok-dispatch.yml` leído completo (blob `47bbd228cfce5a1d402dc952e283e8d0f8e37030`). El push escucha solo `cola/entrada/*.json`; el selector de cambios exige exactamente un JSON plano de primer nivel. El workflow escribe un marker `pending` en `handoffs/grok_inbox/`; ese marker no es recepción Grok ni sustituye `cola/estado/<id>.json`. El webhook es opcional y exige ambos secretos, pero no se inspeccionaron valores.
- Se leyeron el contrato de estado Grok, el validador estructural, la plantilla, catálogo de estilos, rotación, cama sonora y manifiesto SFX. No se disparó workflow ni se envió payload.
