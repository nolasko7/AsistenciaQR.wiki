# Acta de Constitución del Proyecto

#### Alumnos: Francisco Blason - Julio Villegas - Valentin Nolasco - Matias Aspilcueta

---

# Indice :
💡

1. **Director del proyecto**
2. **Patrocinador (sponsor)**
3. **Necesidades del cliente**
4. **Restricciones del proyecto**
5. **Propósitos del proyecto**
6. **Objetivos medibles del proyecto y criterios de éxito**
7. **Requisitos de alto nivel**
8. **Descripcion de alto nivel del proyecto, limites y entregables claves**
  1. Limites del proyecto
  2. Descripcion de alto nivel
  3. Entregables claves
9. **Riesgo general del proyecto**
10. **Resumen de cronograma de hitos**
11. **Recursos financieros pre-aprobados**
12. **lista de interesados clave ( Stakeholders )**
13. **Requisitos de aprobacion del proyecto**
14. **Criterios de salida del proyecto**

---

## 1 - Director del proyecto

**Director de Proyecto:** ***Julio Villegas*** —
Estudiante avanzado de la carrera de Ingeniería en Sistemas de Información (**Universidad Nacional de Villa Mercedes, UNVIME**), designado como responsable técnico del desarrollo por acuerdo del equipo de trabajo y con aprobación de la Secretaría de Innovación y Articulación Tecnológica de la **UNVIME,** representada por el Lic. Matías Omar Muñoz, en su rol de patrocinador (sponsor).

### **Responsabilidades:**

- Liderar el diseño, desarrollo e implementación del sistema, garantizando el cumplimiento de los objetivos definidos por el patrocinador.
- Definir la arquitectura técnica, los patrones de diseño y las tecnologías a utilizar, dentro de los lineamientos y restricciones aprobados.
- Coordinar los tiempos de entrega conforme al cronograma académico/institucional establecido en el presente documento.
- Garantizar la calidad del producto mediante procesos de testing, validación funcional y retroalimentación con usuarios finales.
- Reportar avances, riesgos y desviaciones al patrocinador, mediante los canales formales de comunicación establecidos.

### **Nivel de autoridad:**

- Autoridad total sobre decisiones técnicas (arquitectura, tecnologías, base de datos, patrones de diseño).
- Autoridad para asignar tareas, definir prioridades y establecer el orden de ejecución dentro del alcance aprobado del proyecto.
- **Sin autoridad** para modificar el presupuesto, el alcance general o el cronograma macro sin aprobación previa y expresa del patrocinador (Secretaría de Innovación y Articulación Tecnológica de la UNVIME).

---

## 2 - Patrocinador (Sponsor)

**Nombre:** Secretaría de Innovación y Articulación Tecnológica de la **Universidad Nacional de Villa Mercedes (UNVIME)**, en su carácter de institución-cliente y patrocinador (sponsor) del proyecto.

**Representante institucional:** *Lic. Matías Omar Muñoz — Secretario de Innovación y Articulación Tecnológica.*

**Vínculo con la necesidad de negocio:** La Secretaría de Innovación y Articulación Tecnológica tiene entre sus funciones institucionales la modernización de los procesos de gestión y administración de la UNVIME, así como la administración y procesamiento informático de sistemas y datos críticos de la institución. En este marco, impulsa el presente proyecto como parte de su política de digitalización institucional, motivada por la necesidad de reemplazar el registro manual de asistencia por una solución tecnológica centralizada.

**Mecanismo formal de autorización de inicio:** El inicio del proyecto se formaliza mediante **Resolución Rectoral**, emitida a solicitud de la Secretaría de Innovación y Articulación Tecnológica, que autoriza la asignación de recursos y el desarrollo del sistema por parte del equipo de trabajo.

**Canal formal de comunicación:** Los informes de avance quincenales y toda notificación formal al patrocinador se remiten al correo institucional [**innovacion@unvime.edu.ar**](mailto:innovacion@unvime.edu.ar).

### Nivel de autoridad:

