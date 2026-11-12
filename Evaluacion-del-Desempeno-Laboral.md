# Evaluación del Desempeño Laboral – Equipo SAU

# Formato de evaluación del desempeño laboral del equipo de proyecto – Sistema de Control de Asistencia UNViMe (SAU)

| Proyecto | Sistema de Control de Asistencia UNViMe (SAU) – Asistencia por QR y NFC |
| --- | --- |
| Institución / Patrocinador | Universidad Nacional de Villa Mercedes (UNVIME) – Secretaría de Innovación y Articulación Tecnológica (Lic. Matías Omar Muñoz) |
| Período de evaluación | 21/08/2026 al 27/10/2026 (Hitos H1 a H4) |
| Fecha de evaluación | 27/10/2026 |
| Evaluador | Julio Villegas (Director de Proyecto) evalúa al equipo de desarrollo. El Lic. Matías Omar Muñoz (Sponsor) evalúa al Director de Proyecto. |

**Instrucciones:** teniendo en cuenta el logro de los objetivos alcanzados y el nivel de ejecución de los indicadores de este formato, califique así: (a) lea detenidamente la definición de cada indicador; (b) determine el grado que refleje con mayor proximidad el desempeño del integrante; (c) escriba en la casilla una X, de acuerdo con el grado de valoración elegido.

## Clave de calificación

| Valor | Significado |
| --- | --- |
| 1 | No cumple con los requisitos del puesto. |
| 2 | Necesita mejorar con la mayoría de los requisitos del puesto. |
| 3 | Cumple con la mayoría de los requisitos del puesto. |
| 4 | Cumple con todos los requisitos del puesto. |
| 5 | Excede con los requisitos del puesto. |

## Personal y roles

### Equipo de proyecto

| Integrante | Rol | Responsabilidades principales | Tarifa |
| --- | --- | --- | --- |
| Julio Villegas (JV) | Director de Proyecto / Arquitecto | Define arquitectura, tecnologías y patrones de diseño. Asigna tareas y prioridades, redacta los informes quincenales, evalúa cambios y los eleva al Sponsor. Participa en las vistas base. | US$ 15/h |
| Francisco Blason (FB) | Desarrollador | Autenticación, middleware de roles (RBAC), vistas base, frontend de cámara, API de geofencing, anti-spoofing, carga de adjuntos, panel de revisión y archivo seguro de justificaciones. | US$ 10/h |
| Matías Aspilcueta (MA) | Desarrollador / Analista | Autenticación, middleware de roles, frontend de cámara, API de geofencing, anti-spoofing, módulo de justificaciones, SQL optimizado, exportación y alertas por mail. | US$ 10/h |
| Valentín Nolasco (VN) | Desarrollador / QA | Vista de docentes y backend de excepciones (registro manual de contingencia), apoyo en API de geofencing y pruebas de campo, SQL optimizado, exportación y alertas por mail. | US$ 10/h |

### Roles del sistema y partes interesadas

| Rol | Quién lo ejerce | Funciones |
| --- | --- | --- |
| Sponsor | Lic. Matías Omar Muñoz – Secretaría de Innovación y Articulación Tecnológica (UNVIME) | Autoriza el inicio y los recursos, aprueba cambios de alcance o presupuesto superiores al 10 % y firma el Acta de Aceptación Definitiva. |
| Administrador del sistema | Equipo de desarrollo durante la implementación y las pruebas; personal designado por la Secretaría desde el Hito H6. | Gestión de usuarios, parámetros generales y métricas institucionales. |
| Docente / Supervisor | Cuerpo docente de la UNVIME | Habilita las sesiones de fichado QR/NFC por clase, registra manualmente a alumnos sin dispositivo móvil y revisa, aprueba o rechaza justificaciones. |
| Alumno | Alumnado de la UNVIME | Registra su asistencia escaneando el código habilitado por el docente (validado por geolocalización) y carga justificaciones. |

## Evaluación individual

