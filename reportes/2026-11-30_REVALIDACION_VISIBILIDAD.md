# Revalidación de cuentas, repositorios y visibilidad — 2026-11-30

**Consulta:** GitHub conectado, lectura de metadatos solamente.  
**Sin cambios:** no se modificaron permisos, visibilidad, secretos ni repositorios adicionales.

## Cuentas e instalaciones consultadas

| Cuenta conectada | Instalaciones visibles | Repositorios visibles |
|---|---:|---:|
| `marcosabines-hash` | 0 | 0 |
| `marcojpad-hash` | 1 instalación, selección `all` | 11 |

No se recibió error al enumerar las dos cuentas. La instalación de `marcojpad-hash` devolvió estos repositorios:

| Repositorio | Visibilidad actual | Clasificación |
|---|---|---|
| `ChatGPT-migracion` | public | Incluido explícitamente |
| `capcot-capsulas-imaginantes` | public | Incluido explícitamente |
| `motor-u6-storage` | public | Incluido explícitamente |
| `orquestador-central` | public | DESCUBIERTO_ADICIONAL |
| `agente-cero-costo` | public | DESCUBIERTO_ADICIONAL |
| `red-teaming-safety-u6` | private | DESCUBIERTO_ADICIONAL |
| `baterias-tokens` | public | DESCUBIERTO_ADICIONAL |
| `baterias-memoria` | public | DESCUBIERTO_ADICIONAL |
| `memoria-compartida` | public | DESCUBIERTO_ADICIONAL |
| `microserie-heredera-sadtalker` | public | DESCUBIERTO_ADICIONAL |
| `microserie-heredera-voces` | public | DESCUBIERTO_ADICIONAL |

Los ocho repositorios adicionales se mantuvieron en solo lectura. En `agente-cero-costo` únicamente se consultó el issue #465 por su función de bus; en `orquestador-central` y `memoria-compartida` se consultó documentación de contrato, capacidades, índice y privacidad. Los demás adicionales solo se enumeraron por metadatos. No se escribió en ninguno.

## Discrepancia de privacidad

La documentación de privacidad consultada clasifica como privados cinco repositorios que la API de GitHub devuelve actualmente como públicos:

1. `ChatGPT-migracion`
2. `motor-u6-storage`
3. `memoria-compartida`
4. `baterias-tokens`
5. `baterias-memoria`

La discrepancia ya aparecía en el informe del 2026-11-24 y se confirma de nuevo el 2026-11-30. `orquestador-central` aparece público y su documentación consultada también lo describe como público; `red-teaming-safety-u6` aparece privado.

## Contención aplicada

- No se cambiaron permisos ni visibilidad.
- No se leyeron ni alteraron secretos.
- No se añadieron datos de casos, destinos, desenlaces, custodias ni otra información operativa sensible a los repositorios con discrepancia.
- `motor-u6-storage` se mantuvo en lectura durante esta ejecución; no se escribieron entradas ni se ejecutaron casos.
- Los repositorios adicionales permanecen fuera del alcance de escritura hasta inclusión expresa.

**Resultado:** la enumeración de cuentas e instalaciones está verificada; la discrepancia de visibilidad sigue abierta y requiere resolución del propietario en GitHub. Este informe registra metadatos, no una solicitud de cambio de permisos.