- Autoriza formalmente el inicio del proyecto y la asignación de recursos (humanos, tecnológicos y financieros) para su ejecución, mediante Resolución Rectoral.
- Aprueba de manera obligatoria y formal todo cambio de alcance o presupuesto que implique una desviación **superior al 10%** respecto de lo originalmente pactado.
- Dispone de un plazo máximo de **5 días hábiles**, desde la notificación formal, para aprobar, rechazar o solicitar modificaciones sobre cualquier entregable o cambio propuesto. Transcurrido dicho plazo sin respuesta, el Director de Proyecto podrá escalar la situación o proceder según criterio técnico documentado, dejando constancia de la demora.
- Tiene la última palabra en la aceptación final del entregable, la cual se formaliza mediante la firma del **Acta de Aceptación Definitiva**, en el marco del Hito H6 (Cierre del Proyecto).
- Puede cancelar o suspender el proyecto ante incumplimiento de los objetivos, desviaciones presupuestarias no autorizadas, o cambios normativos/organizacionales que invaliden su viabilidad (según Criterios de Salida, punto 14).

---

## 3: Necesidades del Cliente

Las necesidades del proyecto se organizan según los distintos grupos de interesados que interactúan con el sistema:

### a) Patrocinador / Institución (Secretaría de Innovación y Articulación Tecnológica – UNVIME):

- Contar con un sistema centralizado que reemplace el registro manual de asistencia, reduciendo errores de carga, mejorando la trazabilidad y modernizando la gestión institucional.
- Disponer de reportes y estadísticas de asistencia por grupos, áreas o períodos, que permitan una toma de decisiones informada a nivel institucional.
- Garantizar la confidencialidad y protección de los datos personales y sensibles de alumnos/docentes —incluyendo datos de salud presentes en justificaciones médicas—, preservando la reputación institucional y el cumplimiento normativo vigente de la UNVIME.
- Recibir notificaciones o alertas automáticas ante situaciones críticas, tales como ausencias reiteradas o justificaciones pendientes de revisión.

### b) Supervisores / Docentes:

- Visualizar, desde la aplicación, las clases/comisiones a su cargo.
- Evitar que un alumno pueda registrar asistencia sin encontrarse físicamente en la institución.
- Cargar el presentismo de un estudiante aún cuando este no cuente con dispositivo movil.
- Visualizar planillas de asistencia por clase, con desglose de presentes, faltas justificadas y faltas no justificadas por alumno.
- Consultar el historial de faltas justificadas de cada alumno, filtrado por clase y por año lectivo.

### c) Alumnos / Empleados:

- Poder registrar su propia asistencia de forma simple y rápida, mediante escaneo del código QR o token NFC habilitado por el docente, validando su presencia física dentro del radio geográfico del campus.
- Poder cargar justificaciones ante inasistencias o llegadas tarde, adjuntando documentación de respaldo cuando corresponda, sin necesidad de trámites presenciales.

**Requisito transversal de geolocalización (geofencing):** Toda asistencia registrada por el propio alumno (vía QR o NFC) debe validar, mediante geolocalización, que su dispositivo se encuentre físicamente dentro del radio del campus de la UNVIME al momento del registro; de lo contrario, el sistema debe rechazar automáticamente la solicitud. Este requisito no aplica al registro manual realizado directamente por el docente, dado que este último da fe presencial de la asistencia.

---

## 4: Restricciones del proyecto

#### **4.1. Restricciones de Presupuesto, Legales y Dominio**

- **Límite Presupuestario de Infraestructura:** El costo operativo recurrente de mantenimiento y servidores debe mantenerse por debajo del techo financiero asignado para el proyecto.
- **Protección de Datos Personales:** El tratamiento de la información de estudiantes y docentes debe ajustarse a la normativa legal vigente de protección de datos (*Ley N.º 25.326*), restringiendo el acceso únicamente a personal autorizado bajo esquemas de roles.

#### **4.2. Restricciones de Validación Presencial y Seguridad Operativa**