### 1. Julio Villegas – Director de Proyecto / Arquitecto

| Criterio de evaluación | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 1. INICIATIVA |  |  |  |  |  |
| 1.1 ¿Necesita supervisión frecuente para realizar sus labores? |  |  |  |  | **X** |
| 1.2 ¿Realiza su trabajo sin necesidad de ayuda de otra persona? |  |  |  | **X** |  |
| 1.3 ¿Considera que puede tomar decisiones por sí solo? |  |  |  |  | **X** |
| 1.4 ¿Considera que sus aportes son esenciales para el desarrollo del proyecto? |  |  |  |  | **X** |
| 1.5 ¿Es innovador a la hora de toma de decisiones? |  |  |  |  | **X** |
| 2. COMPROMISO INSTITUCIONAL |  |  |  |  |  |
| 2.1 ¿Adquiere compromiso con sus labores? |  |  |  |  | **X** |
| 2.2 ¿Cumple con los plazos del cronograma de hitos y con la dedicación semanal comprometida? |  |  |  | **X** |  |
| 2.3 ¿Se identifica con los valores de la institución? |  |  |  |  | **X** |
| 2.4 ¿Posee iniciativa? |  |  |  |  | **X** |
| 2.5 ¿Fomenta el trabajo en equipo? |  |  |  | **X** |  |
| 3. DESEMPEÑO LABORAL |  |  |  |  |  |
| 3.1 ¿Demuestra efectividad ante la demanda de un servicio? |  |  |  |  | **X** |
| 3.2 ¿Utiliza los recursos de la mejor manera? |  |  |  | **X** |  |
| 3.3 ¿No tiene problemas a la hora de acatar órdenes? |  |  |  | **X** |  |
| 3.4 ¿Tiene la capacidad para resolver cualquier problema que se le presente? |  |  |  |  | **X** |
| 3.5 ¿Es puntual a la hora de brindar la información? |  |  |  | **X** |  |
| Puntaje total / promedio | **69 / 75 – Promedio 4,60** (Iniciativa 24 · Compromiso 23 · Desempeño 22) |  |  |  |  |

**Observaciones del evaluador (Lic. Matías Omar Muñoz):** lidera la arquitectura, el cronograma y la comunicación con el Sponsor, con informes quincenales y control de cambios. Como oportunidad de mejora, conviene delegar más tareas técnicas para evitar la sobrecarga de un único integrante.

### 2. Francisco Blason – Desarrollador

| Criterio de evaluación | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 1. INICIATIVA |  |  |  |  |  |
| 1.1 ¿Necesita supervisión frecuente para realizar sus labores? |  |  |  | **X** |  |
| 1.2 ¿Realiza su trabajo sin necesidad de ayuda de otra persona? |  |  |  | **X** |  |
| 1.3 ¿Considera que puede tomar decisiones por sí solo? |  |  |  | **X** |  |
| 1.4 ¿Considera que sus aportes son esenciales para el desarrollo del proyecto? |  |  |  | **X** |  |
| 1.5 ¿Es innovador a la hora de toma de decisiones? |  |  | **X** |  |  |
| 2. COMPROMISO INSTITUCIONAL |  |  |  |  |  |
| 2.1 ¿Adquiere compromiso con sus labores? |  |  |  |  | **X** |
| 2.2 ¿Cumple con los plazos del cronograma de hitos y con la dedicación semanal comprometida? |  |  |  | **X** |  |
| 2.3 ¿Se identifica con los valores de la institución? |  |  |  | **X** |  |
| 2.4 ¿Posee iniciativa? |  |  |  | **X** |  |
| 2.5 ¿Fomenta el trabajo en equipo? |  |  |  |  | **X** |
| 3. DESEMPEÑO LABORAL |  |  |  |  |  |
| 3.1 ¿Demuestra efectividad ante la demanda de un servicio? |  |  |  | **X** |  |
| 3.2 ¿Utiliza los recursos de la mejor manera? |  |  |  | **X** |  |
| 3.3 ¿No tiene problemas a la hora de acatar órdenes? |  |  |  |  | **X** |
| 3.4 ¿Tiene la capacidad para resolver cualquier problema que se le presente? |  |  |  | **X** |  |
| 3.5 ¿Es puntual a la hora de brindar la información? |  |  |  | **X** |  |
| Puntaje total / promedio | **62 / 75 – Promedio 4,13** (Iniciativa 19 · Compromiso 22 · Desempeño 21) |  |  |  |  |

