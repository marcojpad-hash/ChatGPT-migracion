# Operación autónoma — 2026-12-07, run 22

## Alcance y no duplicación
- Consultadas las dos conexiones GitHub: `marcosabines-hash` devolvió 0 instalaciones y 0 repositorios; `marcojpad-hash` devolvió 1 cuenta/instalación y 11 repositorios visibles. Se mantienen los tres repositorios principales. `orquestador-central`, `memoria-compartida`, `agente-cero-costo`, `red-teaming-safety-u6`, `baterias-tokens`, `baterias-memoria` y los dos repositorios microserie son DESCUBIERTO_ADICIONAL; solo lectura.
- Leídos protocolo, índice y política de privacidad de memoria compartida; contrato multi-modelo y capacidades de orquestador en solo lectura.
- Revisado el resultado RUN21 antes de continuar. No se atribuyeron sus operaciones a este run.

## CAPCOT
- Leídos README, Plan Maestro, contrato de estado Grok, `scripts/tendencias.py`, `scripts/estilos.json`, `data/rotacion.json`, `data/publicaciones.json`, workflow de dispatch y `data/horarios.json` de main/feature.
- Confirmado por código: el workflow solo reacciona a `cola/entrada/*.json`; su selector usa `find cola/entrada -maxdepth 1`. Las rutas anidadas de proyectos no disparan ese workflow.
- La última auditoría persistida reporta seis proyectos con fecha 7-dic en main y proyectos en feature hasta 3-dic. No se generó un paquete duplicado ni se promovió nada. No se hizo inventario completo de los 12 IDs 5–7 nov en este run; esa auditoría sigue abierta.
- **Semgrep:** se descargaron logs de Actions para runs `47868663646` y `47868544543`. Ambos fallan en el paso `semgrep scan --config p/default --config p/python --sarif --output semgrep.sarif --error`; Semgrep terminó el escaneo, informó **40 findings (40 blocking)** en 1,617 archivos y el proceso terminó con exit code 1. El paso Upload SARIF quedó skipped. Los logs no incluyen las ubicaciones/reglas individuales; no se puede atribuir la causa a una regla concreta ni corregir sin el SARIF/detalle de findings. No se dispararon workflows.
- No se ejecutó `scripts/tendencias.py`, RSS ni Trends: el conector GitHub no ejecuta scripts y no hay runtime de repo en esta sesión. No se inventaron candidatos, errores RSS ni verificaciones Crossref.
- No se escribió en `data/*.json`, main, estados Grok, cola, salidas, publicaciones, workflows, secretos ni permisos.

## Motor U7 (slug histórico motor-u6-storage)
- Leído `docs/CONTRATOS_OPERATIVOS_V7.md`, contrato único vigente; el archivo raíz `CONTRATO_OPERATIVO_RAMA_VIGENTE.md` está archivado y redirige a aquel.
- Verificado en código que `motor/correr_estandar.py::_guardian_z90` llama `gate_z90.validar_entrada` y se invoca antes de ejecutar el motor. La gate contiene cálculo desde nacimiento/muerte y validación de ventanas; `motor/tests/test_gate_z90_biografico.py` contiene pruebas específicas. No se ejecutó pytest.
- F007 sigue con ocho sujetos, dos cortes por sujeto y referencias secundarias/Wikipedia. No es una cohorte independiente apta.
- `casos/fabrica/fabrica.py::preparar_z(semillas, destinos)` carga ambos módulos en el mismo proceso y escribe entrada y desenlace sellado; no es entry-only. `correr` abre desenlaces. No se invocó ninguno.
- **EJECUTADO y VERIFICADO:** actualizado `alterno/cameo-pesos/DELEGACIONES.md` para corregir el diagnóstico obsoleto sobre la integración Z90 y conservar el bloqueo real de F007/separación de funciones. Commit `494b1fa3b741047c930a71a9a5db21795e505407`; lectura de vuelta blob `c420babc6ff5aca94dbdb235b65171e3d1da48f3`.
- Issue #465 consultado en solo lectura. Los comentarios más recientes confirman que Franklin, Stevenson y Dickinson siguen parciales por falta de inspección de fuentes primarias individuales; no se crea entrada ni se cuenta caso. No se abrió custodia ni destinos.
- 0 corridas nuevas; n no incrementado. No se tocaron Engine V5, catálogo 244, pesos, candados, FREEZE ni main.

## Estado y siguiente paso mínimo
- **EJECUTADO:** lectura de fuentes de autoridad; consulta de cuentas/repositorios, Issue #465 y Actions; descarga de logs Semgrep; inspección de código Z90/fábrica/F007; actualización del tablero U7.
- **VERIFICADO:** 11 repositorios visibles en marcojpad-hash; dos fallos Semgrep con 40 findings bloqueantes; integración Z90 en runner; factory no entry-only; F007 secundario; commit y lectura de vuelta del tablero.
- **INFERENCIA:** CAPCOT no tiene slot seguro para duplicar el 7-dic según el inventario MAIN documentado en RUN21; no se certificó disponibilidad de slots futuros.
- **PENDIENTE:** auditoría individual de 12 IDs 5–7 nov y backlog CAPCOT; recuperar SARIF o salida detallada de Semgrep para ubicar 40 findings; runtime para ejecutar RSS/Trends/Crossref y pruebas U7; ruta entry-only y custodio independiente; completar evidencia primaria de cohortes nuevas.