- **Control de Fraude por Ubicación (Geofencing y Anti-Spoofing):** La validación de presencia del alumno se basa en la verificación de sus coordenadas geográficas dentro del radio delimitado del campus de la UNViMe. Dado que el sistema es web y el navegador no permite detectar de forma confiable herramientas de simulación de ubicación (*Mock Location / GPS Spoofing*), el servidor valida cada fichaje: rechaza las solicitudes con precisión de GPS reportada inconsistente y los saltos de posición imposibles entre fichajes consecutivos del mismo usuario o dispositivo.
- **Aislamiento por Clase:** Las validaciones de asistencia son estrictamente independientes por materia y comisión. El uso de un código en una clase no tendrá validez ni interferirá con el registro en otras aulas paralelas.
- **Inhabilitación por Reuso:** Un alumno solo puede registrar su asistencia una única vez por clase: una vez procesado correctamente su registro, cualquier nuevo intento del mismo alumno en esa misma clase será rechazado. Todos los alumnos de la clase escanean el mismo código QR de la sesión vigente.

#### **4.3. Restricciones de Capacidad y Tiempos de Respuesta**

- **Capacidad de Respuesta en Horas Pico:** El sistema debe ser capaz de recibir las solicitudes de toda la masa estudiantil en los intervalos de cambio de turno sin colapsar ni ralentizar la confirmación en el dispositivo del usuario.
- **Tolerancia a Conexiones Lentas:** La validación de la asistencia debe basarse en el momento exacto en que el alumno realiza la lectura en el aula, de modo que las demoras de señal en la red móvil no perjudiquen al estudiante.

#### **4.4. Continuidad Operativa y Límites del Alcance**

- **Mecanismo de Contingencia del Docente:** En caso de fallas de red o inconvenientes técnicos con el celular del estudiante, la autoridad del aula (docente) dispondrá de un canal manual de registro directo para no detener el dictado de la clase.
- **Exclusión de Analítica Avanzada (Fuera del Alcance):** Se excluyen explícitamente del alcance de este proyecto los módulos de reportes analíticos avanzados basados en inteligencia artificial (predicción de riesgo de abandono, patrones de comportamiento, etc.) y la analítica institucional cruzada entre distintas áreas o sistemas de la UNVIME. **Se mantienen dentro del alcance** los reportes básicos de asistencia por alumno, clase y período, definidos en los Puntos 3 y 6.
- **Exclusión de Control de Asistencia Docente (Fuera del Alcance):** El control de asistencia y cumplimiento de horarios del propio cuerpo docente queda explícitamente fuera del alcance de este proyecto, y se contempla únicamente como una eventual fase posterior, sujeta a evaluación una vez concluida la implementación inicial (Punto 5).

---

## 5: Propósito del Proyecto

En el marco de la política de modernización tecnológica impulsada por la Secretaría de Innovación y Articulación Tecnológica de la UNVIME, la institución enfrenta actualmente limitaciones operativas derivadas del registro manual de asistencia: errores de carga, ausencia de trazabilidad y vulnerabilidad ante fichadas fraudulentas. El propósito de este proyecto es desarrollar e implementar un sistema web centralizado que digitalice el **control de asistencia del alumnado** y la gestión de justificaciones, mediante sesiones de fichado (QR/NFC) habilitadas y supervisadas por el cuerpo docente, incorporando validación por geolocalización sobre el registro efectuado por los propios alumnos para garantizar la veracidad de los datos. El sistema contempla además la **carga manual de asistencia por parte del docente**, como mecanismo de respaldo para aquellos alumnos que no dispongan de un dispositivo móvil para autogestionar su registro. Con ello, se espera fortalecer la trazabilidad institucional para fines de auditoría interna y sentar las bases para una eventual fase posterior de extensión del sistema al control de asistencia y cumplimiento de horarios del propio cuerpo docente, sujeta a evaluación una vez concluida la implementación inicial.

---

## 6: Objetivos Medibles del Proyecto y Criterios de Éxito

### Objetivos relacionados a la gestión del proyecto