**Observaciones del evaluador (Julio Villegas):** sólido en autenticación, control de acceso y geofencing, con muy buena disposición al trabajo en equipo. Se recomienda fortalecer la toma de decisiones propuestas de forma autónoma y la innovación en las soluciones anti-spoofing.

### 3. Matías Aspilcueta – Desarrollador / Analista

| Criterio de evaluación | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 1. INICIATIVA |  |  |  |  |  |
| 1.1 ¿Necesita supervisión frecuente para realizar sus labores? |  |  |  | **X** |  |
| 1.2 ¿Realiza su trabajo sin necesidad de ayuda de otra persona? |  |  |  |  | **X** |
| 1.3 ¿Considera que puede tomar decisiones por sí solo? |  |  |  | **X** |  |
| 1.4 ¿Considera que sus aportes son esenciales para el desarrollo del proyecto? |  |  |  |  | **X** |
| 1.5 ¿Es innovador a la hora de toma de decisiones? |  |  |  | **X** |  |
| 2. COMPROMISO INSTITUCIONAL |  |  |  |  |  |
| 2.1 ¿Adquiere compromiso con sus labores? |  |  |  |  | **X** |
| 2.2 ¿Cumple con los plazos del cronograma de hitos y con la dedicación semanal comprometida? |  |  |  | **X** |  |
| 2.3 ¿Se identifica con los valores de la institución? |  |  |  |  | **X** |
| 2.4 ¿Posee iniciativa? |  |  |  |  | **X** |
| 2.5 ¿Fomenta el trabajo en equipo? |  |  |  | **X** |  |
| 3. DESEMPEÑO LABORAL |  |  |  |  |  |
| 3.1 ¿Demuestra efectividad ante la demanda de un servicio? |  |  |  | **X** |  |
| 3.2 ¿Utiliza los recursos de la mejor manera? |  |  |  |  | **X** |
| 3.3 ¿No tiene problemas a la hora de acatar órdenes? |  |  |  | **X** |  |
| 3.4 ¿Tiene la capacidad para resolver cualquier problema que se le presente? |  |  |  | **X** |  |
| 3.5 ¿Es puntual a la hora de brindar la información? |  |  |  |  | **X** |
| Puntaje total / promedio | **67 / 75 – Promedio 4,47** (Iniciativa 22 · Compromiso 23 · Desempeño 22) |  |  |  |  |

**Observaciones del evaluador (Julio Villegas):** combina el análisis de requisitos con el desarrollo del módulo de fichado, justificaciones y reportes. Se destaca por su autonomía y la puntualidad en la entrega de información. Se sugiere equilibrar la carga entre módulos para no concentrar conocimiento en una sola persona.

### 4. Valentín Nolasco – Desarrollador / QA

