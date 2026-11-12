# Matriz de Competencia y Plan de Mejora

**Navegación:** [Acta (TP2)](Acta-de-Constitucion-del-Proyecto) · [EDT/WBS (TP5)](Diagrama-EDT-WBS) · [Actividades (TP8)](Identificacion-y-Secuenciamiento-de-Actividades) · [Matriz de riesgo](Matriz-de-Riesgo) · [Matriz de tiempo](Matriz-de-Tiempo) · [Matriz de costo](Matriz-de-Costo) · [Matriz de adquisiciones](Matriz-de-Adquisicion) · [Gestión de cambios](Gestion-de-Cambios) · **TP ISII-011 Matriz de competencia** · [TP ISII-012 Calidad](Calidad-del-Producto-y-del-Servicio)

| **CONTROL DE VERSIONES** |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | VN | JV | JV | 23 Oct 2026 | Versión original |

# MATRIZ DE COMPETENCIA Y PLAN DE MEJORA

| NOMBRE DEL PROYECTO | SIGLAS DEL PROYECTO | PRÁCTICO |
| --- | --- | --- |
| Sistema de Control de Asistencia UNViMe | SAU | ISII-011-26 — Ingeniería de Software II, Gestión de Proyectos |

**Alumno:** Valentín Nolasco · **Grupo:** Julio Villegas · Francisco Blason · Matías Aspilcueta · Valentín Nolasco · **Fecha de evaluación:** 01 Oct 2026 (en curso el Hito H3)

La matriz identifica **7 brechas de competencia en el equipo y 2 en roles externos**. El Plan de Mejora las cierra con **15 h de formación (US$ 165)**, imputadas a la reserva de formación de 15 h que declara el [EDT](Diagrama-EDT-WBS).

## Relación con los demás documentos del proyecto

| Documento | Qué toma este TP | Qué aporta este TP |
| --- | --- | --- |
| [Acta de Constitución (TP2)](Acta-de-Constitucion-del-Proyecto) | Roles, autoridad del Director y equipo (puntos 1 y 12) | Competencia requerida para cada rol del Acta |
| [EDT/WBS (TP5)](Diagrama-EDT-WBS) | Responsables y fechas de cada PDT; total de 465 h sobre 480 h | Usa la reserva de formación de 15 h que declara el EDT (465 h de paquetes sobre 480 h) |
| [Actividades (TP8)](Identificacion-y-Secuenciamiento-de-Actividades) | Responsables de cada actividad de las ramas 1.1 y 1.4 | Brechas por persona en las actividades que tiene asignadas |
| [Matriz de riesgo](Matriz-de-Riesgo) | R02 a R08 y sus niveles | Prioridad de cada brecha; las acciones reducen la probabilidad de R04, R05, R06 y R08 |
| [Matriz de tiempo](Matriz-de-Tiempo) | Planes de contingencia de R05 (sumar a VN) y R06 (guía rápida) | A10 reutiliza el plan de R05 y A09 la guía de R06 |
| [Matriz de costo](Matriz-de-Costo) | Tarifas (JV US$ 15/h; FB, MA y VN US$ 10/h) y reserva de US$ 284 | Costo del plan (US$ 165); A12 se pagaría con la reserva |
| [Matriz de adquisiciones](Matriz-de-Adquisicion) | El VPS se selecciona el 30/10/2026 | Por eso A05 ensaya el despliegue en una máquina virtual local |
| [Gestión de cambios](Gestion-de-Cambios) | Roles (VN Inspector de Calidad, MA Asistente) y tipos de cambio | A12 se trata como acción correctiva con cargo a la reserva |
| [Comunicaciones](Comunicaciones-y-Partes-Interesadas) | Docente responsable de la cátedra como interesado | A04: tutoría del Director con ese docente |
| [TP ISII-012 Calidad](Calidad-del-Producto-y-del-Servicio) | — | Evidencia para la cláusula 7 de ISO 20000-1 y para la Transición de ISO 12207 (A05, A08, A09) |