| **Objetivo** | **Criterio de Éxito** |
| --- | --- |
| Finalizar el desarrollo dentro del plazo establecido | El sistema debe estar listo para su despliegue en un máximo de **12 semanas** desde el inicio del proyecto (21/08/2026), sin exceder la fecha límite de cierre acordada con el patrocinador (15/11/2026) |
| Cumplir con el presupuesto asignado | El costo total del proyecto (herramientas, infraestructura, horas de desarrollo) no debe superar el presupuesto aprobado en más de un 10% |
| Cumplir con los hitos definidos en el cronograma | Al menos el 90% de los hitos planificados deben completarse en la fecha prevista o con un desvío menor a 1 semana |
| Gestionar los riesgos identificados | Ningún riesgo alto identificado debe materializarse sin un plan de mitigación aplicado a tiempo |
| Mantener comunicación efectiva con el patrocinador | Realizar informes de avance **quincenales (días 15 y 30 de cada mes)**, con una tasa de aprobación/conformidad del patrocinador superior al 90% |

### Objetivos relacionados a los entregables del producto:

| **Objetivo** | **Criterio de Éxito** |
| --- | --- |
| Registrar asistencia de forma precisa | Tasa de error inferior al 1% respecto al registro real, el cual será medido contrastando los datos del sistema contra una planilla paralela durante la UAT. |
| Garantizar la integridad geográfica del registro | 0 (cero) registros de asistencia aceptados fuera del radio geográfico del campus de la UNVIME, verificado mediante geolocalización |
| Garantizar la integridad temporal del registro | 0 (cero) registros de asistencia aceptados fuera de la ventana temporal habilitada por el docente (sesión QR/NFC de duración acotada) |
| Digitalizar la gestión de justificaciones | El 100% de las justificaciones deben poder cargarse, revisarse y aprobarse/rechazarse dentro del sistema, sin necesidad de procesos paralelos en papel |
| Reducir el tiempo administrativo | Disminuir en al menos un 70% el tiempo (respecto a una baseline) dedicado a la gestión manual de asistencia y justificaciones, comparado con el proceso actual |
| Optimizar la generación de reportes institucionales | El sistema debe generar reportes de asistencia (por alumno, clase o período) con datos exportables (PDF/Excel) en al menos de 10 segundos por consulta |
| Garantizar la usabilidad del sistema | Al menos el 85% de los usuarios encuestados en las pruebas de aceptación deben calificar el sistema como "fácil de usar” |
| Asegurar la disponibilidad del sistema | Disponibilidad del 99% evaluada exclusivamente durante el período de Pruebas de Aceptación (UAT) y las primeras 72 horas del despliegue inicial |
| Cumplir con la normativa de protección de datos | 0 (cero) incidentes de incumplimiento normativo relacionados al manejo de datos personales durante la fase de pruebas y producción |

---

## 7: Requisitos de Alto Nivel

**Requisitos Funcionales:**

- **Habilitación de sesión de fichado:** El sistema debe permitir al docente habilitar, para cada clase/comisión, una sesión de fichado de duración acotada (código QR, con validez máxima de 10 segundos), incluyendo la posibilidad de generar un nuevo código en caso de reintento.
- **Registro de asistencia del alumno:** El sistema debe permitir al alumno registrar su presencia escaneando el código QR habilitado por el docente, dentro de la ventana temporal vigente.
- **Validación por geolocalización:** El sistema debe validar que el dispositivo del alumno se encuentre físicamente dentro del radio geográfico del campus de la UNVIME al momento del registro, rechazando automáticamente toda solicitud realizada fuera de dicho radio.
- **Registro manual de contingencia:** El sistema debe permitir al docente registrar manualmente la asistencia de un alumno que no disponga de dispositivo móvil, sin requerir validación geográfica en dicho caso.
- **Gestión de justificaciones:** El sistema debe permitir a los alumnos cargar justificaciones (con motivo y documentación adjunta) ante inasistencias o llegadas tarde.
- **Flujo de aprobación:** El sistema debe permitir al docente revisar, aprobar o rechazar cada justificación cargada por sus alumnos, dejando registro de quién y cuándo lo hizo.
- **Gestión de usuarios y roles:** El sistema debe distinguir entre los roles de alumno, docente y administrador, con permisos diferenciados según corresponda.
- **Planillas y reportes de asistencia:** El sistema debe generar planillas de asistencia por clase, con desglose de presentes, faltas justificadas y faltas no justificadas, así como reportes exportables (PDF/Excel) por alumno, clase o período.
- **Consulta de histórico:** El sistema debe permitir consultar el historial de faltas justificadas de cada alumno, filtrado por clase y por año lectivo.
- **Notificaciones:** El sistema debe notificar automáticamente ante ausencias reiteradas o justificaciones pendientes de revisión.