| Criterio de evaluación | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 1. INICIATIVA |  |  |  |  |  |
| 1.1 ¿Necesita supervisión frecuente para realizar sus labores? |  |  |  | **X** |  |
| 1.2 ¿Realiza su trabajo sin necesidad de ayuda de otra persona? |  |  |  | **X** |  |
| 1.3 ¿Considera que puede tomar decisiones por sí solo? |  |  | **X** |  |  |
| 1.4 ¿Considera que sus aportes son esenciales para el desarrollo del proyecto? |  |  |  | **X** |  |
| 1.5 ¿Es innovador a la hora de toma de decisiones? |  |  |  | **X** |  |
| 2. COMPROMISO INSTITUCIONAL |  |  |  |  |  |
| 2.1 ¿Adquiere compromiso con sus labores? |  |  |  | **X** |  |
| 2.2 ¿Cumple con los plazos del cronograma de hitos y con la dedicación semanal comprometida? |  |  |  |  | **X** |
| 2.3 ¿Se identifica con los valores de la institución? |  |  |  | **X** |  |
| 2.4 ¿Posee iniciativa? |  |  |  | **X** |  |
| 2.5 ¿Fomenta el trabajo en equipo? |  |  |  | **X** |  |
| 3. DESEMPEÑO LABORAL |  |  |  |  |  |
| 3.1 ¿Demuestra efectividad ante la demanda de un servicio? |  |  |  | **X** |  |
| 3.2 ¿Utiliza los recursos de la mejor manera? |  |  |  | **X** |  |
| 3.3 ¿No tiene problemas a la hora de acatar órdenes? |  |  |  |  | **X** |
| 3.4 ¿Tiene la capacidad para resolver cualquier problema que se le presente? |  |  |  | **X** |  |
| 3.5 ¿Es puntual a la hora de brindar la información? |  |  |  |  | **X** |
| Puntaje total / promedio | **62 / 75 – Promedio 4,13** (Iniciativa 19 · Compromiso 21 · Desempeño 22) |  |  |  |  |

**Observaciones del evaluador (Julio Villegas):** responsable del módulo de contingencia docente y de las pruebas de campo del geofencing, con muy buena puntualidad y cumplimiento de órdenes. Se recomienda desarrollar mayor autonomía en la toma de decisiones técnicas.

## Resumen comparativo

| Integrante | Rol | Iniciativa (25) | Compromiso (25) | Desempeño (25) | Total (75) | Promedio | Nivel |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Julio Villegas | Director de Proyecto / Arquitecto | 24 | 23 | 22 | **69** | 4,60 | Excede los requisitos |
| Matías Aspilcueta | Desarrollador / Analista | 22 | 23 | 22 | **67** | 4,47 | Cumple todos los requisitos |
| Francisco Blason | Desarrollador | 19 | 22 | 21 | **62** | 4,13 | Cumple todos los requisitos |
| Valentín Nolasco | Desarrollador / QA | 19 | 21 | 22 | **62** | 4,13 | Cumple todos los requisitos |

## Evaluaciones complementarias (360°)

### A. Autoevaluación del integrante

Cada integrante se califica a sí mismo con los mismos 15 criterios de la evaluación individual.

| Criterio de evaluación | JV | FB | MA | VN |
| --- | --- | --- | --- | --- |
| 1. INICIATIVA |  |  |  |  |
| 1.1 ¿Necesita supervisión frecuente para realizar sus labores? | 4 | 4 | 4 | 4 |
| 1.2 ¿Realiza su trabajo sin necesidad de ayuda de otra persona? | 4 | 4 | 4 | 4 |
| 1.3 ¿Considera que puede tomar decisiones por sí solo? | 5 | 4 | 4 | 4 |
| 1.4 ¿Considera que sus aportes son esenciales para el desarrollo del proyecto? | 5 | 5 | 5 | 4 |
| 1.5 ¿Es innovador a la hora de toma de decisiones? | 4 | 4 | 4 | 4 |
| 2. COMPROMISO INSTITUCIONAL |  |  |  |  |
| 2.1 ¿Adquiere compromiso con sus labores? | 5 | 5 | 5 | 4 |
| 2.2 ¿Cumple con los plazos del cronograma de hitos y con la dedicación semanal comprometida? | 4 | 4 | 4 | 5 |
| 2.3 ¿Se identifica con los valores de la institución? | 5 | 4 | 4 | 4 |
| 2.4 ¿Posee iniciativa? | 5 | 4 | 5 | 4 |
| 2.5 ¿Fomenta el trabajo en equipo? | 4 | 5 | 4 | 4 |
| 3. DESEMPEÑO LABORAL |  |  |  |  |
| 3.1 ¿Demuestra efectividad ante la demanda de un servicio? | 5 | 4 | 4 | 4 |
| 3.2 ¿Utiliza los recursos de la mejor manera? | 4 | 4 | 4 | 4 |
| 3.3 ¿No tiene problemas a la hora de acatar órdenes? | 4 | 4 | 4 | 4 |
| 3.4 ¿Tiene la capacidad para resolver cualquier problema que se le presente? | 5 | 4 | 4 | 4 |
| 3.5 ¿Es puntual a la hora de brindar la información? | 4 | 4 | 5 | 5 |
| Total (75) y promedio | **67 – 4,47** | **63 – 4,20** | **64 – 4,27** | **62 – 4,13** |

