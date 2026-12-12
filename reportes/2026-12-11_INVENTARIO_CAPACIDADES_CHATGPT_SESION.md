# Inventario de capacidades de ChatGPT — sesión actual
Fecha de comprobación: 2026-12-11

## Alcance y criterio
Este inventario describe las herramientas expuestas a esta sesión concreta. La presencia de una acción en el catálogo no demuestra que una cuenta externa esté autenticada, que el recurso exista o que una ejecución haya terminado. Los estados distinguen capacidad expuesta, permiso observado y ejecución comprobada.

## 1. GitHub
**Estado: CONFIRMADO con límites administrativos.**

- Conector GitHub disponible con lectura y operaciones de escritura: buscar y leer archivos; consultar repositorios, commits, ramas, PR, issues y ejecuciones de Actions; crear/actualizar/eliminar archivos; crear blobs, árboles, commits y ramas; mover refs; crear/revisar/fusionar PR; gestionar issues y comentarios; consultar logs y artefactos; reintentar jobs fallidos.
- Consulta directa de `motor-u6-storage`: GitHub devuelve `admin=true`, `maintain=true`, `push=true`, `pull=true`; visibilidad actual `private`.
- El permiso de la app GitHub en ChatGPT aparece como **Allow all actions**. La consulta de permisos devuelve una lista de scopes concedidos vacía/no registrada; esto no permite deducir el alcance OAuth real.
- **No hay acción expuesta** para cambiar visibilidad del repositorio, administrar colaboradores/roles, secretos, reglas de protección o permisos de la GitHub App. Tampoco aparece una acción de dispatch manual de workflows.
- Se pueden consultar ejecuciones y logs de Actions y reintentar jobs fallidos; no equivale a poder editar permisos Workflows o despachar cualquier workflow.
- Conclusión: permiso de administrador reportado por GitHub no equivale a que el conector exponga todas las operaciones administrativas.

## 2. Ejecución local en sandbox
**Estado: CONFIRMADO en el entorno efímero de esta sesión.**

Comprobado en el contenedor:
- Python 3.13.5
- FFmpeg disponible en `/usr/bin/ffmpeg`
- Git disponible
- Node.js 22.16.0

Se pueden ejecutar scripts y pruebas, procesar archivos y medios y generar artefactos en el sandbox. Esto no demuestra acceso a la computadora del usuario, al runner de GitHub Actions ni a un checkout persistente del proyecto. No se ha validado todavía el pipeline completo de montaje CAPCOT con sus activos, voces, subtítulos y parámetros canónicos.

## 3. Investigación y web
**Estado: CONFIRMADO.**
- Búsqueda web, apertura de páginas, navegación por enlaces y consulta de fuentes.
- Herramientas de búsqueda especializadas y widgets cuando están disponibles.
- No equivale a acceso autenticado a cuentas privadas, analítica privada de plataformas o navegación persistente de escritorio.

## 4. Archivos
**Estado: CONFIRMADO para archivos de conversación y Library.**
- Buscar, leer, localizar, materializar y administrar archivos de la biblioteca.
- Crear, actualizar, listar y eliminar imágenes de referencia cuando el usuario lo solicita.
- No hay conector Dropbox, OneDrive, SharePoint o Box identificado en el catálogo de esta sesión.

## 5. Medios y diseño
**Estado: EXPUESTO; conexión y límites de cuenta pendientes de prueba.**
- ImageGen está disponible para generar imágenes.
- El catálogo Canva expone acciones para buscar/crear/editar diseños, cargar activos, generar imágenes y crear videos.
- La cuenta Canva, sus Brand Kits y la capacidad efectiva de exportación no se han comprobado en esta sesión.
- La generación de video de Canva puede consumir su AI limit; no se ha iniciado ningún trabajo ni consumido límite.
- No se ha verificado TTS con voces específicas del proyecto, clonación de voz, exportación de pistas separadas ni equivalencia con el montaje oficial de Imaginantes.

## 6. Automatizaciones y agente persistente
**Estado: HERRAMIENTAS EXPUESTAS; automatizaciones guardadas no encontradas.**
- Hay acciones para crear, consultar, actualizar y ejecutar automatizaciones programadas.
- La consulta actual de automatizaciones devolvió **0 automatizaciones**.
- No hay herramienta Dot nativa ni conexión confirmada a un agente persistente 24/7 en esta sesión.
- Una automatización programada no equivale a un bot siempre activo ni a un worker que reciba cada evento de GitHub.

## 7. Correo y administración de plugins
**Estado: ACCIONES EXPUESTAS; cuentas/conexiones no probadas en esta auditoría.**
- Gmail y Outlook: buscar, leer, redactar, responder, enviar y organizar correo mediante sus conectores.
- Plugin Management: buscar plugins, consultar dependencias y permisos de una app y administrar permisos de ChatGPT para plugins. Esto no modifica los scopes de GitHub ni los permisos del repositorio.

## 8. Capacidades no encontradas en esta sesión
No se encontró conector ejecutable directo para Muse, Grok/Imaginantes, Runway, vidIQ, Notion, Exa, Floot, n8n, DeepSeek Harness, codebase-memory-mcp, YouTube Studio, Meta Business Suite ni un navegador/desktop persistente. La ausencia en este catálogo no demuestra que el servicio no exista; significa que esta sesión no tiene una acción directa comprobada para operarlo.