**Requisitos No Funcionales:**

- **Integridad y Prevención de Fraude:** El sistema debe garantizar la validez acotada de cada sesión de fichado (código QR con vigencia de 10 segundos), mediante aislamiento por clase/comisión y un único registro por alumno en cada clase, conforme a lo establecido en el Punto 4.2.
- **Seguridad:** El sistema debe proteger los datos personales y sensibles mediante autenticación segura y control de accesos basado en roles.
- **Usabilidad:** La interfaz debe ser simple e intuitiva, especialmente en el flujo de fichado del alumno y en la habilitación de sesión por parte del docente, dado que se ejecuta durante el dictado de clase.
- **Disponibilidad:** El sistema debe garantizar una disponibilidad (uptime) mínima del 99%, conforme al Punto 6.
- **Rendimiento:** El sistema debe generar reportes en menos de 5 segundos por consulta, y sostener el volumen de solicitudes de fichado propio de los horarios de cambio de turno sin degradación del servicio, conforme a lo establecido en los Puntos 4.3 y 6.
- **Compatibilidad:** El sistema debe utilizar el código QR como único método de fichado en el cliente y en las pruebas de aceptación (UAT), por su compatibilidad universal con cualquier smartphone con cámara. La capa backend queda preparada para tokens NFC, cuya habilitación en el cliente se difiere a la versión 1.1.
- **Cumplimiento Normativo:** El sistema debe cumplir con la Ley N.º 25.326 de Protección de Datos Personales, conforme a lo establecido en el Punto 4.1.

---

## 8: Descripción de Alto Nivel del Proyecto, Límites y Entregables Claves

**8.1) Descripción de Alto Nivel**

Desarrollo e implementación de un Sistema Web Centralizado de Control de Asistencia y Gestión de Justificaciones para el alumnado de la Universidad Nacional de Villa Mercedes (UNVIME), que automatiza el registro de asistencia mediante sesiones efímeras de fichado (código QR o token NFC) habilitadas y supervisadas por el cuerpo docente, con validación por geolocalización sobre el dispositivo del alumno para garantizar la veracidad del registro y prevenir fichadas fraudulentas. El sistema contempla asimismo un mecanismo de contingencia para el registro manual por parte del docente, la gestión de justificaciones con documentación adjunta, un flujo de aprobación por roles (alumno / docente / administrador) y la generación de reportes analíticos básicos de asistencia.

**8.2) Límites del Proyecto**

**Dentro del Alcance:**

- Módulo de fichado por sesión efímera (QR/NFC) con validación geográfica y temporal, habilitado por el docente.
- Módulo de registro manual de contingencia, a cargo del docente.
- Módulo de autogestión de justificaciones por parte del alumno (con documentación adjunta).
- Módulo de revisión y aprobación de justificaciones, y visualización de planillas de asistencia, a cargo del docente.
- Módulo de administración de usuarios y roles (alumno, docente, administrador).
- Módulo de reportes básicos de asistencia (por alumno, clase o período, exportables a PDF/Excel) y sistema de notificaciones.

**Fuera del Alcance:**

- Módulos de reportes analíticos avanzados basados en inteligencia artificial (predicción de riesgo de abandono, patrones de comportamiento) y analítica institucional cruzada entre distintas áreas o sistemas de la UNVIME.
- Control de asistencia y cumplimiento de horarios del propio cuerpo docente (contemplado únicamente como eventual fase posterior, sujeta a evaluación).
- Gestión de calificaciones y seguimiento académico.
- Liquidación de sueldos, integración contable/financiera, gestión de legajos de RRHH y provisión de hardware/infraestructura de red.

**8.3) Entregables Claves**

