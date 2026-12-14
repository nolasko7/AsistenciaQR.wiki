# Gestión de conocimiento

| **CONTROL DE VERSIONES** |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | — | — | — | 10 Nov 2026 | Versión original (wiki en Notion) |
| 2.0 | FB | Pendiente | Pendiente | 12 Nov 2026 | La base de conocimiento pasa de Notion a la GitHub Wiki del repositorio del proyecto |
| 3.0 | FB | VN | JV | 2 Dic 2026 | Se agregan prototipo del portal, control de versiones por nivel, lecciones aprendidas, guías, estadísticas, política y registro de problemas, marco legal e información sensible |

# GESTIÓN DEL CONOCIMIENTO

## 1. Objetivo

Centralizar en un único lugar todo el conocimiento del proyecto (decisiones, documentación de gestión y técnica, procesos, avances y lecciones aprendidas) para que cualquier integrante pueda consultarlo de forma rápida, ordenada y actualizada, sin que la información quede dispersa o dependa de una sola persona.

> **Meta:** que todo lo que el equipo necesite saber sobre el proyecto esté en un solo lugar: la **GitHub Wiki del repositorio AsistenciaQR**, junto al código fuente del sistema.
>
> <https://github.com/nolasko7/AsistenciaQR/wiki>

## 2. Estrategia

