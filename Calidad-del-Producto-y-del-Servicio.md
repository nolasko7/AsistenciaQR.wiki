# Calidad del Producto y del Servicio (ISO 25010 · 20000-1 · 12207 · 33000)

**Navegación:** [Acta (TP2)](Acta-de-Constitucion-del-Proyecto) · [Requisitos (TP3)](Documentos-de-Requisitos) · [Alcance (TP4)](Enunciado-del-Alcance-del-Proyecto) · [EDT/WBS (TP5)](Diagrama-EDT-WBS) · [Trazabilidad (TP7)](Matriz-de-Trazabilidad) · [Matriz de riesgo](Matriz-de-Riesgo) · [Matriz de adquisiciones](Matriz-de-Adquisicion) · [Gestión de cambios](Gestion-de-Cambios) · [TP ISII-011 Matriz de competencia](Matriz-de-Competencia-y-Plan-de-Mejora) · **TP ISII-012 Calidad**

| **CONTROL DE VERSIONES** |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | VN | JV | JV | 23 Oct 2026 | Versión original |

# DE LA GESTIÓN DEL PROYECTO A LA CALIDAD DEL PRODUCTO Y DEL SERVICIO

| NOMBRE DEL PROYECTO | SIGLAS DEL PROYECTO | PRÁCTICO |
| --- | --- | --- |
| Sistema de Control de Asistencia UNViMe | SAU | ISII-012-26 — Ingeniería de Software II, Gestión de Proyectos |

**Alumno:** Valentín Nolasco · **Grupo:** Julio Villegas · Francisco Blason · Matías Aspilcueta · Valentín Nolasco

El SAU cumple por diseño **8 de las 9 características de ISO/IEC 25010**; solo Seguridad operacional (safety) no aplica. Para la operación posterior al H6 faltan definiciones clave: SLA, gestión de incidentes, continuidad y responsable de mantenimiento (**ISO 20000-1: promedio 1,3 sobre 4**). El proceso de requisitos alcanza el **nivel 2 (Gestionado) de ISO/IEC 33000**.

## Integración de PMBOK, ISO 25010, 12207, 20000 y 33000

El proyecto, dirigido con PMBOK, termina en el H6 (13 Nov 2026); desde ahí la calidad depende del servicio que opera la UNViMe.

| Marco | Qué evalúa en el SAU | Cuándo | Sección de este TP |
| --- | --- | --- | --- |
| PMBOK | Gestión del proyecto: Acta, EDT, tiempo, costo, riesgos, adquisiciones y cambios | 21/08 al 13/11/2026 | Documentos enlazados abajo |
| ISO/IEC/IEEE 12207 | Procesos del ciclo de vida: desarrollo, transición, operación y mantenimiento | Todo el ciclo de vida | Punto 3 |
| ISO/IEC 25010 | Calidad del producto construido | QA y UAT (H5) | Punto 1 |
| ISO/IEC 20000-1 | Calidad del servicio operado y su gobernanza | Desde el H6 | Punto 2 |
| ISO/IEC 33000 | Capacidad (madurez) de cada proceso | Evaluación puntual | Punto 4 |

## Relación con los demás documentos del proyecto