1. **Documentación de gestión:** Acta de Constitución del Proyecto (Project Charter).
2. **Documentación técnica:** [Especificación de Requisitos de Software (SRS)](Documentos-de-Requisitos) y diagramas UML de arquitectura y diseño.
3. **Código fuente y base de datos:** Código fuente modular y scripts de base de datos.
4. **Documentación de calidad:** Informes de Pruebas (QA) y registro de corrección de bugs.
5. **Documentación de usuario:** Manuales de usuario/administrador.
6. **Despliegue**: Sistema operativo en entorno de producción.

---

## 9: Riesgo General del Proyecto

**Riesgos Técnicos:**

- **Falla o vulneración del mecanismo anti-fraude:** Imprecisión del GPS en dispositivos de gama baja que impida validar correctamente la geolocalización, o intentos de vulneración de la ventana de validación del código QR/NFC. *Mitigación: definición de un margen de tolerancia de 50 metros en el radio de geofencing, o el valor que resulte empíricamente más estable tras las pruebas de campo del Hito 3.*
- **Fragmentación de dispositivos de los alumnos:** No todos los celulares cuentan con lector NFC, y algunos usuarios pueden tener los permisos de geolocalización restringidos por configuración propia del dispositivo. *Mitigación: priorizar el código QR como método principal de fichado, dejando el NFC como alternativa complementaria, y notificar claramente al alumno cuando los permisos de ubicación estén desactivados.*
- **Degradación del rendimiento en consultas de reportes masivos:** especialmente en horarios de alta concurrencia (cambios de turno). *Mitigación: optimización de consultas e indexación de la base de datos desde el diseño inicial.*

**Riesgos de Gestión:**

- **Desviaciones en la planificación por equipo reducido:** Al ser un equipo de 4 integrantes, la ausencia o sobrecarga de un miembro puede impactar directamente el cronograma. *Mitigación: diseño modular del sistema para no depender de conocimiento altamente especializado en un único integrante.*
- **Retrasos en las pruebas de aceptación (UAT):** dependientes de la disponibilidad de docentes y alumnos reales para validar el sistema en condiciones de uso. *Mitigación: planificación de las UAT con antelación suficiente dentro del cronograma (Hito H5).*

**Riesgos Organizacionales:**

- **Resistencia de los docentes a la nueva carga operativa:** La generación de sesiones QR/NFC, la habilitación de ventanas de fichado y la carga manual de excepciones representan tareas adicionales durante el dictado de la clase, lo que puede generar rechazo o baja adopción por parte del cuerpo docente. *Mitigación: capacitación previa al despliegue y diseño de una interfaz de uso simple y de mínima fricción para el docente durante la clase.*
- **Cambios en los flujos de aprobación institucional durante el desarrollo:** modificaciones en la estructura jerárquica de aprobación de justificaciones (ej. quién aprueba: el docente o una instancia superior) que surjan durante el proyecto. *Mitigación: validación temprana y formal del flujo de aprobación junto al patrocinador, antes del inicio del desarrollo (Hito H1).*

---

## 10: Resumen del Cronograma de Hitos

| **Hito** | **Entregable / Evento Clave** | **Aprobación Formal del Patrocinador** |
| --- | --- | --- |
| **H1: Requisitos** |  |  |
| 04/09/2026 (Semana 2) | Finalización y validación del Acta de Constitución del Proyecto y del [SRS (Especificación de Requisitos de Software)](Documentos-de-Requisitos) | **Requerida.** Plazo máximo de 5 días hábiles desde la notificación formal, conforme al Punto 2. |
| **H2: Diseño** |  |  |
| 18/09/2026 (Semana 4) | Definición de arquitectura técnica, modelo entidad-relación (ER) y prototipos de interfaz de usuario (UI) | **Requerida.** Aprobación formal previa al inicio del desarrollo (Hito H3). |
| **H3: Desarrollo Core** |  |  |
| 09/10/2026 (Semana 7) | Implementación de los módulos de gestión de usuarios/roles, fichado por sesión QR/NFC con geolocalización y contingencia para el registro manual docente. | No requiere aprobación formal — sujeto a revisión de avance en el informe quincenal correspondiente. |
| **H4: Desarrollo Avanzado** |  |  |
| 30/10/2026 (Semana 10) | Implementación completa del módulo de justificaciones (carga, revisión y aprobación), reportes básicos de asistencia y sistema de notificaciones/alertas. | No requiere aprobación formal — sujeto a revisión de avance en el informe quincenal correspondiente. |
| **H5: QA & UAT** |  |  |
| 06/11/2026 (Semana 11) | Testing integral del sistema y ejecución de [Pruebas de Aceptación del Cliente (UAT)](Matriz-de-Trazabilidad), con participación de docentes y alumnos | **Requerida.** El resultado de las UAT condiciona la habilitación del despliegue en producción (Hito H6). |
| **H6: Cierre** |  |  |
| 13/11/2026 (Semana 12) — firma del Acta; 15/11/2026: fecha límite administrativa | Despliegue en producción y cierre formal del proyecto (Acta de Aceptación Definitiva) | **Requerida — carácter definitivo.** Formaliza la aceptación final del proyecto por parte del patrocinador, conforme al Punto 2 y al Punto 13. |