## Alcance y criterios de evaluación

Se evalúan las 6 funciones cuyo trabajo afecta el desempeño y la eficacia del proyecto: los 4 integrantes del equipo y 2 roles externos que operan el sistema. El Sponsor (Lic. Matías O. Muñoz) queda fuera porque su función es de autoridad, no de ejecución.

| Rol | Persona | Trabajo que afecta al proyecto (PDT del EDT) |
| --- | --- | --- |
| Director de Proyecto / Arquitecto | Julio Villegas (JV) | 1.1 Gestión, 1.3.1 Arquitectura, 1.6.1 Infraestructura, 1.6.3 Transferencia |
| Desarrollador (backend, seguridad e infraestructura) | Francisco Blason (FB) | 1.3.2 Modelo ER, 1.3.3 Prototipos, 1.4.1, 1.4.2, 1.4.4, 1.6.1 |
| Desarrollador / Analista y Asistente de Gestión | Matías Aspilcueta (MA) | 1.2.1 SRS, 1.4.1, 1.4.2, 1.4.4, 1.4.5, 1.6.2 Manuales, solicitudes de cambio |
| Desarrollador / QA e Inspector de Calidad | Valentín Nolasco (VN) | 1.2.1 SRS, 1.4.2 pruebas de geofencing, 1.4.3 Contingencia, 1.4.5 Reportes, 1.5.1 QA, 1.5.3 Bugs |
| Administrador del Sistema (externo) | Personal designado por la Secretaría | Operación posterior al Hito H6 (RTP-03) |
| Docente usuario (externo) | Docentes de las comisiones piloto | Habilitar sesiones QR, registro manual y revisión de justificaciones |

**Escala de nivel (0 a 4):** 0 = no posee · 1 = básico, necesita guía constante · 2 = intermedio, la aplica con supervisión · 3 = competente, la aplica de forma autónoma · 4 = experto, puede enseñarla. En Educación, el nivel 3 equivale a estudiante avanzado (llegando a 4.º año o más) de Ingeniería en Sistemas de Información, o técnico/analista recibido.

**Método:** autoevaluación de cada integrante, validada por JV contra evidencia (TPs en Confluence, commits y Pull Requests en GitHub, tareas en Jira). **Brecha = Requerido − Actual.** Toda brecha de 1 o más exige una acción; si la competencia está ligada a un riesgo de nivel Medio o superior, la prioridad es Alta; si no, es Media.

## 1. Competencia necesaria por rol (cuatro pilares)

| Rol | Educación | Formación | Habilidades | Experiencia |
| --- | --- | --- | --- | --- |
| Director / Arquitecto (JV) | Estudiante avanzado de Ing. en Sistemas, con Ingeniería de Software y Bases de Datos aprobadas | Gestión de proyectos (PMBOK); seguridad web (OWASP Top 10); Ley N.º 25.326 | Liderazgo y negociación con el Sponsor; arquitectura en capas y API REST; administración de VPS Linux | Al menos 1 proyecto web full-stack previo; coordinación de un equipo; despliegue a producción |
| Desarrollador backend, seguridad e infraestructura (FB) | Estudiante avanzado de Ing. en Sistemas | Node.js/Express y PostgreSQL; OWASP Top 10; Ley N.º 25.326 (datos de salud) | Backend y SQL; frontend móvil (cámara, Geolocation API); geofencing y anti-spoofing; Linux, SSL y DNS | Proyecto web previo; despliegue en servidor propio |
| Desarrollador / Analista (MA) | Estudiante avanzado de Ing. en Sistemas | Ingeniería de requisitos (ISO 29148); stack del proyecto; OWASP; Ley N.º 25.326 | Redacción técnica (SRS, manuales); backend; frontend móvil; geofencing | Proyecto web previo; relevamiento con usuarios |
| Desarrollador / QA e Inspector de Calidad (VN) | Estudiante avanzado de Ing. en Sistemas | Testing de software (técnicas, carga, aceptación); Ley N.º 25.326 | Pruebas unitarias, de integración y de carga (JMeter); optimización de consultas PostgreSQL; exportación PDF/Excel | Proyecto web previo; evaluación de usabilidad con usuarios (UAT, SUS) |

