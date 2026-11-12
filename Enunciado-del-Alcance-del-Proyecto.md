# Enunciado del Alcance del Proyecto

### 📌 1. Descripción y Propósito

- **Problema:** Limitaciones operativas del registro manual actual, incluyendo errores de carga, ausencia de trazabilidad y vulnerabilidad ante fichadas fraudulentas.
- **Solución:** Desarrollo de un sistema web centralizado que automatiza el control de asistencia mediante sesiones efímeras (QR/NFC) supervisadas por el docente y validadas por geolocalización.

### 🎯 2. Alcance

**Del Proyecto (Gestión e Ingeniería)**

- Ejecución del ciclo completo de desarrollo en un plazo máximo de 12 semanas.
- Ejecución del ciclo de vida del proyecto en 12 semanas (480 horas totales del equipo). Incluye la elaboración del [Project Charter](Acta-de-Constitucion-del-Proyecto), la [Especificación de Requisitos de Software (SRS)](Documentos-de-Requisitos), diseño de arquitectura y UML, scripts de base de datos PostgreSQL, desarrollo modular, [Pruebas de Calidad (QA)](Identificacion-y-Secuenciamiento-de-Actividades), [Pruebas de Aceptación del Cliente (UAT)](Matriz-de-Trazabilidad), confección de manuales y despliegue final en producción.

**Del Producto (Módulos del Sistema)**

- **Módulo de Fichado por QR (y Arquitectura NFC):** Implementación operativa del fichado por código QR en pantalla. La arquitectura del sistema dejará implementada y probada la capa lógica backend para la lectura de tokens NFC; las [pruebas de aceptación en campo (UAT)](Matriz-de-Trazabilidad) se realizarán sobre código QR, dándose por aceptado el módulo al validar dicho flujo.
- **Validación de Ubicación:** La ubicación se valida mediante la API de geolocalización GPS del dispositivo móvil del alumno. Se establece un radio de geofencing de **100 metros** alrededor del punto central de cada campus de la UNViMe. Si el usuario no otorga permisos de GPS, el sistema impedirá el fichaje autónomo y lo derivará al módulo de registro manual por docente
- Módulo de contingencia para registro manual operado por el docente.
- Sistema de autogestión, revisión y aprobación de justificaciones con documentación adjunta.
- Gestión de permisos basada en roles (alumno, docente, administrador).
- Generación de reportes de asistencia desglosados por: 1) Alumno (porcentaje de asistencia e historial anual), 2) Comisión/Materia (presentes, ausentes y faltas justificadas), y 3) Período lectivo (exportables en PDF y Excel).

### 📦 3. Entregables

**Artefactos del Proyecto**

- [Acta de Constitución del Proyecto (Project Charter)](Acta-de-Constitucion-del-Proyecto).
- [Especificación de Requisitos de Software (SRS)](Documentos-de-Requisitos) junto con diagramas de arquitectura.
- [Informes detallados de QA](Identificacion-y-Secuenciamiento-de-Actividades) y registro de corrección de bugs.
- Manuales de usuario y administrador.

**Entregables del Producto**

- **Entregables del Producto:** Repositorio de código fuente estructurado en arquitectura en capas (controladores, servicios, modelos/repositorios) para facilitar su mantenimiento, junto con scripts `.sql` para la creación y sembrado de la base de datos PostgreSQL.
- Sistema operativo desplegado en el entorno de producción.

### ✅ 4. Criterios de Aceptación