---

## 11: Recursos Financieros Preaprobados

**Presupuesto Base — Infraestructura:**

| **Rubro** | **Detalle** | **Costo Estimado** |
| --- | --- | --- |
| Hosting (VPS) | Plan Hostinger KVM 1 (1 vCPU, 4 GB RAM, 50 GB NVMe SSD) — plan de entrada ideal para proyectos pequeños o sitios que están comenzando | ~US$ 4,99/mes |
| Dominio institucional | Registro de dominio .com.ar | ~US$ 10–15/año |
| Base de datos (PostgreSQL) | Motor open source, sin costo de licencia | US$ 0 |
| Certificado SSL /backups | Incluidos en el plan VPS contratado (copia de seguridad semanal gratuita) | Incluido |

**Presupuesto Base — Horas de Desarrollo:**

Estimado sobre una dedicación promedio de **10 horas semanales por cada uno de los cuatro integrantes del proyecto** durante las 12 semanas de duración, equivalente a aproximadamente 480 horas totales. Es un promedio global y no una distribución uniforme: durante H3 se concentran picos por la ejecución concurrente de usuarios y roles, fichado QR con geofencing y contingencia. La dedicación efectiva se detalla en la [Matriz de tiempo](Matriz-de-Tiempo) y debe nivelarse por integrante. Las horas incluyen desarrollo, testing, documentación y gestión.

**Contingencia:**

Reserva del 10% sobre el costo total estimado del proyecto (infraestructura + horas de desarrollo), destinada a la mitigación de imprevistos técnicos, conforme al umbral de aprobación obligatoria ya establecido en el Punto 2 (todo desvío superior a dicho porcentaje requiere aprobación formal del patrocinador).

**Fuente de los Recursos:** Los recursos financieros del proyecto son preaprobados conceptualmente por la Secretaría de Innovación y Articulación Tecnológica de la UNVIME en su rol de patrocinador, en el marco de la Resolución Rectoral de inicio del proyecto (Punto 2), priorizando —conforme a las Restricciones de Presupuesto del Punto 4.1— herramientas de bajo costo y de licencia open source por sobre soluciones comerciales.

---

## 12: Lista de Interesados Clave (Stakeholders)

- **Patrocinador Institucional (Sponsor):** Secretaría de Innovación y Articulación Tecnológica de la Universidad Nacional de Villa Mercedes (UNVIME). Autoriza el inicio del proyecto, aprueba presupuesto y alcance, y valida la aceptación final del entregable.
- **Representante del Patrocinador:** Lic. Matías Omar Muñoz — Secretario de Innovación y Articulación Tecnológica. Persona física responsable de la aprobación formal de entregables y firma del Acta de Aceptación Definitiva.
- **Director de Proyecto:** Julio Villegas. Lidera la arquitectura, el desarrollo y la gestión del cronograma del proyecto.
- **Equipo de Desarrollo:** Francisco Blason, Matías Aspilcueta y Valentín Nolasco. Responsables de la implementación técnica del sistema bajo la coordinación del Director de Proyecto.
- **Docentes:** Habilitan las sesiones de fichado (QR/NFC) por clase, registran manualmente la asistencia de alumnos sin dispositivo móvil, y revisan/aprueban o rechazan las justificaciones cargadas por sus alumnos.
- **Alumnos:** Registran su propia asistencia mediante el código QR o token NFC habilitado por el docente, y cargan justificaciones ante inasistencias o llegadas tarde.
- **Administrador del Sistema:** Rol técnico de permisos elevados (gestión de usuarios, parámetros generales y métricas institucionales). Ejercido por el Equipo de Desarrollo durante las etapas de implementación y pruebas, con transferencia a personal designado por la Secretaría de Innovación y Articulación Tecnológica una vez el sistema se encuentre en producción (Hito H6).