## 9. Comparación operativa con Grok Bot / Muse
- Documentación del sistema asigna a Imaginantes/Grok Bot recepción de paquetes, producción audiovisual, QA oficial, montaje y publicación CAPCOT.
- Muse aparece históricamente asociado a coordinación/asignación por GitHub; existe evidencia documental de una entrega de código fusionada en Motor U6, pero no prueba de que Muse conserve ahora esos permisos o de que esta sesión sea Muse.
- ChatGPT puede cubrir coordinación, investigación, documentación, análisis, edición GitHub y auditoría. Puede ejecutar scripts en su sandbox y dispone de FFmpeg, pero el montaje oficial completo requiere validar activos, voz, parámetros, QA y exportación.
- No declarar reemplazo integral de Grok Bot hasta probar el flujo real de extremo a extremo.

## 10. Pruebas pendientes para cerrar la auditoría
1. Verificar autenticación efectiva de Canva y recursos disponibles sin iniciar generación que consuma AI limit.
2. Probar un montaje de muestra con activos de prueba y FFmpeg, sin publicar ni consumir créditos externos.
3. Confirmar si la cuenta/conector GitHub permite ejecutar el workflow CAPCOT requerido y qué permisos exactos bloquean Workflows.
4. Comparar este inventario con una ficha actual de Muse obtenida desde su propia interfaz y cuenta GitHub.
5. Revisar el estado actual de la bandeja y del stack agente-cero-costo antes de asignarles sustitución de Grok.

## Resultado
**ChatGPT: CONFIRMADO para coordinación, investigación, documentación, edición GitHub y ejecución local en sandbox. LIMITADO para administración completa de GitHub, automatización persistente, ejecución de workflows y producción audiovisual oficial. NO_PROBADO para Canva y otros conectores expuestos cuya cuenta no se ha validado.**


## 11. Stack agente-cero-costo — comprobación documental adicional
**Repositorio:** `marcojpad-hash/agente-cero-costo`, rama `main`, público; lectura directa verificada el 2026-12-11.

- El README describe un stack con puente Groq, DeepSeek Harness (DSH), modelos locales por Ollama, orquestador y máquina Docker/VM.
- El estado vigente publicado en `conector/ESTADO.md` está fechado 2026-11-08, versión 7. Indica que los workflows pendientes debían ser subidos por un agente con permiso Workflows; la app de Muse no tenía ese permiso en ese corte.
- El propio README documenta que Groq gratuito no sostuvo el loop de DSH: límite de 8.000 TPM, segundo llamado 429 y tres intentos sin crear el archivo de prueba. La sesión larga de agente seguía sin verificarse.
- La alternativa Ollama local requería aproximadamente 10 GB de memoria en uso; el README indica que la VM de 7.7 GB no era suficiente. La máquina Oracle Always Free descrita es una propuesta de infraestructura, no una conexión confirmada en esta sesión.
- Por tanto, el repositorio contiene una arquitectura de sustitución de bajo costo, pero la evidencia consultada no demuestra que hoy exista un worker autónomo funcional que reemplace a Grok Bot. El estado operativo debe revalidarse antes de depender de él.


## 12. Revisión de acceso GitHub — actualización 2026-12-11
Nueva comprobación realizada después de la revisión inicial:

- `marcojpad-hash/capcot-capsulas-imaginantes`: visibilidad `public`; GitHub reporta `admin=true`, `maintain=true`, `push=true`, `pull=true`.
- `marcojpad-hash/motor-u6-storage`: visibilidad `public`; GitHub reporta `admin=true`, `maintain=true`, `push=true`, `pull=true`. **La visibilidad cambió respecto de la lectura anterior de esta sesión, que lo reportaba privado.**
- `marcojpad-hash/ChatGPT-migracion`: visibilidad `public`; GitHub reporta `admin=true`, `maintain=true`, `push=true`, `pull=true`.
- La instalación GitHub App consultada tiene selección de repositorios `all` para la cuenta y lista eventos de issues, PR, comentarios, status y repository; no lista eventos de Actions/workflow.
- Se pudo leer por API REST el estado de workflows individuales: CAPCOT `trabajador-cola.yml`, `orquestador.yml` y `callback-aviso.yml` figuran `active`; Motor U6 `chatgpt-startup-contract.yml` figura `active`; agente-cero-costo `github-native-agent-bus.yml` figura `active`.
- Se pudo consultar historial de Actions asociado al HEAD actual de CAPCOT para evento `push`: `semgrep` run 446 terminó `failure` (run ID 48905717190) y `gitleaks` run 492 terminó `success` (run ID 48905717188`). Para el HEAD consultado de Motor U6 y agente-cero-costo, la consulta por ese SHA y evento `push` no devolvió runs.
- El permiso de la app GitHub en ChatGPT sigue apareciendo como `Allow all actions`, pero la consulta de scopes concedidos devuelve una lista vacía/no registrada.
- **Límite que no cambia:** el conector expone lecturas de workflows y runs, logs, artifacts y reintentos de jobs fallidos, pero no hay una acción disponible para disparar manualmente un workflow (`workflow_dispatch`) ni para cambiar configuración/permisos de Actions. La API GET permitió leer workflows; esto no demuestra permiso Actions:write ni permiso GitHub Workflows para crear/actualizar archivos `.github/workflows/`.
- No se hizo una escritura de prueba dentro de `.github/workflows/`, no se dispararon workflows y no se alteraron secretos ni permisos.

**Conclusión actualizada:** acceso GitHub de lectura/escritura a los repositorios confirmado; lectura de estado de Actions confirmada; ejecución manual y administración de workflows todavía no confirmadas. Los comentarios antiguos dentro de algunos YAML que dicen que la app de Muse no tenía permiso Workflows son documentación histórica, no prueba del permiso de esta conexión actual.