- **Precisión de Datos:** Tasa de error en el registro de asistencia inferior al **1%** (entendido el error como una discrepancia entre el estado registrado en el sistema y la presencia real), evaluada sobre un universo de al menos **500 registros de prueba** durante la fase de UAT, contrastando contra una planilla de control manual paralela.
- **Integridad de Fichado (Geofencing y Sesión):** 0 registros validados si el dispositivo se encuentra fuera del radio de **100 metros** delimitado desde el punto central del campus. Se contempla un margen de tolerancia técnica de **hasta 50 metros adicionales** sobre dicho perímetro para mitigar la imprecisión del GPS en dispositivos de gama baja (calibrado durante el Hito H3).
- **Rendimiento y Disponibilidad:** Reportes procesados en menos de 5 segundos por consulta y un *uptime* del 99%, medido durante la fase de UAT (Hito H5) y las primeras 72 horas del despliegue en producción.
- **Eficiencia Operativa:** Reducción del **70%** en el tiempo promedio de toma de asistencia por clase para una comisión estándar de 30 alumnos (pasando de una línea base de **5 minutos** mediante el dictado de lista manual a menos de **1,5 minutos** mediante el escaneo QR masivo).
- **Calidad de Software:** 0 incidentes de seguridad que vulneren datos personales y 0 errores críticos (fallas que impidan registrar asistencia) en producción.
- **Usabilidad (UAT):** Aprobación del **85%** de los participantes en la prueba piloto (muestra integrada por al menos 30 alumnos y 5 docentes) mediante la escala estándar **System Usability Scale (SUS)**, obteniendo un puntaje igual o superior a 70/100 puntos en la encuesta.

### 🏗️ 5. Supuestos

- Se asume que los estudiantes dispondrán de un dispositivo móvil con cámara funcional, navegador web, conexión a Internet y permisos de geolocalización habilitados durante el fichado.
- Se asume que el proyecto financiará, con cargo al presupuesto base aprobado por el patrocinador, el VPS (Hostinger KVM 1) y el dominio `.com.ar` requeridos para el despliegue final.
- Se asume que el equipo dedicará un total de **480 horas de trabajo grupal** (120 horas por persona) asignadas al proyecto sin costo monetario por su carácter académico.

### 🚫 6. Exclusiones

- Integración de analítica avanzada con IA (predicción de abandono o cruce de datos institucionales).
- Gestión y control de presentismo o liquidación de sueldos del cuerpo docente.
- Módulos de seguimiento académico, calificaciones o legajos de recursos humanos.
- Adquisición o provisión de nuevo hardware e infraestructura de red para el campus.

### 🚧 7. Restricciones Técnicas

- ***Seguridad Anti-Fraude (Geofencing y Gestión de Sesión)***:La validación de presencia combina un control espacial y un control de contexto lógico:
  **-Aislamiento Espacial (Campus)** Verifica mediante el GPS del dispositivo móvil que el alumno se encuentre dentro del perímetro del campus de la UNViMe (radio de 100 m con tolerancia de 50 m), complementado con validaciones del lado del servidor contra la simulación de ubicación (*Mock Location*): control de la precisión de GPS reportada por el dispositivo y detección de saltos de posición imposibles entre fichajes consecutivos.
  **-Aislamiento Lógico (Clase/Aula):** La validez del fichado se acota estrictamente a la **sesión de asistencia activa** abierta por el docente para su comisión y horario de cursada específico, impidiendo que el registro sea reutilizado o procesado fuera de la ventana de la clase
- **Concurrencia y Redes Móviles:** La arquitectura sobre el VPS básico debe soportar ráfagas de hasta **300 peticiones simultáneas por minuto** en cambios de turno. Para tolerar latencias de red móvil de hasta **30000 ms (30 segundos)**, el sistema evaluará la validez del registro según el marcador temporal (*timestamp*) del token QR firmado por el servidor al generar el código, y no según el reloj del cliente, que puede ser manipulado.
- **Cumplimiento Legal:** Aislamiento y protección estricta de datos personales y de salud (justificaciones) según la normativa de la Ley N.º 25.326.
- **Presupuesto:** La infraestructura se limita al techo financiero asignado, exigiendo bases de datos de código abierto y un uso optimizado de los recursos de un VPS básico.

**🧵 Hilo del proyecto — paso 4 de 10**

← **Viene de:** [Documento de Requisitos (TP3)](Documentos-de-Requisitos): los criterios de aceptación de esta página salen de esos requisitos.

**Sigue en:** [EDT/WBS (TP5)](Diagrama-EDT-WBS) → el alcance definido se descompone en paquetes de trabajo.

---

*Fuente: [Confluence – Enunciado del Alcance del Proyecto](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/851972)*
