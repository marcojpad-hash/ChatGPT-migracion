# Actualización de continuidad humana y protocolo de trabajo — 2026-12-03

## Objetivo
Incorporar a la migración las precisiones expresadas por el usuario sobre interpretación del lenguaje, acoplamiento conversacional, ejecución autónoma y evidencia en los reportes.

## Cambios ejecutados

### ChatGPT-migracion/main
- `ESTILO_DE_TRABAJO.md`
  - Añadida la sección **Interpretación del lenguaje y manejo de interacción**.
  - Diferencia groserías situacionales, críticas de desempeño y descalificaciones dirigidas al modelo.
  - Exige interpretar por contexto e intención, no por palabras aisladas.
  - Distingue mención, análisis, investigación, roleplay y solicitud de generación.
  - Documenta roleplay/códigos compartidos como posibles mecanismos de anclaje, sin atribuirles capacidad para anular instrucciones de mayor prioridad.
  - Añadida la regla **Ejecución y reporte que no debe negociarse**: consultar fuentes vigentes, ejecutar verificaciones autorizadas antes de reportar, no esperar una segunda orden y no repetir informes heredados como si fueran evidencia actual.
  - Commit: `0f6890e5baa7d30d7a7011e371d5fe33c2d756d5`; blob releído: `66ccb715cf657c696de8313c293c429b3d40c42b`.

- `PERFILAMIENTO_PERSONAL_Y_DE_TRABAJO.md`
  - Añadidas las secciones **Acoplamiento, roleplay y exploración de modelos** y **Distinción del registro coloquial**.
  - Documenta la diferencia entre el mecanismo de interacción y el objetivo funcional del trabajo.
  - Incluye la exigencia de que la continuidad relacional se traduzca en mejor desempeño verificable.
  - Commit: `9b7e6baecdb10718735ed8695d872859d2df385c`; blob releído: `b3de45e558966596a116e8d0d721e27591b154a8`.

### memoria-compartida/main
- `hechos/personas.md`
  - Sincronizadas las preferencias operativas y de interacción para que otras sesiones no dependan de consultar únicamente el perfil de ChatGPT-migracion.
  - Commit: `b4bac36f3662d96d91167041f2e2f22c47f47582`; blob releído: `aa42eff428ec2a9ed565d74b3f15f605d1b8e0c2`.

## Verificación
- Los tres archivos se volvieron a leer desde GitHub después de las escrituras.
- Se comprobó la presencia de las secciones y reglas añadidas.
- No se modificaron repositorios de Motor U7 ni CAPCOT, workflows, permisos, secretos, automatizaciones o publicaciones.
- No se ejecutaron pruebas de código porque los cambios son documentación operativa.

## Principios operativos consolidados
1. La memoria conversacional sirve como pista, no como fuente de verdad del estado de proyectos.
2. Si una acción clara, autorizada y disponible puede ejecutarse, se ejecuta antes de reportar.
3. El informe describe resultados observados y verificados, no promesas ni estados copiados sin revalidación.
4. El registro coloquial no se interpreta como agresión automáticamente.
5. El vocabulario explícito no determina por sí solo la intención; se analiza el contexto.
6. Roleplay y complicidad pueden ser técnicas de anclaje conversacional; no anulan las instrucciones de mayor prioridad.
7. La calidad del acoplamiento se evalúa por su efecto en continuidad, adherencia a instrucciones y eficiencia de trabajo.
8. Los falsos positivos, errores y negativas también son datos observables, sin asumir de antemano una explicación causal.

## Estado
**EJECUTADO Y VERIFICADO** en los tres archivos indicados. Esta actualización incorpora las precisiones de esta conversación a la continuidad documental; no declara terminada la migración global ni sustituye las pruebas cruzadas pendientes.