## Matriz de competencias del equipo

Cada celda indica **Requerido / Actual**; en negrita, las 20 celdas con brecha (6 en FB, 5 en JV, 5 en VN y 4 en MA). "—" significa que el rol no la requiere.

| Pilar | Cód. | Competencia | JV | FB | MA | VN |
| --- | --- | --- | --- | --- | --- | --- |
| Educación | E1 | Estudios de grado en Sistemas (estudiante avanzado) | 3 / 3 | 3 / 3 | 3 / 3 | 3 / 3 |
| Formación | F1 | Gestión de proyectos (PMBOK) | **3 / 2** | 1 / 2 | 2 / 2 | 2 / 2 |
| Formación | F2 | Seguridad de aplicaciones web (OWASP Top 10, RBAC) | 3 / 3 | **3 / 2** | **3 / 2** | 2 / 2 |
| Formación | F3 | Protección de datos personales (Ley N.º 25.326) | **2 / 1** | **3 / 1** | **3 / 1** | **2 / 1** |
| Formación | F4 | Testing de software (técnicas, carga, aceptación) | 2 / 2 | 2 / 2 | 2 / 2 | **3 / 2** |
| Formación | F5 | Stack del proyecto (Node.js/Express, PostgreSQL, Tailwind) | 3 / 3 | 3 / 3 | 3 / 3 | 3 / 3 |
| Habilidades | H1 | Liderazgo, comunicación y negociación con el Sponsor | **3 / 2** | 1 / 2 | 2 / 2 | 2 / 2 |
| Habilidades | H2 | Arquitectura en capas y diseño de API REST | 3 / 3 | 2 / 2 | 2 / 2 | 2 / 2 |
| Habilidades | H3 | Desarrollo backend y SQL | 2 / 3 | 3 / 3 | 3 / 3 | 3 / 3 |
| Habilidades | H4 | Frontend móvil (cámara, Geolocation API) | — | **3 / 2** | **3 / 2** | 2 / 2 |
| Habilidades | H5 | Geofencing y anti-spoofing (distancia, precisión, saltos imposibles) | 2 / 2 | **3 / 1** | **3 / 1** | 1 / 1 |
| Habilidades | H6 | Optimización de consultas e índices PostgreSQL | 2 / 2 | 2 / 2 | 2 / 2 | **3 / 2** |
| Habilidades | H7 | Pruebas unitarias, de integración y de carga (JMeter) | 2 / 2 | 2 / 2 | 2 / 2 | **3 / 2** |
| Habilidades | H8 | Redacción técnica (SRS ISO 29148, manuales) | 3 / 3 | 2 / 2 | 3 / 3 | 3 / 3 |
| Habilidades | H9 | Administración de VPS Linux, SSL y DNS | **3 / 2** | **3 / 1** | — | — |
| Habilidades | H10 | Jira, Confluence y Git/GitHub | 3 / 3 | 3 / 3 | 3 / 3 | 3 / 3 |
| Experiencia | X1 | Proyecto web full-stack previo | 3 / 3 | 2 / 2 | 2 / 2 | 2 / 2 |
| Experiencia | X2 | Coordinación de equipos de desarrollo | **3 / 1** | — | — | — |
| Experiencia | X3 | Despliegue de un sistema en producción | 2 / 2 | **2 / 1** | — | — |
| Experiencia | X4 | Evaluación de usabilidad con usuarios (UAT, SUS) | 1 / 1 | — | 1 / 1 | **3 / 1** |
|  |  | **Celdas con brecha** | **5** | **6** | **4** | **5** |

Los niveles "Actual" salen de la autoevaluación del 01/10/2026 y se confirman con la evidencia de cada integrante.

## Matriz de competencias de roles externos

Los dos roles externos parten de nivel 0 en el uso del SAU porque el sistema es nuevo; su competencia condiciona la UAT (RC-04) y la operación posterior al H6 (RTP-03).

