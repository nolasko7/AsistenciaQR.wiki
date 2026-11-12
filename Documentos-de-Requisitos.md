# Documentos de Requisitos

# Trabajo práctico n.º 3

**Integrantes:** Matias Aspilcueta · Valentin Nolasco · Julio Villegas · Francisco Blason

## 📄 Documento de Requisitos del Sistema y del Proyecto (DRP)

## 1. Requisitos del Negocio

| ID | Descripción | Interesado principal | Prioridad | Criterio de aceptación |
| --- | --- | --- | --- | --- |
| BR-01.1 | **Reducción de errores:** Disminuir los errores de carga asociados al registro manual mediante la automatización del proceso de asistencia. | Patrocinador (Secretaría de Innovación y Articulación Tecnológica) | Alta | Tasa de error en los registros inferior al 1%.<br>**Cómo se comprobará:** Mediante pruebas en paralelo (shadow testing) durante el Hito H5 (UAT), contrastando una muestra de 500 registros manuales de control docente versus los registros capturados automáticamente por el sistema para contabilizar discrepancias. |
| BR-01.2 | **Prevención de fraude:** Impedir el registro de asistencias fraudulentas fuera del recinto o en horarios no habilitados. | Patrocinador | Alta | 0 registros aceptados con parámetros inválidos.<br>**Cómo se comprobará:** Casos de prueba negativos (Negative Testing) en H5: intentar registrar asistencia falseando la ubicación GPS fuera del radio del campus y escaneando códigos QR con más de 10 segundos de antigüedad; el sistema debe rechazar ambas acciones. |
| BR-02 | **Cumplimiento Normativo:** Garantizar la confidencialidad y protección de datos personales y sensibles (incluidos datos de salud en justificaciones médicas) bajo la Ley N.º 25.326. | Patrocinador | Alta | 100% de los accesos a datos sensibles restringidos según matriz de roles y 100% de captura del consentimiento explícito del usuario.<br>**Cómo se comprobará (Pruebas de Seguridad en Hito H5):** 1. Control de accesos: pruebas de autorización cruzada (intentar abrir justificación médica con rol de otro alumno o docente de otra materia) y verificar “Acceso Denegado”. 2. Consentimiento: comprobar que el formulario exige tildar el checkbox de consentimiento antes de habilitar el envío. |
| BR-03 | **Optimización de Tiempos:** Disminuir el tiempo administrativo dedicado a tomar asistencia en el aula y a la gestión/recepción de justificaciones. | Patrocinador | Media | Reducción de al menos el 70% del tiempo de gestión frente al método manual.<br>**Línea base:** Cronometrar in situ el tiempo promedio para tomar asistencia en papel a 30 alumnos y recibir/archivar una justificación física. **Cómo se comprobará:** En UAT (Hito H5), cronometrar el flujo digital: habilitar sesión QR y revisar una justificación en pantalla. El promedio del sistema debe ser el 30% o menos de la línea base manual. |
| BR-04 | **Trazabilidad y Auditoría Institucional:** Disponer de un registro histórico auditable del presentismo del alumnado para control de gestión académica interna. | Patrocinador | Alta | Generación de un historial de fichadas completo e inmutable.<br>**Cómo se comprobará:** Test de auditoría de datos en UAT, verificando que el sistema exporte un reporte con fecha, hora exacta, alumno, cátedra y método (QR/Manual), y demostrando a nivel de base de datos que usuarios regulares no puedan alterar ni borrar el registro. |
| BR-05 | **Sostenibilidad Económica:** Operar dentro de una estructura de costos sostenible para una institución pública, priorizando herramientas de bajo costo y licenciamiento abierto sobre soluciones comerciales. | Patrocinador | Media | El costo operativo recurrente (hosting, dominio, licencias) se mantiene debajo del techo presupuestario aprobado, sin superar el 10% de desvío sin aprobación formal ([punto 2 del Charter](Acta-de-Constitucion-del-Proyecto)). |

## 2. Requisitos de los Interesados (Stakeholder Requirements)

Estos traducen las necesidades de cada grupo de interesados.

### a) Patrocinador / Institución