| Integrante | Comentario de autoevaluación (hipotético) |
| --- | --- |
| Julio Villegas | Cumplí con la coordinación y los informes quincenales. Reconozco que concentré decisiones técnicas y que debo delegar más. |
| Francisco Blason | Avancé bien en autenticación y geofencing. Quiero proponer más soluciones propias en anti-spoofing sin esperar indicaciones. |
| Matías Aspilcueta | Mantuve el ritmo en fichado y justificaciones. Debo documentar mejor lo que hago para que otros puedan continuarlo. |
| Valentín Nolasco | Cumplí los plazos del módulo de contingencia. Necesito ganar confianza para decidir por mi cuenta en lo técnico. |

### B. Evaluación de integrantes del equipo (coevaluación de pares)

Cada integrante califica a sus tres compañeros en cuatro dimensiones, con la misma escala del 1 al 5. Las filas en negrita son el promedio recibido por cada evaluado.

| Evaluado | Evaluador | Iniciativa | Compromiso | Desempeño laboral | Colaboración y comunicación | Promedio |
| --- | --- | --- | --- | --- | --- | --- |
| Julio Villegas | FB | 5 | 5 | 4 | 4 | 4,50 |
| MA | 5 | 4 | 5 | 4 | 4,50 |  |
| VN | 4 | 5 | 4 | 5 | 4,50 |  |
| **Promedio recibido** | **4,67** | **4,67** | **4,33** | **4,33** | **4,50** |  |
| Francisco Blason | JV | 4 | 5 | 4 | 5 | 4,50 |
| MA | 4 | 5 | 4 | 5 | 4,50 |  |
| VN | 4 | 4 | 4 | 4 | 4,00 |  |
| **Promedio recibido** | **4,00** | **4,67** | **4,00** | **4,67** | **4,33** |  |
| Matías Aspilcueta | JV | 5 | 5 | 5 | 4 | 4,75 |
| FB | 4 | 5 | 4 | 5 | 4,50 |  |
| VN | 5 | 4 | 5 | 4 | 4,50 |  |
| **Promedio recibido** | **4,67** | **4,67** | **4,67** | **4,33** | **4,58** |  |
| Valentín Nolasco | JV | 4 | 4 | 5 | 4 | 4,25 |
| FB | 4 | 5 | 4 | 4 | 4,25 |  |
| MA | 3 | 4 | 5 | 4 | 4,00 |  |
| **Promedio recibido** | **3,67** | **4,33** | **4,67** | **4,00** | **4,17** |  |

**Comentarios de pares (hipotéticos):** a Julio se le reconoce la claridad en la coordinación. A Francisco se le valora la colaboración y se le sugiere proponer ideas con más frecuencia. A Matías se le destaca la autonomía y se le pide compartir más su conocimiento. A Valentín se le reconoce la calidad de las pruebas y se le sugiere tomar más decisiones técnicas.

### C. Evaluación del cliente

**Evaluador:** Lic. Matías Omar Muñoz, Secretaría de Innovación y Articulación Tecnológica (Sponsor). Evalúa al equipo en conjunto, por los hitos H1 a H4. La valoración de su desempeño individual sobre el Director de Proyecto está en la sección "Evaluación individual".