| Documento | Qué toma este TP | Qué aporta este TP |
| --- | --- | --- |
| [Requisitos (TP3)](Documentos-de-Requisitos) y [Trazabilidad (TP7)](Matriz-de-Trazabilidad) | BR, StR, RS y RC con sus metas | Cada subcaracterística de 25010 se apoya en un requisito; evidencia para 33000 |
| [Acta (TP2)](Acta-de-Constitucion-del-Proyecto) | Definición de error crítico; metas del punto 6 | Detecta que el punto 6 pide reportes en < 10 s y el resto de los TPs < 5 s |
| [EDT/WBS (TP5)](Diagrama-EDT-WBS) | PDT 1.5.1 a 1.5.3 y 1.6.1 a 1.6.3 | Propone sumar prueba de restauración a 1.6.1 y 4 entregables de operación a 1.6.3 |
| [Matriz de riesgo](Matriz-de-Riesgo) | R05 y R08 | Propone agregar riesgos de operación |
| [Matriz de adquisiciones](Matriz-de-Adquisicion) | VPS, dominio, SSL y proveedores | Evidencia de gestión de activos y proveedores (20000-1, 8.2.5 y 8.3.4) |
| [Gestión de cambios](Gestion-de-Cambios) | Comité, tipos de cambio y urgentes | Evidencia de 20000-1, 8.5.1; propone extenderlo a la operación |
| [Comunicaciones](Comunicaciones-y-Partes-Interesadas) | Informes quincenales al Sponsor | Evidencia de 20000-1, 8.3.2 |
| [Correcciones de coherencia](https://ingensoft.atlassian.net/wiki/pages/createpage.action?spaceKey=~712020dc3cc3bda29b4f0297c08b7df203b0f7&title=Correcciones%20de%20coherencia%20%E2%80%93%20TP2%20a%20TP8&linkCreation=true&fromPageId=21495810) | 49 correcciones cerradas entre TP2 y TP8 | Evidencia de revisión (33000, PA 2.2) |
| [TP ISII-011 Matriz de competencia](Matriz-de-Competencia-y-Plan-de-Mejora) | Competencias y acciones A05, A08, A09 | Cláusula 7 de 20000-1 y Transición de 12207 |

## 1. Calidad del producto (ISO/IEC 25010)

El SAU cubre 8 de las 9 características de ISO/IEC 25010:2023 con requisitos de meta medible. Todas se verifican en QA (1.5.1) o en la UAT (1.5.2); al 23/10/2026 ninguna está verificada todavía. Entre paréntesis, el nombre de la versión 2011 cuando cambió.

| Característica | Subcaracterística | Cómo la cumple el SAU | Requisito | Métrica y meta | Verificación |
| --- | --- | --- | --- | --- | --- |
| Adecuación funcional | Completitud funcional | Fichado, contingencia, justificaciones, roles, reportes y notificaciones | RS-01 a RS-16 | 100 % de los RS con caso de prueba aprobado | Trazabilidad + QA |
| Adecuación funcional | Corrección funcional | El registro coincide con la presencia real | RC-01, BR-01.1 | Error < 1 % sobre 500 registros | UAT con planilla paralela |
| Adecuación funcional | Pertinencia funcional | Fichado en pocos pasos | StR-08 | < 3 pasos y < 15 s | UAT |
| Eficiencia de desempeño | Comportamiento temporal | Respuesta del fichado y de reportes | RS-06, RS-09 | < 2 s por solicitud; reportes < 5 s | Prueba de carga (JMeter) |
| Eficiencia de desempeño | Capacidad | Picos de cambio de turno | RS-06 | 300 solicitudes/min, 0 % de timeouts | Prueba de carga |
| Eficiencia de desempeño | Utilización de recursos | Opera en un VPS de 1 vCPU y 4 GB | Restricción de presupuesto (TP4) | CPU y memoria sin saturar en la prueba de carga | Monitoreo del VPS |
| Compatibilidad | Interoperabilidad | Exporta reportes en PDF y Excel para usarlos en otras herramientas | RS-14 | 100 % de los archivos abren en Excel, LibreOffice y lectores PDF | QA de integración |
| Compatibilidad | Coexistencia | Funciona en el navegador del alumno junto con otras aplicaciones, sin instalar nada | StR-08 | Fichado completo con otras apps abiertas y permisos de cámara y ubicación activos | UAT |
| Capacidad de interacción (Usabilidad) | Operabilidad y aprendizaje | Sesión QR en un clic; interfaz simple | StR-04, RC-04 | QR visible en < 10 s; SUS ≥ 70 y 85 % "fácil de usar" | Encuesta SUS en UAT |
| Capacidad de interacción (Usabilidad) | Protección contra errores de usuario | Bloquea doble fichado y envío sin consentimiento | RS-04, RS-12 | 0 registros duplicados | QA unitarias |
| Capacidad de interacción (Usabilidad) | Asistencia al usuario | Avisa si la ubicación está desactivada y deriva al registro manual | TP4 Alcance; TP2 punto 9 | Mensaje en el 100 % de los rechazos por GPS | QA + UAT |
| Fiabilidad | Disponibilidad | Activo durante el dictado de clases | RS-08 | Uptime ≥ 99 % (UAT + 72 h) | Monitoreo de uptime |
| Fiabilidad | Tolerancia a fallos | Registro manual ante falta de móvil o red; tolera 30 s de latencia | RS-07, RS-11 | Fichado aprobado con 30 s de latencia | Prueba con red limitada a 3G |
| Fiabilidad | Ausencia de fallos (Madurez) | Ningún error crítico en producción | CA-01 | 0 errores críticos abiertos | Registro de bugs (1.5.3) |
| Fiabilidad | Capacidad de recuperación | Respaldo semanal del plan del VPS | TP2 punto 11 | Restauración probada al menos una vez | SIN PRUEBA PLANIFICADA |
| Seguridad | Confidencialidad | Solo alumno, docente y administrador ven el adjunto médico | RS-13, BR-02 | 100 % de accesos cruzados denegados | QA de seguridad |
| Seguridad | Integridad | Historial de fichadas inmutable | BR-04 | 0 modificaciones sin rol administrador | Prueba sobre la base de datos |
| Seguridad | Autenticidad | QR firmado por el servidor (10 s); geofencing | RS-01, RS-02, RS-07 | 0 registros fuera del campus o de la ventana | Pruebas negativas (BR-01.2) |
| Seguridad | Responsabilidad y no repudio | Registros manuales y decisiones con usuario y fecha | RS-11, RS-13 | 100 % con autoría | QA de integración |
| Seguridad | Resistencia | Anti-spoofing: precisión inconsistente y saltos imposibles | TP2 punto 4.2 | 0 ubicaciones simuladas aceptadas | QA de seguridad |
| Mantenibilidad | Modularidad y modificabilidad | Arquitectura en capas | StR-12; TP4 Entregables | Cualquier integrante interviene en cualquier módulo | Revisión de código |
| Mantenibilidad | Capacidad de prueba | Pruebas unitarias y de integración por módulo | PDT 1.5.1 | Casos de prueba por cada RS | Informe de QA |
| Flexibilidad (Portabilidad) | Instalabilidad | Scripts schema.sql y seeds.sql; despliegue en VPS | PDT 1.3.2, 1.6.1 | Instalación completa siguiendo el manual | Ensayo de despliegue (A05) |
| Flexibilidad (Portabilidad) | Adaptabilidad y escalabilidad | Funciona en Chrome y Safari (Android 9+, iOS 13+) y admite NFC en la v1.1; el VPS se amplía si los reportes superan 5 s | StR-11, RS-10, R08 | 100 % del flujo en esos navegadores; upgrade del VPS sin cambios de código | UAT + contingencia de R08 |
| Seguridad operacional (safety) | — | No aplica: el SAU no controla equipos ni puede dañar personas o bienes | — | — | — |

La capacidad de recuperación es la subcaracterística más débil: hay respaldo semanal, pero ningún PDT prueba restaurarlo. Se propone sumar una prueba de restauración a 1.6.1.

## 2. Operación y gobernanza del servicio (ISO/IEC 20000-1)

Promedio **1,3 sobre 4** en 24 requisitos de ISO/IEC 20000-1:2018. Transición, cambios y seguridad están definidos (nivel 2). Catálogo, niveles de servicio, incidentes, problemas y continuidad tienen nivel 0 o 1: los documentos terminan en el H6 y nadie quedó a cargo de operar el servicio.

**Escala:** 0 = no existe · 1 = informal o solo mencionado · 2 = definido en documentos del proyecto · 3 = implementado con evidencia · 4 = medido y mejorado.

| Cláusula / proceso | Evidencia en el proyecto | Nivel | Brecha y propuesta |
| --- | --- | --- | --- |
| 4 Contexto y alcance del SGS | Partes interesadas (Comunicaciones); alcance del producto (TP4) | 2 | Declarar el alcance del servicio: sedes, comisiones y horario de cursada |
| 5 Liderazgo y política | Secretaría como Sponsor y futura dueña; administrador desde el H6 (RTP-03) | 1 | Falta política de gestión del servicio y un dueño con nombre |
| 6 Planificación | Matriz de riesgo con riesgos del proyecto (R01 a R08) | 1 | Agregar riesgos de operación: caída del VPS, vencimiento del dominio, baja del administrador |
| 7 Soporte (recursos y competencia) | [TP ISII-011](Matriz-de-Competencia-y-Plan-de-Mejora); manuales (1.6.2); Confluence | 2 | Reevaluar al administrador tras el traspaso (A08) |
| 8.1 Planificación y control operacional | Solo planificación del proyecto | 1 | Rutinas: alta de comisiones por cuatrimestre, revisión de respaldos, renovaciones |
| 8.2.4 Catálogo de servicios | No existe | 0 | Publicar 3 servicios: Registro de asistencia, Gestión de justificaciones, Reportes y notificaciones |
| 8.2.5 Gestión de activos | Matriz de adquisiciones: VPS, dominio, SSL, titularidad a la UNViMe | 2 | Registrar renovaciones del VPS (mensual) y del dominio (anual) |
| 8.2.6 Gestión de la configuración | Repositorio Git; versiones en Confluence | 1 | Documentar la configuración de producción (versiones, variables, parámetros de geofencing) |
| 8.3.2 Relación con el negocio | Informes quincenales, solo hasta el H6 | 1 | Revisión del servicio por cuatrimestre con la Secretaría |
| 8.3.3 Niveles de servicio | 99 % medido solo en UAT y 72 h (RS-08) | 1 | Acordar un SLA: disponibilidad en horario de cursada y tiempos de respuesta por prioridad |
| 8.3.4 Proveedores | Matriz de adquisiciones con contratos y proveedores precalificados | 2 | Controlar el uptime de Hostinger contra el SLA |
| 8.4.1 Presupuesto y contabilidad | ~US$ 4,99/mes + dominio anual (TP2 punto 11) | 1 | Definir quién paga VPS y dominio después del H6 |
| 8.4.2 y 8.4.3 Demanda y capacidad | RS-06; contingencia de R08 | 2 | Medir la carga real del primer cuatrimestre |
| 8.5.1 Gestión de cambios | Plan de Gestión de Cambios con comité, tipos y urgentes | 2 | Extenderlo a la operación: el Comité se disuelve al cerrar el proyecto |
| 8.5.2 Diseño y transición | PDT 1.6.1 a 1.6.3; RTP-01 a RTP-03 | 2 | Ver punto 3 (12207) |
| 8.5.3 Liberación y despliegue | 1.6.1; Pull Requests con aviso en Discord | 2 | Plan de vuelta atrás (rollback) por versión |
| 8.6.1 Gestión de incidentes | Error crítico definido (TP2 punto 13); bugs solo en QA y UAT (1.5.3) | 1 | Canal de soporte y prioridades: P1 = error crítico |
| 8.6.2 Cumplimiento de solicitudes | Altas y bajas desde el panel (StR-13) | 2 | Definir quién pide altas y en qué plazo |
| 8.6.3 Gestión de problemas | No existe | 0 | Analizar la causa raíz de incidentes repetidos (por ejemplo, rechazos de GPS) |
| 8.7.1 Disponibilidad | Meta de 99 %, sin monitoreo después de 72 h | 1 | Monitor de uptime permanente con alerta al administrador |
| 8.7.2 Continuidad | Registro manual (degradación); respaldo semanal | 1 | Fijar RPO y RTO y probar una restauración |
| 8.7.3 Seguridad de la información | Ley N.º 25.326, roles, consentimiento, SSL (BR-02, RS-12, RS-13) | 2 | Revisión periódica de accesos y registro de auditoría |
| 9 Evaluación del desempeño | Métricas del proyecto (TP2 punto 6) | 1 | Informe por cuatrimestre: uptime, incidentes, tiempos, satisfacción |
| 10 Mejora | Lecciones aprendidas en el Plan de Gestión de Cambios | 1 | Registro de mejoras revisado en cada informe |

Para llegar a nivel 2 en operación alcanzan 4 entregables en el PDT 1.6.3: catálogo de servicios, SLA, procedimiento de incidentes y plan de continuidad con prueba de restauración. Requiere una solicitud de cambio porque modifica la línea base del alcance.

## 3. Procesos de Transición, Operación y Mantenimiento (ISO/IEC/IEEE 12207)

La Transición está planificada en los PDT 1.6.1 a 1.6.3 (07/11 al 13/11/2026). La Operación y el Mantenimiento no tienen paquetes de trabajo: quedan a cargo de la UNViMe sin responsable ni procedimiento. Apartados 6.4.10, 6.4.12 y 6.4.13 de ISO/IEC/IEEE 12207:2017.

### Transición del software (6.4.10)

Propósito: instalar el sistema verificado en su entorno de operación y dejarlo en condiciones de ser operado.

| Actividad | Tareas en el SAU | PDT y responsable | Fechas | Brecha |
| --- | --- | --- | --- | --- |
| Preparar la transición | Contratar VPS y dominio; ensayo de despliegue (A05); checklist; manuales | Matriz de adquisiciones; 1.6.2 (MA); A05 (FB) | 26/10 al 10/11/2026 | Falta definir el origen y la carga inicial de alumnos, docentes y comisiones |
| Realizar la transición | PostgreSQL, schema.sql y seeds.sql, SSL y DNS; capacitar al administrador (A08) y a docentes (A09) | 1.6.1 (FB, JV); 1.6.3 (JV) | 07/11 al 13/11/2026 | Sin plan de vuelta atrás |
| Gestionar los resultados | 72 h de uptime antes de la firma; traspaso de credenciales y repositorio; Acta de Aceptación Definitiva | 1.6.1; 1.6.3 (JV, Lic. Muñoz) | 10/11 al 13/11/2026 | — |

### Operación del software (6.4.12)

Propósito: usar el sistema para entregar el servicio y dar soporte a sus usuarios.

| Actividad | Tareas en el SAU | Responsable | Frecuencia | Brecha |
| --- | --- | --- | --- | --- |
| Preparar la operación | Cargar comisiones y docentes; definir el radio de geofencing por sede | Administrador designado | Inicio de cada cuatrimestre | Procedimiento no escrito |
| Realizar la operación | Docentes habilitan sesiones, registran contingencias y revisan justificaciones; el sistema envía alertas | Docentes; sistema | Cada clase | — |
| Gestionar los resultados | Monitorear uptime y tiempos; revisar respaldos semanales | Administrador designado | Semanal | Sin monitoreo después de las 72 h |
| Dar soporte al cliente | Atender consultas de alumnos y docentes; derivar fallas | Sin asignar | Continua | No hay canal de soporte (20000-1, 8.6.1) |

### Mantenimiento del software (6.4.13)

Propósito: conservar la capacidad del sistema para entregar el servicio. Se usan los 4 tipos de ISO/IEC 14764.

| Actividad | Tareas en el SAU | Tipo | Origen | Brecha |
| --- | --- | --- | --- | --- |
| Preparar el mantenimiento | Designar responsable; transferir repositorio y documentación técnica | — | 1.6.3; StR-12 | El equipo es académico y se retira en el H6: falta responsable técnico |
| Realizar el mantenimiento | Corregir los bugs no críticos pendientes | Correctivo | 1.5.3 | Sin plazo ni responsable |
| Realizar el mantenimiento | Ajustar a nuevas versiones de navegadores, Android e iOS, o a cambios de la Ley N.º 25.326 | Adaptativo | StR-11; BR-02 | — |
| Realizar el mantenimiento | NFC en el cliente (v1.1); asistencia docente como fase posterior | Perfectivo | RS-10; TP2 punto 4.4 | Requiere nuevo proyecto o solicitud de cambio |
| Realizar el mantenimiento | Actualizar dependencias (npm audit), revisar índices y tolerancia de GPS | Preventivo | R05; R08 | — |
| Soporte logístico | Renovar VPS (mensual) y dominio (anual) | — | Matriz de adquisiciones | Sin presupuesto después del H6 |
| Gestionar los resultados | Registrar cada cambio y versión en Jira y Confluence | — | Plan de Gestión de Cambios | El plan cubre solo la vida del proyecto |

La brecha común a los tres procesos: falta un responsable técnico en la UNViMe después del H6. Se propone que el Acta de Aceptación Definitiva (1.6.3) lo nombre.

## 4. Capacidad del proceso de requisitos (ISO/IEC 33000)

El proceso de Definición y Gestión de Requisitos alcanza el **nivel 2 (Gestionado)**: se planifica y sus documentos se revisan, pero no sigue un proceso estándar de la organización. Se eligió porque todos los demás procesos parten de él.

| Campo | Valor |
| --- | --- |
| Proceso evaluado | Necesidades y requisitos de las partes interesadas (12207, 6.4.2) y requisitos del sistema/software (6.4.3) |
| Marco de medición | ISO/IEC 33020: atributos PA 1.1 a PA 5.2, escala N-P-L-F |
| Evidencia | Acta TP2, Requisitos TP3, Alcance TP4, EDT TP5, Trazabilidad TP7, Correcciones de coherencia |
| Tipo | Autoevaluación del equipo |
| Evaluador | Valentín Nolasco (Inspector de Calidad) |
| Limitación | El evaluador fue corresponsable de 1.2.1: la evaluación no es independiente |

**Escala:** N = no logrado (0 a 15 %) · P = parcialmente (más de 15 a 50 %) · L = ampliamente (más de 50 a 85 %) · F = totalmente (más de 85 %). Un nivel se alcanza cuando sus atributos son L o F y los de niveles inferiores son F.

| Nivel | Atributo | Evidencia | Debilidad | Calificación |
| --- | --- | --- | --- | --- |
| 1 | PA 1.1 Ejecución | Necesidades por interesado (TP2 punto 3); 6 BR, 13 StR, 16 RS, 3 RTP, 4 RP y 7 RC con prioridad y criterio; trazabilidad de los 49 requisitos al EDT y a pruebas ([TP7](Matriz-de-Trazabilidad), completada el 23/10/2026) | Antes de esta evaluación, TP7 omitía 8 de los 49 requisitos (cobertura del 84 %); no hay registro escrito de la aprobación del SRS en el H1 | F |
| 2 | PA 2.1 Gestión de la ejecución | PDT 1.2.1 (45 h) y 1.2.2 (10 h) con fechas, responsables y aprobador | Sin horas reales; 6 de 16 RS (37,5 %) agregados después de la línea base del H1 sin solicitud de cambio | L |
| 2 | PA 2.2 Gestión de productos de trabajo | ISO 29148 como norma; historial de versiones (TP3 v16, TP7 v21); 49 correcciones cerradas, 25 sobre requisitos | El SRS no tiene tabla de versiones ni de aprobación; la checklist de coherencia marcaba como corregidos ítems que no lo estaban (ver debajo) | L |
| 3 | PA 3.1 Definición del proceso | Plantillas de la cátedra; parte del control en el Plan de Gestión de Cambios | No hay procedimiento estándar de requisitos | P |
| 3 | PA 3.2 Despliegue del proceso | Mismo formato BR/StR/RS en TP3 y TP7 | No se aplica desde un estándar ni con criterios de adaptación | P |
| 4 | PA 4.1 y 4.2 | — | Sin métricas ni límites de control | N |
| 5 | PA 5.1 y 5.2 | — | Sin análisis de causas comunes de variación | N |

**Defectos encontrados en esta evaluación y corregidos en Confluence el 23/10/2026:**

- [TP7](Matriz-de-Trazabilidad) omitía BR-01.2, BR-04, BR-05, StR-02, StR-09, StR-11, StR-12 y StR-13, aunque la checklist de coherencia los marcaba como agregados, y usaba "BR-01", que no existe en TP3. Se agregaron las 8 filas y BR-01 pasó a BR-01.1.
- En el [TP3](Documentos-de-Requisitos), StR-09 derivaba de "BR-01.3" y varios StR de "BR-01", que no existen. Se corrigieron a BR-01.1 y BR-01.2.
- El [TP2](Acta-de-Constitucion-del-Proyecto), punto 6, pedía reportes en menos de 10 s. Se unificó en menos de 5 s, como RS-09, StR-01 y TP4.
- El escenario de RS-06 en TP7 inyectaba 500 solicitudes/min. Se corrigió a 300.
- El PDT 1.2.2 del [EDT](Diagrama-EDT-WBS) decía "NEG/RI" y "RS-01 a 10". Se corrigió a BR/StR/RS y RS-01 a RS-16.

Antes de las correcciones, PA 1.1 quedaba en L (cobertura de trazabilidad del 84 %) y el proceso en nivel 1. La tabla califica el estado corregido. Que la checklist diera por hechas correcciones pendientes también sostiene el L de PA 2.2: las revisiones no se verifican.

| Nivel | Definición | ¿Se cumple? |
| --- | --- | --- |
| 0 Incompleto | No se ejecuta o no logra sus salidas | No aplica: logra sus salidas |
| 1 Ejecutado | Logra los resultados de forma reactiva o artesanal | Sí (PA 1.1 = F) |
| **2 Gestionado** | **Se planifica, monitorea y ajusta; entregables controlados** | **Sí (PA 2.1 = L, PA 2.2 = L)** |
| 3 Establecido | Usa un proceso estándar de la organización | No (PA 3.1 y 3.2 = P) |
| 4 Predecible | Opera con límites de control cuantitativos | No |
| 5 En optimización | Mejora continua por análisis cuantitativo | No |

### Acciones para alcanzar el nivel 3

| Acción | Atributo | Responsable | Fecha |
| --- | --- | --- | --- |
| Escribir el procedimiento estándar de requisitos: relevamiento, especificación ISO 29148, revisión, aprobación del Sponsor y línea base | PA 3.1 | MA | 06 Nov 2026 |
| Agregar al SRS una tabla de versiones y el registro de aprobación del H1 | PA 2.2 | MA | 30 Oct 2026 |
| Checklist de calidad de requisitos (necesario, no ambiguo, verificable, trazable) aplicada al TP3 | PA 2.2, PA 3.2 | VN | 30 Oct 2026 |
| Todo cambio a requisitos con línea base como solicitud de cambio en Jira (etiqueta solicitud-cambio) | PA 2.1 | JV | Desde 26 Oct 2026 |
| Medir volatilidad de requisitos, defectos por revisión y cobertura de trazabilidad, como base para el nivel 4 | PA 4.1 | VN | Desde 26 Oct 2026 |

**🧵 Hilo de calidad — paso 2 de 2**

← **Viene de:** [TP ISII-011 Matriz de competencia](Matriz-de-Competencia-y-Plan-de-Mejora): con el equipo capacitado, se evalúa la calidad de lo que entrega y del servicio que queda operando.

**Cierre del hilo:** las brechas de operación (SLA, incidentes, continuidad, responsable de mantenimiento) vuelven a la [Gestión de cambios](Gestion-de-Cambios) como solicitudes sobre el PDT 1.6.3.

---

*Fuente: [Confluence – Calidad del Producto y del Servicio (ISO 25010 · 20000-1 · 12207 · 33000)](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/21495810)*