| Rol | Pilar | Competencia | Requerido | Actual |
| --- | --- | --- | --- | --- |
| Administrador designado | Educación | Técnico/analista en sistemas o experiencia equivalente | 3 | A determinar: la persona aún no fue designada |
| Administrador designado | Formación | Ley N.º 25.326 y política de acceso por roles | 2 | A determinar |
| Administrador designado | Habilidades | Alta, baja y edición de usuarios y roles; parámetros de geofencing | 3 | 0 |
| Administrador designado | Habilidades | Verificación de respaldos de la base de datos en el VPS | 2 | 0 |
| Administrador designado | Experiencia | Operación de un sistema web institucional | 2 | A determinar |
| Docente usuario | Habilidades | Habilitar la sesión QR en menos de 10 s (StR-04) | 2 | 0 |
| Docente usuario | Habilidades | Registro manual de contingencia (StR-05) | 2 | 0 |
| Docente usuario | Habilidades | Revisión y aprobación de justificaciones (StR-06) | 2 | 0 |
| Docente usuario | Formación | Confidencialidad de datos de salud en certificados médicos | 2 | 1 |

Educación y experiencia del docente no se evalúan: su competencia profesional está acreditada por la UNViMe y el sistema solo exige saber operarlo.

## Brechas detectadas

Las 20 celdas con brecha se agrupan en 7 brechas del equipo y 2 de roles externos. La más urgente es B01 (geofencing), ligada al riesgo [R05 – Muy alto 16](Matriz-de-Riesgo) y necesaria antes del cierre del H3 (09 Oct 2026).

| Brecha | Competencias | Personas | Riesgo o requisito afectado | Se necesita en | Prioridad |
| --- | --- | --- | --- | --- | --- |
| B01 Geofencing, anti-spoofing y frontend móvil | H4, H5 | FB, MA | R05 (Muy alto 16); RS-02, RC-02 | 1.4.2 — hasta 09/10/2026 | ALTA |
| B02 Pruebas de carga | F4, H7 | VN | RS-06 (300 solicitudes/min, < 2 s) | 1.5.1 — desde 10/10/2026 | MEDIA |
| B03 Protección de datos y seguridad web | F2, F3 | JV, FB, MA, VN | R04 (Medio 8); BR-02, RC-03 | 1.4.4 — desde 10/10/2026 | ALTA |
| B04 Dirección de proyectos | F1, H1, X2 | JV | R02 (Medio 6), R03 (Medio 9); RP-01 a RP-04 | Todo el proyecto | ALTA |
| B05 Infraestructura y despliegue | H9, X3 | FB, JV | RS-08 (99 % de uptime) | 1.6.1 — 07/11 al 10/11/2026 | MEDIA |
| B06 Evaluación de usabilidad (UAT, SUS) | F4, X4 | VN | RC-04 (85 %, SUS ≥ 70) | 1.5.2 — desde 31/10/2026 | MEDIA |
| B07 Optimización de consultas | H6 | VN | R08 (Medio 8); RS-09 (< 5 s) | 1.4.5 — desde 10/10/2026 | ALTA |
| B08 Operación del panel de administración | Habilidades del administrador | Administrador designado | RTP-03; StR-13 | 1.6.3 — 11/11 al 13/11/2026 | MEDIA |
| B09 Operación del SAU en clase | Habilidades del docente | Docentes piloto | R06 (Medio 6); StR-04, StR-05 | 1.5.2 — desde 31/10/2026 | ALTA |

B02, B05, B06 y B08 quedan en prioridad Media porque no están ligadas a un riesgo registrado. Igual tienen acción, porque toda brecha de 1 o más la exige.

## 2. Plan de Mejora

El plan cubre las 9 brechas con 9 acciones y prevé 3 acciones condicionales por si alguna no resulta eficaz. Las acciones A01 a A07 suman **15 h y US$ 165**.