| ID | Descripción | Prioridad | Criterio de aceptación | Deriva de |
| --- | --- | --- | --- | --- |
| StR-01 | Disponer de reportes y estadísticas de asistencia por grupos, áreas o períodos para la toma de decisiones. | Alta | El sistema genera reportes exportables (PDF/Excel) en menos de 5 segundos por consulta. | BR-01.1, BR-03 |
| StR-02 | Seguridad en datos personales y de salud (justificaciones médicas) de alumnos y docentes. | Alta | Control de accesos basado en roles; 0 incidentes de acceso no autorizado durante pruebas y producción. | BR-02 |
| StR-03 | Recibir notificaciones o alertas automáticas ante ausencias reiteradas o justificaciones pendientes de revisión. | Media | El sistema notifica automáticamente (vía panel o email) dentro de las 24 hs de generado el evento crítico (ej.: acumular 3 inasistencias o recibir una nueva justificación). | BR-03, BR-04 |

### b) Docentes / Supervisores

| ID | Descripción | Prioridad | Criterio de aceptación | Deriva de |
| --- | --- | --- | --- | --- |
| StR-04 | Como docente, necesito habilitar una sesión de fichado (QR/NFC) de forma rápida al inicio de mi clase, sin que esto interrumpa el dictado. | Alta | La generación y visualización en pantalla del código QR/NFC toma menos de 10 segundos desde que el docente hace clic en la función habilitante. | BR-01.1 |
| StR-05 | Como docente, necesito registrar manualmente la asistencia de un alumno sin dispositivo móvil, sin requerir validación por geolocalización (GPS) ni confirmación externa del sistema. | Alta | El registro manual se completa y guarda sin solicitar ubicación geográfica del alumno, registrando automáticamente la autoría (usuario y timestamp) del docente. | BR-01.1 |
| StR-06 | Como docente, necesito visualizar y revisar las justificaciones cargadas por mis alumnos, y aprobarlas o rechazarlas dejando constancia de mi decisión. | Alta | El 100% de las justificaciones queda trazado con usuario, fecha y decisión del docente. | BR-01.1, BR-02 |
| StR-07 | Como docente, necesito consultar el historial de faltas (justificadas y no justificadas) de cada alumno, filtrado por clase y año lectivo. | Media | La consulta filtrada retorna resultados correctos en menos de 5 segundos. | BR-03 |

### c) Alumnos

| ID | Descripción | Prioridad | Criterio de aceptación | Deriva de |
| --- | --- | --- | --- | --- |
| StR-08 | Como alumno, necesito registrar mi presencia de forma simple y rápida, sin trámites presenciales adicionales. | Alta | El flujo de fichado (escaneo QR) se completa en menos de 3 pasos y menos de 15 segundos con conexión normal. | BR-01.1, BR-01.2 |
| StR-09 | Como alumno, necesito que mi registro de asistencia no se vea perjudicado por demoras de señal de mi red móvil. | Media | Con alta latencia (15–30 segundos para enviar los datos), el sistema aprueba el registro si el escaneo se realizó mientras la sesión del docente estaba activa. | BR-01.1 |
| StR-10 | Como alumno, necesito cargar una justificación con documentación de respaldo ante una inasistencia o llegada tarde, sin trámites presenciales. | Alta | El alumno puede adjuntar archivos y enviar la justificación desde la app en cualquier momento, sin depender del horario de atención administrativa. | BR-03 |
| StR-11 | Como alumno, necesito registrar presentismo usando la cámara del móvil para escanear el QR, sin requerir hardware NFC obligatorio. | Alta | Completar el 100% del flujo usando únicamente QR en navegadores web estándar (ej. Chrome, Safari), en Android 9.0 o iOS 13 en adelante, sin lector NFC. | BR-01.1 |

### d) Equipo de desarrollo

| ID | Descripción | Prioridad | Criterio de aceptación | Deriva de |
| --- | --- | --- | --- | --- |
| StR-12 | Como equipo de desarrollo, necesitamos que la arquitectura sea modular para no depender del conocimiento especializado de un único integrante. | Media | El sistema se entrega con documentación técnica que permite a cualquier integrante intervenir en cualquier módulo. | BR-01.1 |

### e) Administrador del Sistema

| ID | Descripción | Prioridad | Criterio de aceptación | Deriva de |
| --- | --- | --- | --- | --- |
| StR-13 | Como futuro administrador designado por la Secretaría, necesito gestionar usuarios y roles sin depender del equipo de desarrollo original una vez que el sistema esté en producción. | Media | Se entrega un manual detallado y el sistema permite crear, editar y eliminar usuarios/roles desde el panel web sin intervención a nivel de código o base de datos. | BR-01.1 |