| Criterio | Valoración (1 a 5) | Observación (hipotética) |
| --- | --- | --- |
| Cumplimiento de los hitos H1 a H4 | 4 | Los hitos se cumplieron con desvíos menores a una semana. |
| Calidad y completitud de los entregables (Acta, SRS, EDT, módulos) | 4 | La documentación es clara y coherente entre sí. |
| Cumplimiento de los requisitos y criterios de aceptación | 4 | Los módulos cumplen lo pactado. Quedan por validar en las pruebas de aceptación (H5). |
| Comunicación e informes quincenales | 5 | Los informes llegaron en los días 15 y 30 con la información necesaria. |
| Gestión de cambios y riesgos | 4 | Los cambios se elevaron a tiempo. Conviene reportar los riesgos con más anticipación. |
| Control del presupuesto (desvío máximo del 10 %) | 5 | No hay desvíos que requieran aprobación del Sponsor. |
| Disposición a incorporar observaciones | 4 | Las observaciones se resolvieron dentro del plazo de 5 días hábiles. |
| Satisfacción general con el servicio | 4 | Satisfecho con el avance. Espera ver el sistema funcionando con docentes y alumnos reales. |
| Total (40) y promedio | **34 / 40 – Promedio 4,25** |  |

### D. Evaluación del responsable del servicio / PMO

**Evaluador:** Julio Villegas, Director de Proyecto, que cumple el rol de responsable del servicio y de la oficina de gestión (PMO). Su evaluación de cada integrante está en la sección "Evaluación individual" (puntajes de 62, 67 y 62 sobre 75 para Francisco, Matías y Valentín). Aquí se agrega su visión del equipo y de la gestión del servicio.

| Indicador de gestión | Valoración (1 a 5) | Observación (hipotética) |
| --- | --- | --- |
| Avance respecto del cronograma de hitos | 4 | H1 a H4 cumplidos. Algunas actividades del H3 se solaparon por la carga de la cursada. |
| Cumplimiento de los informes quincenales | 5 | Todos los informes se enviaron en fecha. |
| Gestión de riesgos | 4 | Se mantiene el registro actualizado. Se recomienda sumar la revisión semanal. |
| Control de costos y horas | 5 | Las horas consumidas se mantienen dentro de lo estimado. |
| Calidad de la documentación y trazabilidad (Jira y Confluence) | 4 | La documentación está enlazada con la EDT y las tareas de Jira. |
| Distribución de la carga y del conocimiento en el equipo | 3 | Hay módulos concentrados en una o dos personas. Se recomienda rotar tareas. |
| Total (30) y promedio | **25 / 30 – Promedio 4,17** |  |

### E. Resumen de la evaluación 360°

Promedio de las tres evaluaciones individuales: autoevaluación, coevaluación de pares y evaluación del Director (o del Sponsor, en el caso de Julio Villegas). La evaluación del cliente y la del PMO valoran al equipo y al servicio, por eso no se promedian por persona.

| Integrante | Autoevaluación | Coevaluación de pares | Evaluación del Director / Sponsor | Promedio 360° |
| --- | --- | --- | --- | --- |
| Julio Villegas | 4,47 | 4,50 | 4,60 | **4,52** |
| Francisco Blason | 4,20 | 4,33 | 4,13 | **4,22** |
| Matías Aspilcueta | 4,27 | 4,58 | 4,47 | **4,44** |
| Valentín Nolasco | 4,13 | 4,17 | 4,13 | **4,14** |

| Evaluación del servicio | Promedio |
| --- | --- |
| Cliente (Sponsor) sobre el equipo | **4,25** |
| PMO (Director de Proyecto) sobre la gestión | **4,17** |

## Firmas

| Evaluador | Firma | Fecha |
| --- | --- | --- |
| Julio Villegas – Director de Proyecto |  | 27/10/2026 |
| Lic. Matías Omar Muñoz – Sponsor |  | 27/10/2026 |

---

*Fuente: [Confluence – Evaluación del Desempeño Laboral – Equipo SAU](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/23396353)*