La **GitHub Wiki** del repositorio [nolasko7/AsistenciaQR](https://github.com/nolasko7/AsistenciaQR/wiki) es la **fuente única de verdad** del proyecto y el punto de consulta oficial del equipo. Reemplaza a la wiki en Notion prevista en la versión 1.0.

- **Herramienta:** GitHub Wiki (páginas en Markdown dentro de un repositorio Git propio, `AsistenciaQR.wiki.git`).
- **Alcance:** toda la documentación del proyecto, de gestión y técnica.
- **Principio:** si no está en la wiki, no está documentado.

### Por qué GitHub Wiki y no Notion

| Criterio | Motivo |
| --- | --- |
| Junto al código | La documentación vive en el mismo lugar que el código fuente: quien mantenga el sistema encuentra ambos juntos. |
| Historial completo | La wiki es un repositorio Git: cada edición queda como un commit con autor y fecha, y cualquier versión se puede recuperar. Cumple la regla del [Plan de Gestión de Cambios](Gestion-de-Cambios) de conservar las versiones de los cambios importantes. |
| Transferencia a la UNViMe | Al cierre del proyecto (PDT 1.6.3) se transfieren juntos el repositorio y la wiki. Esto atiende la brecha de 12207 y 20000-1 señalada en [Calidad del Producto y del Servicio](Calidad-del-Producto-y-del-Servicio): que el responsable técnico posterior al H6 reciba la documentación. |
| Costo | Sin costo adicional, en línea con BR-05 (priorizar costos bajos). |
| Formato abierto | Markdown se puede leer, exportar o migrar sin depender de un proveedor. |

### Rol de cada herramienta

| Herramienta | Qué conocimiento guarda |
| --- | --- |
| **GitHub Wiki** | Base de conocimiento oficial: todos los documentos del proyecto en su versión vigente. |
| **Confluence** | Espacio de redacción y revisión de los documentos de gestión (TPs). Al publicarse, cada página se sincroniza a la wiki. |
| **Repositorio GitHub** | Código fuente, Pull Requests y etiquetas de versión. |
| **Jira (proyecto KAN)** | Tareas, responsables y Solicitudes de Cambio. |
| **Discord** | Avisos automáticos (páginas publicadas o editadas en Confluence, Pull Requests) y conversación del equipo. Lo que se decide ahí se pasa a la wiki. |

## 3. Estructura actual de la wiki

La wiki tiene **19 páginas** y un menú lateral (`_Sidebar`) que sigue el orden de los TPs. La primera carga se hizo el 12/11/2026, a partir de Confluence. Esas 19 páginas son las de los documentos de gestión; las páginas del portal de conocimiento, definidas en la versión 3.0, se detallan más abajo.

| Sección | Páginas |
| --- | --- |
| Inicio | [Home](Home): propósito, flujo de asistencia, roles y criterios de calidad |
| Iniciación | [Acta de Constitución del Proyecto](Acta-de-Constitucion-del-Proyecto) |
| Requisitos y alcance | [Documentos de Requisitos](Documentos-de-Requisitos) · [Enunciado del Alcance](Enunciado-del-Alcance-del-Proyecto) · [Diagrama EDT/WBS](Diagrama-EDT-WBS) · [Matriz de Trazabilidad](Matriz-de-Trazabilidad) |
| Planificación | [Identificación y Secuenciamiento de Actividades](Identificacion-y-Secuenciamiento-de-Actividades) · [Matriz de Tiempo](Matriz-de-Tiempo) · [Matriz de Costo](Matriz-de-Costo) · [Matriz de Riesgo](Matriz-de-Riesgo) · [Matriz de Adquisición](Matriz-de-Adquisicion) |
| Comunicaciones | [Comunicaciones y Partes Interesadas](Comunicaciones-y-Partes-Interesadas) · [Evidencia de las Reuniones](Evidencia-de-las-Reuniones) |
| Control, calidad y personas | [Gestión de Cambios](Gestion-de-Cambios) · [Matriz de Competencia y Plan de Mejora](Matriz-de-Competencia-y-Plan-de-Mejora) · [Calidad del Producto y del Servicio](Calidad-del-Producto-y-del-Servicio) · Gestión del Conocimiento · [Evaluación del Desempeño Laboral](Evaluacion-del-Desempeno-Laboral) |

### Páginas del portal de conocimiento (por crear en la wiki)

Las páginas del portal se definieron en los puntos 9 a 16 de este documento y se crean **dentro de la GitHub Wiki**, es decir, en el repositorio Git `AsistenciaQR.wiki.git` (no en las carpetas del repositorio del código). Cada una es un archivo Markdown (`.md`) y se agrega al menú `_Sidebar`. Al crearlas, la wiki pasa de 19 a 24 páginas. Las crea Francisco Blason (FB), con Valentín Nolasco (VN) en la carga al repositorio; aprueba Julio Villegas (JV).

| Página de la wiki | Qué contiene | Definida en | Estado |
| --- | --- | --- | --- |
| `Lecciones-aprendidas` | Lecciones LA-01 a LA-05 y las que genere cada cierre de cambio o de hito | Punto 11 | POR CREAR |
| `Como-hacer` | Guías internas paso a paso (solicitud de cambio, publicar documentos, versiones de código y base de datos) | Punto 12 | POR CREAR |
| `Registro-de-problemas` | Problemas resueltos PR-01 a PR-07 y la política de gestión del conocimiento | Punto 14 | POR CREAR |
| `Estadisticas` | Horas, costos y actividades; planificado contra real | Punto 13 | POR CREAR |
| `Normativa` | Marco legal y manejo de información sensible | Puntos 15 y 16 | POR CREAR |
| `Home` (ya existe) | Se amplía con el buscador y los indicadores del portal | Punto 9 | POR ACTUALIZAR |

**Secciones pendientes** (la propia página de inicio las marca como "Próximos datos por completar"):

- **Documentación técnica:** arquitectura, tecnologías y dispositivos compatibles, instalación y configuración.
- **Guías de uso:** instrucciones de QR y NFC y procedimiento ante fallos de registro o falta de conexión, para alumnos y docentes. Las guías internas del equipo (solicitudes de cambio, versiones, migraciones) ya están definidas en el punto 12.
- **Registro de decisiones:** qué se decidió, cuándo, quién y por qué.
- **Estado del proyecto:** avance, próximos hitos y enlace al entorno del sistema.

## 4. Forma de trabajo

1. **Redactar:** los documentos de gestión se escriben y revisan en Confluence; la documentación técnica se escribe directamente en la wiki.
2. **Avisar:** al publicar o editar una página en Confluence, la automatización envía un aviso al canal de Discord del equipo.
3. **Sincronizar:** la página publicada se convierte a Markdown y se sube a la wiki con un commit con el formato `Wiki: <página> (desde Confluence)`. Cada página de la wiki termina con un enlace a su fuente en Confluence.
4. **Consultar primero la wiki:** ante cualquier duda, el primer paso es buscar en la wiki antes de preguntar.
5. **Registrar lo que se decide fuera de la wiki:** las decisiones tomadas en reuniones, en Discord o en la revisión de un Pull Request se pasan al registro de decisiones. Así el conocimiento tácito (lo que alguien sabe) se convierte en explícito (lo que queda escrito).
6. **Revisar en cada hito:** al cierre de cada hito, el responsable de la wiki verifica que cada página coincida con la versión vigente en Confluence y corrige o elimina lo desactualizado.

## 5. Sincronización y automatización

| Etapa | Mecanismo | Estado |
| --- | --- | --- |
| Aviso de cambios | Automatización de Confluence (disparadores *Page published* y *Page edited*) que envía un mensaje al webhook de Discord. | FUNCIONANDO |
| Carga a la wiki | Conversión de la página de Confluence a Markdown y commit en `AsistenciaQR.wiki.git`. La carga inicial de las 19 páginas se hizo de forma automatizada en una sola tanda. | FUNCIONANDO |
| Sincronización automática por evento | La misma regla de Confluence que avisa a Discord dispara un workflow de GitHub Actions, que lee la página con la API de Confluence, la convierte a Markdown y hace el commit en la wiki sin intervención manual. | PREVISTO |

## 6. Control de versiones y calidad

- **Todo queda versionado:** como la wiki es un repositorio Git, ninguna edición se pierde; el historial de cada página muestra quién cambió qué y cuándo.
- **Cambios menores** (redacción, formato, enlaces): se suben sin más trámite y reemplazan a la versión anterior en la vista de la wiki.
- **Cambios importantes** (líneas base, requisitos, documentación técnica): el commit lleva el ID de la Solicitud de Cambio de Jira, y la página actualiza su tabla de Control de Versiones, según el [Plan de Gestión de Cambios](Gestion-de-Cambios).
- **Coherencia con Confluence:** en la revisión de cada hito se compara la fecha del último commit de cada página con la de su última edición en Confluence. Si Confluence es más reciente, la página se vuelve a sincronizar.

## 7. Responsables

| Rol | Persona | Función |
| --- | --- | --- |
| Responsable de la wiki | Francisco Blason (FB) | Mantiene la estructura y el menú lateral, controla la coherencia con Confluence en cada hito y completa las secciones pendientes. |
| Carga y sincronización | Valentín Nolasco (VN) | Administra el repositorio y la sincronización de Confluence a la wiki; hizo la carga inicial. |
| Autores | Cada integrante | Actualiza las páginas de los documentos que tiene a cargo y registra las decisiones que toma. |
| Aprobación | Julio Villegas (JV) | Aprueba los cambios importantes antes de que se suban a la wiki. |

## 8. Transferencia al cierre del proyecto

En el PDT 1.6.3 (traspaso), el repositorio y su wiki se transfieren a la UNViMe junto con las credenciales. El Acta de Aceptación Definitiva debe nombrar al responsable técnico que queda a cargo de mantener la wiki después del H6.

## 9. Prototipo del portal de conocimiento

Para que el conocimiento sea fácil de encontrar, se armó un prototipo navegable del portal que se va a montar sobre la GitHub Wiki. Tiene seis secciones: **Inicio** (buscador e indicadores), **Lecciones aprendidas**, **Cómo hacer**, **Problemas resueltos**, **Estadísticas** y **Normativa y datos sensibles**.

[Abrir el prototipo del portal de conocimiento](https://claude.ai/artifact/2ukXm2Xix1zFnHePrUQQ8X)

| Sección del prototipo | Página de la wiki que la implementa | Fuente de los datos |
| --- | --- | --- |
| Inicio y buscador | [`Home`](Home) (búsqueda nativa de la wiki) | Todas las páginas |
| Lecciones aprendidas | [`Lecciones-aprendidas`](Lecciones-aprendidas) | Cierre de cada solicitud de cambio y de cada hito (punto 11) |
| Cómo hacer | [`Como-hacer`](Como-hacer) | Plan de Gestión de Cambios y punto 12 |
| Problemas resueltos | [`Registro-de-problemas`](Registro-de-problemas) | Issues de Jira y correcciones de coherencia (punto 14) |
| Estadísticas | [`Estadisticas`](Estadisticas) | Matriz de tiempo, Matriz de costo y Jira KAN (punto 13) |
| Normativa y datos sensibles | [`Normativa`](Normativa) | Puntos 15 y 16 |

**Justificación:** se separa el conocimiento por tipo de pregunta (¿qué aprendimos?, ¿cómo lo hago?, ¿ya pasó esto?, ¿cuánto llevamos?) porque así lo busca quien llega al proyecto. El prototipo se valida con el equipo antes de crear las páginas en la wiki, para no rehacer la estructura después.

## 10. Control de versiones por nivel

El control de versiones cubre tres niveles. El criterio de qué es un cambio menor y qué es un cambio importante es el del [Plan de Gestión de Cambios](Gestion-de-Cambios); acá se define cómo se versiona cada nivel.

| Nivel | Qué se versiona | Herramienta | Cómo se identifica cada versión | Cómo se vuelve atrás | Responsable |
| --- | --- | --- | --- | --- | --- |
| **Documentos** | TPs y documentos de gestión (Acta, SRS, EDT, matrices, planes) | Confluence + GitHub Wiki | Numeración X.Y en la tabla de Control de Versiones: X sube con un cambio importante (línea base), Y con una corrección que se registra. Fila con autor, revisor, aprobador, fecha, motivo e ID de Jira. | Historial de páginas de Confluence o `git revert` del commit en la wiki | Autor del documento; aprueba JV |
| **Código** | Código fuente del SAU (backend Node.js/Express y frontend), desarrollado en la rama 1.4 de la EDT | Git en GitHub | Rama por cambio, Pull Request revisado y etiqueta por versión liberada (v1.0, v1.1…) con versionado semántico | Nueva rama desde la última etiqueta estable; nunca *force push* sobre la rama principal | FB / JV |
| **Base de datos** | Esquema (`schema.sql`), datos iniciales (`seeds.sql`) e índices de PostgreSQL | Scripts de migración en el repositorio | Migraciones numeradas en orden (`001_...sql`, `002_...sql`); la tabla de control de migraciones registra cuáles se aplicaron | Restaurar el respaldo tomado antes de aplicar la migración | FB / MA |

> **¿Por qué se versiona código?** Aunque la materia evalúa la gestión del proyecto, el alcance aprobado incluye construir el sistema (rama 1.4, Desarrollo Core y Avanzado, 205 h). Si el producto existe, su código y su base de datos también necesitan control de versiones, y la transferencia a la UNViMe (PDT 1.6.3) entrega el repositorio completo.

## 11. Lecciones aprendidas

Cada lección se registra al cerrar una solicitud de cambio o un hito, con el formato *qué pasó · por qué · qué hacemos distinto*. Estas son las registradas hasta hoy, todas tomadas de problemas reales del proyecto:

| ID | Origen | Qué pasó | Qué hacemos distinto |
| --- | --- | --- | --- |
| LA-01 | Evaluación ISO 33000, 23/10/2026 | La checklist de coherencia marcaba como corregidos 8 requisitos que faltaban en la Matriz de Trazabilidad (cobertura real del 84 %). | Cada corrección se verifica abriendo el documento corregido, y la verifica alguien distinto de quien la hizo. |
| LA-02 | Evaluación ISO 33000 | 6 de los 16 RS se agregaron después de la línea base del H1 sin solicitud de cambio. | Todo cambio a un requisito con línea base se registra en Jira con la etiqueta *solicitud-cambio*. |
| LA-03 | Evaluación ISO 33000 | La meta de los reportes era menos de 10 s en el Acta y menos de 5 s en el resto de los TPs. | Cada métrica tiene un único valor, definido en el SRS; los demás documentos lo enlazan en vez de copiarlo. |
| LA-04 | Gestión del conocimiento v2.0, 12/11/2026 | La wiki en Notion no tenía historial por commit ni se transfería con el código. | Se migró a la GitHub Wiki: documentación y código viajan juntos. |
| LA-05 | Matriz de riesgo v1.1, 30/11/2026 | Al sumar los riesgos R09 a R17 hubo que recalcular tiempo, costo, reserva y el Plan de Gestión de Cambios. | Un cambio en la matriz de riesgo dispara, en la misma solicitud, la revisión de las matrices de tiempo y costo. |

## 12. Cómo hacer las cosas

Guías paso a paso de las tareas que se repiten. Están pensadas para que cualquier integrante, o el responsable técnico de la UNViMe después del H6, las pueda hacer sin preguntar.

### Registrar una solicitud de cambio

1. Crear un issue en Jira KAN con la etiqueta *solicitud-cambio* (o *urgente* si aplica el plan de contingencia).
2. Describir qué se pide, por qué y qué línea base afecta.
3. JV evalúa el impacto y lo clasifica con el umbral del 10 %.
4. Al cerrar, registrar la lección aprendida (punto 11).

### Publicar o actualizar un documento

1. Redactar y revisar en Confluence.
2. Si es un cambio importante, agregar una fila al Control de Versiones con el ID de Jira.
3. Sincronizar a la wiki con el commit `Wiki: <página> (desde Confluence)`.

### Volver a una versión anterior del código

1. Ubicar la etiqueta de la versión estable (v1.0, v1.1…).
2. Crear una rama desde esa etiqueta y abrir un Pull Request revisado.
3. Registrar la vuelta atrás en el issue de Jira que la motivó.

### Aplicar un cambio en la base de datos

1. Escribir el script de migración numerado y subirlo al repositorio por Pull Request.
2. Tomar un respaldo de PostgreSQL antes de aplicarlo.
3. Aplicar, verificar y registrar la versión del esquema en el issue.

### Registrar una lección aprendida o un problema resuelto

1. Agregar una fila en la página correspondiente de la wiki con el siguiente ID libre (LA-xx o PR-xx).
2. Enlazar el issue de Jira o la página de Confluence donde quedó la corrección.
3. Avisar en Discord para que el equipo lo lea.

## 13. Estadísticas de tiempo, costo y actividades

El portal muestra las estadísticas a partir de la [Matriz de tiempo](Matriz-de-Tiempo), la [Matriz de costo](Matriz-de-Costo) y Jira KAN. Valores de la línea base:

| Rama de la EDT | Horas de desarrollo | Horas de riesgo | Costo línea base (US$) | Reserva (US$) | Presupuesto (US$) |
| --- | --- | --- | --- | --- | --- |
| 1.1 Dirección y Gestión | 60 | 11 | 735 | 58,50 | 793,50 |
| 1.2 Requisitos y Especificación | 55 | 4 | 575 | 12 | 587 |
| 1.3 Diseño de Arquitectura e Interfaz | 65 | 8 | 725 | 30 | 755 |
| 1.4 Desarrollo Core y Avanzado | 205 | 48 | 2.070 | 225,50 | 2.295,50 |
| 1.5 Aseguramiento de Calidad y Pruebas | 50 | 18 | 535 | 79 | 614 |
| 1.6 Despliegue y Cierre | 30 | 8 | 375 | 27 | 402 |
| **Total** | **465** | **97** | **5.015** | **432** | **5.447** |

**Actividades:** las 56 actividades del TP8 están cargadas en Jira como subtareas y las 56 están completadas. Por responsable: JV 18, FB 17, VN 11 y MA 10.

> **Brecha:** hoy solo hay valores planificados. La evaluación ISO 33000 ya marcó que no se registran horas reales. Desde ahora cada integrante carga sus horas en el registro de trabajo (*worklog*) de cada issue de Jira, y el portal muestra planificado contra real por rama, por persona y por actividad.

## 14. Estrategia, política y registro de problemas resueltos

### Política de gestión del conocimiento

1. **Fuente única:** la GitHub Wiki es la versión oficial; si no está en la wiki, no está documentado.
2. **Registro en 48 h:** toda decisión, problema resuelto o lección aprendida se carga dentro de las 48 h de ocurrida.
3. **Tácito a explícito:** lo que se resuelve en Discord, reuniones o Pull Requests se pasa por escrito al portal.
4. **Revisión por hito:** en cada cierre de hito se revisa que el portal coincida con Confluence y Jira.
5. **Sin datos sensibles:** el portal no guarda credenciales ni datos personales (punto 16).
6. **Continuidad:** al H6 el portal se transfiere con el repositorio y un responsable técnico nombrado en el Acta.

### Registro de problemas resueltos

| ID | Problema | Solución | Fecha | Dónde quedó |
| --- | --- | --- | --- | --- |
| PR-01 | La Matriz de Trazabilidad omitía 8 de los 49 requisitos y usaba un ID inexistente (BR-01). | Se agregaron las 8 filas y BR-01 pasó a BR-01.1. | 23/10/2026 | [Matriz de Trazabilidad](Matriz-de-Trazabilidad) |
| PR-02 | StR del TP3 derivaban de BR-01.3 y BR-01, que no existen. | Se corrigieron a BR-01.1 y BR-01.2. | 23/10/2026 | [Documentos de Requisitos](Documentos-de-Requisitos) |
| PR-03 | Meta de reportes inconsistente entre el Acta y los demás TPs. | Se unificó en menos de 5 s. | 23/10/2026 | [Acta](Acta-de-Constitucion-del-Proyecto), punto 6 |
| PR-04 | El escenario de RS-06 inyectaba 500 solicitudes/min. | Se corrigió a 300 solicitudes/min. | 23/10/2026 | [Matriz de Trazabilidad](Matriz-de-Trazabilidad) |
| PR-05 | El PDT 1.2.2 usaba códigos viejos (NEG/RI, RS-01 a 10). | Se corrigió a BR/StR/RS y RS-01 a RS-16. | 23/10/2026 | [Diagrama EDT/WBS](Diagrama-EDT-WBS) |
| PR-06 | Base de conocimiento dispersa y sin historial. | Migración a la GitHub Wiki (19 páginas). | 12/11/2026 | Esta página, v2.0 |
| PR-07 | Las ramas 1.2, 1.3, 1.5 y 1.6 no tenían riesgos evaluados. | Se agregaron R09 a R17 y se recalculó la reserva (US$ 432). | 30/11/2026 | [Matriz de riesgo](Matriz-de-Riesgo) v1.1 |

**Acceso fácil:** el registro está en la sección *Problemas resueltos* del portal y entra en el buscador de inicio; cada fila enlaza el documento donde quedó la corrección.

## 15. Qué necesita la organización para funcionar: marco legal

Normativa nacional y de la provincia de San Luis que alcanza a la UNViMe como organización que opera el SAU, y cómo responde el proyecto a cada una.

| Norma | Ámbito | Qué exige o habilita | Cómo lo cumple el proyecto |
| --- | --- | --- | --- |
| Ley 24.521 de Educación Superior y Ley 26.542 (creación de la UNViMe) | Nacional | Marco institucional y autonomía de la universidad, que la habilitan a reglamentar la asistencia de sus alumnos. | La Secretaría de Innovación y Articulación Tecnológica es Sponsor y futura dueña del sistema. |
| Ley 25.326 de Protección de Datos Personales y Decreto 1558/2001 | Nacional | Consentimiento, finalidad, seguridad y confidencialidad; los datos de salud son sensibles. | BR-02, StR-02, RS-12 (consentimiento), RS-13 (acceso al adjunto) y RC-03. |
| Resolución AAIP 47/2018 | Nacional | Medidas de seguridad recomendadas para datos personales y gestión de incidentes. | Base del documento de seguridad y del procedimiento de incidentes (punto 16). |
| Leyes 27.483 y 27.699 (Convenio 108 y 108+) | Nacional | Tratamiento automatizado de datos con transparencia, proporcionalidad y responsabilidad. | Solo se piden los datos necesarios para registrar asistencia y justificarla. |
| Ley 11.723 de Propiedad Intelectual (modificada por la Ley 25.036) | Nacional | El software y las bases de datos son obras protegidas. | La titularidad del código y la wiki se transfiere por escrito a la UNViMe en el PDT 1.6.3. |
| Ley 26.388 de Delitos Informáticos | Nacional | Penaliza el acceso indebido a sistemas y a bancos de datos personales. | Control de acceso por roles y registro de autoría en cada acción. |
| Ley 25.506 de Firma Digital | Nacional | Validez de la firma digital y electrónica. | Permite firmar digitalmente el Acta de Constitución y el Acta de Aceptación Definitiva. |
| Ley 27.275 de Acceso a la Información Pública | Nacional | Transparencia del sector público nacional. | Los reportes agregados de asistencia pueden publicarse sin datos personales. |
| Ley V-0591-2007 | San Luis | Adhesión provincial a la Ley 25.506 de firma digital. | Firma digital válida también ante organismos provinciales. |
| Ley V-0924-2015 | San Luis | Régimen provincial de acceso a la información pública. | Mismo criterio que la Ley 27.275 para pedidos de organismos provinciales. |

> La UNViMe es una universidad nacional, así que la norma principal de datos es la Ley 25.326. Las leyes de San Luis se incluyen porque el sistema opera en la provincia y puede intercambiar actas firmadas con organismos provinciales. Este relevamiento es académico: antes de producción la vigencia debe confirmarla el área legal de la UNViMe.

## 16. Manejo de información sensible

El SAU ya tiene controles definidos en los requisitos (BR-02, StR-02, RS-12, RS-13, RC-03) y en [Calidad del Producto y del Servicio](Calidad-del-Producto-y-del-Servicio) (ISO 25010: confidencialidad, integridad, autenticidad y no repudio; ISO 20000-1: 8.7.3, seguridad de la información). Esta sección los extiende a la información del proyecto y del portal.

| Clasificación | Ejemplos | Dónde se guarda | Quién accede | Controles |
| --- | --- | --- | --- | --- |
| **Pública** | Manual de usuario, reportes agregados sin nombres | Wiki | Cualquiera | Revisión antes de publicar |
| **Interna** | TPs, lecciones aprendidas, problemas resueltos, estadísticas | Confluence, wiki, Jira | Equipo y Sponsor | Repositorio y espacios privados |
| **Confidencial** | Credenciales del VPS, de la base y del dominio; variables de entorno | Gestor de contraseñas y variables de entorno del VPS; nunca en la wiki ni en Git | JV y FB; desde el H6, el administrador designado | Traspaso formal en el PDT 1.6.3 y cambio de contraseñas al traspasar |
| **Sensible** (Ley 25.326) | Certificados médicos de justificaciones, datos de salud | Almacenamiento seguro del SAU (PDT 1.4.4.A03) | Alumno autor, docente de la comisión y administrador (RS-13) | Consentimiento explícito (RS-12), HTTPS, control de roles y registro de quién accede |

**Ante un incidente de seguridad** (acceso indebido, fuga o pérdida de datos):

1. Quien lo detecta avisa a JV y se registra un issue en Jira con la etiqueta *urgente*.
2. Se contiene el incidente (revocar accesos, cambiar credenciales) y se evalúa qué datos y qué usuarios fueron afectados.
3. Se informa al Sponsor y se documenta la naturaleza del incidente, los datos y usuarios afectados y las medidas tomadas, el contenido que la Resolución AAIP 47/2018 recomienda para notificar un incidente.
4. Se registra como problema resuelto y lección aprendida.

---

*Fuente: [Confluence – Gestión de conocimiento](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/21430276)*