## ⚙ 3. Requisitos de la Solución (Funcionales y No Funcionales)

| ID | Tipo | Descripción del requisito | Prioridad |
| --- | --- | --- | --- |
| RS-01 | Funcional | Generación de sesiones efímeras con código QR con validez estricta de 10 segundos y opción de reintento mediante nuevo código. El soporte de token NFC se implementa solo en el backend; el cliente y la UAT operan únicamente con QR. | Alta |
| RS-02 | Funcional | Validación obligatoria de geolocalización (geofencing), verificando que las coordenadas del dispositivo del alumno estén a un radio de 100m + 50 m de tolerancia del centro geográfico del campus de la UNViMe al realizar el fichaje autónomo. | Alta |
| RS-03 | Funcional | Aislamiento de validaciones: un código QR/NFC generado para una materia y comisión será válido únicamente para esa clase; rechazar su uso en clases simultáneas o futuras. | Alta |
| RS-04 | Funcional | Inhabilitar la reutilización de un registro procesado para un alumno en la misma clase. | Alta |
| RS-05 | Funcional | Gestionar usuarios y roles diferenciados (Alumno, Docente, Administrador). | Media |
| RS-06 | No Funcional | Procesar hasta 300 solicitudes por minuto (volumen estimado en cambios de turno), con respuesta del servidor inferior a 2 segundos por solicitud y 0% de errores por timeout. | Alta |
| RS-07 | No Funcional | Tolerar conexiones móviles lentas (latencia de hasta 30 segundos), evaluando el registro según el timestamp del token QR firmado por el servidor. | Alta |
| RS-08 | No Funcional | Disponibilidad 99% (Medido en UAT + primeras 72 hs) | Alta |
| RS-09 | No Funcional | Generación de reportes institucionales en menos de 5 segundos por consulta. | Media |
| RS-10 | No Funcional | Compatibilidad basada en código QR como único método de fichado en el cliente y en la UAT. El backend queda preparado para NFC, cuya habilitación en el cliente se difiere a la versión 1.1. | Media |
| RS-11 | Funcional | Registro manual de asistencia por parte del docente para alumnos sin dispositivo móvil, sin validación de geolocalización, guardando automáticamente la autoría (usuario docente), el timestamp y el método de registro ("Manual"). | Alta |
| RS-12 | Funcional | Carga de justificaciones por parte del alumno con motivo y documentación adjunta (PDF/JPG, con validación de formato). El envío exige tildar el consentimiento explícito para el tratamiento de datos (Ley N.º 25.326) y la solicitud queda en estado "Pendiente". | Alta |
| RS-13 | Funcional | Revisión de justificaciones por el docente de la comisión: cambio de estado a "Aprobado" o "Rechazado" registrando usuario, fecha y decisión; al aprobarse, la inasistencia pasa a "justificada". Solo el alumno autor, el docente de la comisión y el administrador pueden acceder al adjunto. | Alta |
| RS-14 | Funcional | Generación de planillas y reportes básicos de asistencia por alumno (porcentaje e historial anual), por comisión/materia (presentes, ausentes y faltas justificadas) y por período lectivo, exportables en PDF y Excel. | Alta |
| RS-15 | Funcional | Notificaciones automáticas (panel y email) al docente de la comisión y al administrador dentro de las 24 hs de ocurrido el evento: acumulación de 3 inasistencias de un alumno o nueva justificación pendiente de revisión. | Media |
| RS-16 | Funcional | Consulta del historial de faltas justificadas y no justificadas por alumno, filtrable por clase y año lectivo, conservando los registros al menos un año lectivo completo. | Media |

## 🔄 4. Requisitos de Transición y Preparación

| ID | Requisito de transición | Descripción | Prioridad |
| --- | --- | --- | --- |
| RTP-01 | [Pruebas de Aceptación (UAT)](Matriz-de-Trazabilidad) | Ejecución de pruebas integrales con participación real de docentes y alumnos en el Hito H5. | Alta |
| RTP-02 | Documentación de Operación | Elaboración y entrega formal de manuales de usuario y administrador. | Media |
| RTP-03 | Transferencia de Administrador | Traspaso formal del rol de Administrador del Sistema al personal de la Secretaría en el Hito H6. | Alta |

