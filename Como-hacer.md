# Cómo hacer las cosas

Guías paso a paso de las tareas que se repiten. Están pensadas para que cualquier integrante, o el responsable técnico de la UNViMe después del H6, las pueda hacer sin preguntar.

## Registrar una solicitud de cambio

1. Crear un issue en Jira KAN con la etiqueta *solicitud-cambio* (o *urgente* si aplica el plan de contingencia).
2. Describir qué se pide, por qué y qué línea base afecta.
3. JV evalúa el impacto y lo clasifica con el umbral del 10 %.
4. Al cerrar, registrar la lección aprendida (ver [Lecciones aprendidas](Lecciones-aprendidas)).

El criterio completo está en [Gestión de Cambios](Gestion-de-Cambios).

## Publicar o actualizar un documento

1. Redactar y revisar en Confluence.
2. Si es un cambio importante, agregar una fila al Control de Versiones con el ID de Jira.
3. Sincronizar a la wiki con el commit `Wiki: <página> (desde Confluence)`.

## Volver a una versión anterior del código

1. Ubicar la etiqueta de la versión estable (v1.0, v1.1…).
2. Crear una rama desde esa etiqueta y abrir un Pull Request revisado.
3. Registrar la vuelta atrás en el issue de Jira que la motivó.

## Aplicar un cambio en la base de datos

1. Escribir el script de migración numerado y subirlo al repositorio por Pull Request.
2. Tomar un respaldo de PostgreSQL antes de aplicarlo.
3. Aplicar, verificar y registrar la versión del esquema en el issue.

## Registrar una lección aprendida o un problema resuelto

1. Agregar una fila en la página correspondiente de la wiki ([Lecciones aprendidas](Lecciones-aprendidas) o [Registro de problemas](Registro-de-problemas)) con el siguiente ID libre (LA-xx o PR-xx).
2. Enlazar el issue de Jira o la página de Confluence donde quedó la corrección.
3. Avisar en Discord para que el equipo lo lea.

## Control de versiones por nivel

| Nivel | Qué se versiona | Herramienta | Cómo se identifica cada versión | Cómo se vuelve atrás | Responsable |
| --- | --- | --- | --- | --- | --- |
| **Documentos** | TPs y documentos de gestión (Acta, SRS, EDT, matrices, planes) | Confluence + GitHub Wiki | Numeración X.Y en la tabla de Control de Versiones: X sube con un cambio importante (línea base), Y con una corrección que se registra. Fila con autor, revisor, aprobador, fecha, motivo e ID de Jira. | Historial de páginas de Confluence o `git revert` del commit en la wiki | Autor del documento; aprueba JV |
| **Código** | Código fuente del SAU (backend Node.js/Express y frontend), desarrollado en la rama 1.4 de la EDT | Git en GitHub | Rama por cambio, Pull Request revisado y etiqueta por versión liberada (v1.0, v1.1…) con versionado semántico | Nueva rama desde la última etiqueta estable; nunca *force push* sobre la rama principal | FB / JV |
| **Base de datos** | Esquema (`schema.sql`), datos iniciales (`seeds.sql`) e índices de PostgreSQL | Scripts de migración en el repositorio | Migraciones numeradas en orden (`001_...sql`, `002_...sql`); la tabla de control de migraciones registra cuáles se aplicaron | Restaurar el respaldo tomado antes de aplicar la migración | FB / MA |

> **¿Por qué se versiona código?** Aunque la materia evalúa la gestión del proyecto, el alcance aprobado incluye construir el sistema (rama 1.4, Desarrollo Core y Avanzado, 205 h). Si el producto existe, su código y su base de datos también necesitan control de versiones, y la transferencia a la UNViMe (PDT 1.6.3) entrega el repositorio completo.

---

*Fuente: [Confluence – Gestión de conocimiento, puntos 10 y 12](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/21430276)*