| Acción | Brecha | Tipo | Descripción | Responsable | Participan | Inicio | Fin | Horas | Costo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A01 | B01 | Capacitación en el puesto + revisión de código | FB y MA estudian la Geolocation API y la fórmula de Haversine y construyen una prueba de concepto: distancia al centro del campus, umbral de precisión y saltos imposibles. JV revisa el Pull Request en 1 h (diseño y casos de prueba). El desarrollo se imputa a 1.4.2.A02. | FB | MA; JV (revisión) | 01 Oct 2026 | 06 Oct 2026 | 3 | US$ 35 |
| A02 | B02 | Capacitación | Tutorial de Apache JMeter y script de 300 solicitudes/min contra el endpoint de fichado. | VN | — | 10 Oct 2026 | 16 Oct 2026 | 2 | US$ 20 |
| A03 | B03 | Capacitación grupal (autoestudio guiado) | Cada integrante estudia la Ley N.º 25.326 (datos sensibles, consentimiento, seguridad de los datos) y el OWASP Top 10 (control de acceso). En una sesión de 1 h se ponen en común las dudas y la respuesta del área legal de la UNViMe sobre la conservación de certificados médicos. VN organiza la sesión. | VN | JV, FB, MA | 05 Oct 2026 | 09 Oct 2026 | 4 | US$ 45 |
| A04 | B04 | Tutoría | Consulta con el docente de la cátedra en los cierres de H3, H4 y H5: hitos, informes quincenales y registro de riesgos. | JV | Docente de la cátedra | 01 Oct 2026 | 06 Nov 2026 | 1 | US$ 15 |
| A05 | B05 | Capacitación práctica | Ensayo de despliegue en una máquina virtual local con la misma distribución que el VPS (Node.js, PostgreSQL, SSL y DNS), siguiendo un checklist escrito. | FB | JV | 26 Oct 2026 | 05 Nov 2026 | 2 | US$ 20 |
| A06 | B06 | Capacitación | Estudio del cuestionario SUS (10 ítems y fórmula de puntaje) y redacción del protocolo de la UAT, revisado por JV. | VN | JV | 20 Oct 2026 | 30 Oct 2026 | 1 | US$ 10 |
| A07 | B07 | Capacitación + revisión de pares | VN estudia EXPLAIN ANALYZE e índices compuestos en la documentación de PostgreSQL y los aplica a las consultas de reportes. FB, autor del Modelo ER (1.3.2), revisa los cambios en 1 h. | VN | FB (revisión) | 10 Oct 2026 | 14 Oct 2026 | 2 | US$ 20 |
| A08 | B08 | Capacitación de traspaso | Sesión práctica con el administrador designado usando el manual de administrador (1.6.2). | JV | MA | 11 Nov 2026 | 13 Nov 2026 | Incluidas en 1.6.3 | US$ 0 |
| A09 | B09 | Capacitación | Presentación de 30 min a los docentes piloto y guía rápida de una página (la misma del plan de contingencia de R06). | VN | JV | 31 Oct 2026 | 31 Oct 2026 | Incluidas en 1.5.2 | US$ 0 |
| **Total** |  |  |  |  |  |  |  | **15** | **US$ 165** |

Costo = horas × tarifa de la [Matriz de costo](Matriz-de-Costo): US$ 15 la hora de JV y US$ 10 la de FB, MA y VN. Las 15 h se imputan a la reserva de formación que declara el [EDT](Diagrama-EDT-WBS) (465 h de paquetes sobre las 480 h del proyecto).

**Acciones condicionales** (se activan solo si la acción original no resulta eficaz):

| Acción | Tipo | Disparador | Qué se hace |
| --- | --- | --- | --- |
| A10 | Reasignación | A01 no eficaz al 06/10/2026 | VN se suma a la calibración del GPS, como ya prevé el [plan de contingencia de R05](Matriz-de-Tiempo) (12 h). |
| A11 | Reasignación | A05 no eficaz al 05/11/2026 | JV asume la conducción de 1.6.1 y FB pasa a apoyo. |
| A12 | Contratación | A05 y A11 no eficaces | Soporte técnico pago del proveedor o un consultor por horas. Monto a cotizar; se trata como acción correctiva con cargo a la reserva de contingencia (US$ 284), según el [Plan de Gestión de Cambios](Gestion-de-Cambios). |