## 📅 5. Requisitos del Proyecto

| ID | Parámetro del proyecto | Detalle / Límite de gestión | Prioridad |
| --- | --- | --- | --- |
| RP-01 | [Cronograma y plazos](Matriz-de-Tiempo) | Ejecución máxima de 12 semanas (inicio: 21/08/2026; cierre límite: 15/11/2026). | Alta |
| RP-02 | Presupuesto base | Presupuesto de infraestructura con margen de contingencia máximo del 10%. | Alta |
| RP-03 | Recursos de desarrollo | 120 horas por integrante, total aproximado de 480 horas de equipo (4 desarrolladores, 10 horas semanales durante 12 semanas). | Media |
| RP-04 | Comunicación institucional | Emisión obligatoria de informes de avance quincenales (días 15 y 30 de cada mes) al patrocinador. | Alta |

## 🎯 6. Requisitos de Calidad y Criterios de Aceptación

| ID | Categoría | Métrica o estándar de validación | Meta requerida |
| --- | --- | --- | --- |
| RC-01 | Calidad de Datos | Tasa de error en el registro de asistencia. | Inferior al 1% respecto al registro real. |
| RC-02 | Calidad de Seguridad | Integridad geográfica y temporal. | 0 registros aceptados fuera del campus o fuera de la ventana de 10 segundos. |
| RC-03 | Calidad Legal | Cumplimiento de protección de datos. | 0 incidentes de incumplimiento normativo de la Ley N.º 25.326. |
| RC-04 | Calidad de Usabilidad | Aprobación en pruebas UAT. | Al menos 85% de los usuarios califica el sistema como “fácil de usar”. |
| CA-01 | Criterio de Aceptación | Ausencia de errores críticos en producción. | 0 fallas que impidan registrar asistencia o comprometan la integridad de datos. |
| CA-02 | Criterio de Aceptación | Presentación de Informe Final. | Entrega de informe de cumplimiento basado en las métricas del Punto 6. |
| CA-03 | Criterio de Aceptación | Firma del Acta Definitiva. | Aprobación formal y firma del [Acta de Aceptación Definitiva](Acta-de-Constitucion-del-Proyecto) por el Lic. Matías Omar Muñoz (Hito H6). |

## Interesados principales

| Interesado | Necesidad / expectativa | Cómo se satisface | Prioridad / rol |
| --- | --- | --- | --- |
| Patrocinador / Secretaría de Innovación y Articulación Tecnológica | Modernizar el registro, asegurar trazabilidad inmutable y garantizar cumplimiento normativo (Ley N.º 25.326). | Despliegue de sistema web centralizado con reportes auditables y control de acceso basado en roles. | Alta (aprueba alcance, cambios y entrega final). |
| Docentes / Supervisores | Habilitar toma de asistencia rápida sin interrumpir la clase y gestionar inasistencias. | Generación rápida (<10 s) de sesiones QR/NFC y panel de revisión de justificaciones. | Media (usuarios operativos clave). |
| Alumnos | Registrar presentismo de forma sencilla, tolerar conexiones a internet imperfectas y evitar trámites en papel. | Lectura QR con geolocalización y carga de justificaciones con adjuntos desde el móvil. | Baja/Media (usuarios finales masivos). |
| Equipo de desarrollo | Contar con alcance definido, arquitectura modular y no superar el esfuerzo proyectado. | Documentación técnica clara (SRS, UML), diseño modular y máximo de 120 horas por integrante. | Alta (responsables de la ejecución técnica). |
| Administrador | Gestionar usuarios y roles en producción autónomamente, sin modificar código. | Manual de usuario y panel web de administración con interfaz gráfica. | Baja (operación post-despliegue). |

**🧵 Hilo del proyecto — paso 3 de 10**

← **Viene de:** [Comunicaciones y Partes Interesadas (TP2 Bis)](Comunicaciones-y-Partes-Interesadas): cada requisito tiene un interesado principal identificado ahí.

**Sigue en:** [Enunciado del Alcance (TP4)](Enunciado-del-Alcance-del-Proyecto) → a partir de estos requisitos se delimita qué entra en el proyecto y qué queda afuera.

---

*Fuente: [Confluence – Documentos de Requisitos](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/262361)*