---

## 13: Requisitos de Aprobación del Proyecto

**Criterio de Éxito:** El proyecto se considera exitoso cuando se cumple la totalidad de los objetivos medibles y criterios de éxito definidos en el **Punto 6** (tanto los relacionados a la gestión del proyecto como a los entregables del producto), sin desviaciones de alcance, tiempo o presupuesto superiores a las tolerancias allí establecidas, y con la ausencia de errores críticos en el entorno de producción.

**Definición de Error Crítico:** A los fines del presente documento, se considera error crítico a aquel que impide el registro de asistencia o compromete la integridad o confidencialidad de los datos personales de los usuarios.

**Proceso de Decisión:** El Director de Proyecto es responsable de elaborar y presentar al patrocinador un **Informe Final de Cumplimiento**, en el marco del Hito H5 (QA & UAT), documentando el estado de cada objetivo medible del Punto 6 junto con la evidencia correspondiente (resultados de testing, resultados de las Pruebas de Aceptación del Cliente). Sobre la base de dicho informe, la Secretaría de Innovación y Articulación Tecnológica, a través de su representante institucional (Lic. Matías Omar Muñoz), toma la decisión formal respecto del éxito del proyecto y su aceptación.

**Aprobación y Firma:** La aceptación final del proyecto se formaliza mediante la firma del **Acta de Aceptación Definitiva** por parte del patrocinador el **viernes 13/11/2026**, en el marco del Hito H6 (Cierre del Proyecto), conforme a lo establecido en los Puntos 2 y 10 del presente documento. El **15/11/2026** queda únicamente como fecha límite administrativa.

---

## 14: Criterios de Salida del Proyecto

**Cierre Normal:** El proyecto se da por cerrado exitosamente cuando se cumple la totalidad de los objetivos y criterios de éxito definidos en el **Punto 6**, el sistema se encuentra desplegado en entorno de producción, la documentación establecida en el Punto 8.3 ha sido entregada en su totalidad, y el patrocinador ha formalizado la aceptación mediante la firma del **Acta de Aceptación Definitiva** (Hito H6).

**Suspensión del Proyecto:** El proyecto podrá suspenderse de forma temporal ante la ocurrencia de obstáculos de carácter reversible, tales como la falta temporal de disponibilidad de un recurso crítico del equipo de desarrollo, o la imposibilidad transitoria del patrocinador de continuar con el proceso de aprobación de entregables. La suspensión no implica el abandono del trabajo ya desarrollado, y el proyecto podrá reanudarse una vez superada la causa que la originó.

**Cancelación Definitiva:** El proyecto se cancela de forma definitiva ante la ocurrencia de alguna de las siguientes condiciones:

- Desvío presupuestario superior al **10%** respecto de lo originalmente aprobado, sin refinanciación por parte del patrocinador (conforme al Punto 2).
- Atraso superior a **tres (3) semanas** respecto de la fecha prevista para el Hito H6 (15/11/2026), sin una causa de suspensión justificada en curso.
- Cambios normativos u organizacionales que invaliden la viabilidad del proyecto tal como fue concebido.

**🧵 Hilo del proyecto — paso 1 de 10**

**Punto de partida:** el Acta autoriza formalmente el proyecto y define director, sponsor, objetivos y restricciones.

**Sigue en:** [Comunicaciones y Partes Interesadas (TP2 Bis)](Comunicaciones-y-Partes-Interesadas) → con el proyecto autorizado, se define quiénes participan y cómo se comunican.

---

*Fuente: [Confluence – Acta de Constitución del Proyecto](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/360455)*