No se planifica contratación directa porque BR-05 exige priorizar costos bajos.

## Evaluación de la eficacia de las acciones

Una acción es eficaz cuando la persona demuestra la competencia en una tarea real del proyecto, con evidencia verificable, y su nivel "Actual" alcanza el "Requerido". VN, como Inspector de Calidad, verifica; JV aprueba la reevaluación de la matriz. Si una acción no es eficaz, se activa su acción condicional o se registra una nueva.

| Acción | Indicador de eficacia | Meta | Evidencia | Verifica | Fecha | Resultado |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | Casos de geofencing resueltos por la prueba de concepto | 20 de 20 puntos (dentro y fuera de 100 m + 50 m) y prueba de campo con 3 celulares de gama baja | Pull Request revisado por JV; informe de la prueba de campo | VN | 06 Oct 2026 | A COMPLETAR |
| A02 | Prueba de carga ejecutada por VN sin asistencia | 300 solicitudes/min, < 2 s y 0 % de timeouts | Script JMeter en el repositorio; informe de QA (1.5.1) | JV | 16 Oct 2026 | A COMPLETAR |
| A03 | Controles de privacidad y acceso en 1.4.4 | 100 % de accesos cruzados rechazados; envío bloqueado sin consentimiento (RS-12) | Casos de prueba de seguridad en el informe de QA | VN | 27 Oct 2026 | A COMPLETAR |
| A04 | Hitos en fecha e informes enviados | ≥ 90 % de hitos con desvío < 1 semana; 100 % de informes quincenales | Correos a innovacion@unvime.edu.ar; cronograma en Jira | VN | 06 Nov 2026 | A COMPLETAR |
| A05 | Ensayo de despliegue completo por FB | Sistema accesible por HTTPS en la máquina virtual en menos de 4 h, siguiendo el checklist | Checklist firmado; captura del sitio con SSL | JV | 05 Nov 2026 | A COMPLETAR |
| A06 | Protocolo de UAT aprobado y SUS calculado sin errores | Protocolo aprobado antes del 31/10; cálculo verificado en 3 encuestas de prueba | Protocolo en Confluence; planilla de cálculo | JV | 30 Oct 2026 | A COMPLETAR |
| A07 | Consultas de reportes optimizadas por VN | Reporte anual por alumno en < 5 s con el volumen de prueba (RS-09) | EXPLAIN ANALYZE antes y después; Pull Request | FB | 27 Oct 2026 | A COMPLETAR |
| A08 | Tareas de administración realizadas sin ayuda | Alta de un usuario, cambio de rol y cambio del radio de geofencing | Acta de transferencia (1.6.3) | JV | 13 Nov 2026 | A COMPLETAR |
| A09 | Docentes que operan el SAU sin ayuda en la UAT | 5 de 5 habilitan la sesión en < 10 s y completan un registro manual | Planilla de observación de la UAT; encuesta SUS | VN | 06 Nov 2026 | A COMPLETAR |

Con los resultados se reevalúa la matriz completa y se registra una nueva versión en el control de versiones. Las brechas cerradas pasan a Actual = Requerido; las abiertas generan una nueva acción o activan A10 a A12.

**🧵 Hilo de calidad — paso 1 de 2**

← **Viene de:** [Matriz de costo](Matriz-de-Costo) (cierre del Hilo del proyecto): con el presupuesto cerrado, se verifica que las personas tengan la competencia para ejecutarlo.

**Sigue en:** [TP ISII-012 Calidad del Producto y del Servicio](Calidad-del-Producto-y-del-Servicio) → con el equipo capacitado, se evalúa la calidad de lo que entrega y del servicio que queda operando.

---

*Fuente: [Confluence – Matriz de Competencia y Plan de Mejora](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/21463042)*
