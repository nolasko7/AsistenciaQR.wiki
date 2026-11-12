# Identificacion y secuenciamiento de actividades

| **NOMBRE DEL PROYECTO** | **SIGLAS DEL PROYECTO** |
| --- | --- |
| Sistema de Control de Asistencia UNViMe | SAU |

**Navegación:** [EDT/WBS (TP5)](Diagrama-EDT-WBS) · **Actividades (TP8)** · [Matriz de riesgo](Matriz-de-Riesgo) · [Matriz de tiempo](Matriz-de-Tiempo) · [Matriz de costo](Matriz-de-Costo)

### Rama 1.1: Dirección y Gestión del Proyecto

| Paquete de Trabajo |  | Actividad del Paquete de Trabajo |  |  | Act. Predecesora / Relación | Restricciones o Supuestos | Fecha Impuesta | Persona Responsable | Zona Geográfica | Tipo de Actividad | Secuenciamiento de Actividades | Costo | Riesgo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Código WBS** | **Nombre** | **Código** | **Nombre** | **Alcance del Trabajo de la Actividad** |  |  |  |  |  |  |  |  |  |
| 1.1.1 | Project Charter | 1.1.1.A01 | Reunión de alineación | Reunión con el Sponsor para definir alcance y recursos. | - |  | - | Julio Villegas / Lic. Muñoz | UNViMe | Time driven | `(1.1.1.A01) ➔ (1.1.1.A02)` | US$ 30 | [R01 – Medio 8](Matriz-de-Riesgo) |
|  |  | 1.1.1.A02 | Elaborar borrador Charter | Redactar documento de inicio del proyecto | 1.1.1.A01 | - | - | Equipo de Desarrollo | Remoto | Resource driven | `(1.1.1.A02) ➔ (1.1.1.A03)` | US$ 195 | Sin riesgo |
|  |  | 1.1.1.A03 | Revisión y firma formal | Revisar y firmar el [Acta de Inicio / Resolución](Acta-de-Constitucion-del-Proyecto) . | 1.1.1.A02 | Depende de la agenda del Sponsor . | 28/08/2026 (H1) | Lic. Muñoz | UNViMe | Resource driven | `(1.1.1.A03)` | US$ 60 | [R01 – Medio 8](Matriz-de-Riesgo) |
| 1.1.2 | Informes Quincenales | 1.1.2.A01 | Consolidar avances | Recopilar avance técnico del equipo de trabajo . | - | - | - | Equipo de Desarrollo | Remoto | Resource driven | `(1.1.2.A01) ➔ (1.1.2.A02)` | US$ 90 | Sin riesgo |
|  |  | 1.1.2.A02 | Redactar informe | Escribir reporte de estado quincenal . | 1.1.2.A01 | - | - | Julio Villegas | Remoto | Resource driven | `(1.1.2.A02) ➔ (1.1.2.A03)` | US$ 135 | Sin riesgo |
|  |  | 1.1.2.A03 | Envío a Sponsor | Enviar informe y procesar feedback . | 1.1.2.A02 | Sponsor responde en 5 días hábiles . | Días 15 y 30 | Julio Villegas / Lic. Muñoz | UNViMe/Remoto | Time driven | `(1.1.2.A03)` | US$ 30 | [R02 – Medio 6](Matriz-de-Riesgo) |
| 1.1.3 | Control Cambios/Riesgos | 1.1.3.A01 | Monitoreo de riesgos | Mantener actualizado el registro de riesgos . | - | Reporte proactivo del equipo . | - | Equipo de Desarrollo | Remoto | Resource driven | `(1.1.3.A01) ➔ (1.1.3.A02)` | US$ 60 | [R03 – Medio 9](Matriz-de-Riesgo) |
|  |  | 1.1.3.A02 | Evaluar cambios | Clasificar solicitudes según umbral del 10% . | 1.1.3.A01 | - | - | Julio Villegas | Remoto | Resource driven | `(1.1.3.A02) ➔ (1.1.3.A03)` | US$ 90 | Sin riesgo |
|  |  | 1.1.3.A03 | Elevación al Sponsor | Elevar solicitudes >10% para aprobación . | 1.1.3.A02 | - | - | Julio Villegas | Remoto | Time driven | `(1.1.3.A03)` | US$ 45 | [R02 – Medio 6](Matriz-de-Riesgo) |

### Rama 1.4: Desarrollo Core y Avanzado

| Paquete de Trabajo |  | Actividad del Paquete de Trabajo |  |  | Act. Predecesora / Relación | Restricciones o Supuestos | Fecha Impuesta | Persona Responsable | Zona Geográfica | Tipo de Actividad | Secuenciamiento de Actividades | Costo | Riesgo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Código WBS** | **Nombre** | **Código** | **Nombre** | **Alcance del Trabajo de la Actividad** |  |  |  |  |  |  |  |  |  |
| 1.4.1 | Módulo Usuarios | 1.4.1.A01 | Autenticación | Implementar hash de contraseñas y tokens . | - | Modelo ER no sufre cambios estructurales . | - | F. Blason / M. Aspilcueta | Remoto | Resource driven | `(1.4.1.A01) ➔ (1.4.1.A02)` | US$ 150 | Sin riesgo |
|  |  | 1.4.1.A02 | Middleware roles | Desarrollar control de accesos (RBAC) . | 1.4.1.A01 | - | - | F. Blason / M. Aspilcueta | Remoto | Resource driven | `(1.4.1.A02) ➔ (1.4.1.A03)` | US$ 150 | [R04 – Medio 8](Matriz-de-Riesgo) |
|  |  | 1.4.1.A03 | Vistas base | Construir vistas login/rol según prototipos . | 1.4.1.A02 | - | - | J. Villegas / F. Blason | Remoto | Resource driven | `(1.4.1.A03)` | US$ 120 | [R04 – Medio 8](Matriz-de-Riesgo) |
| 1.4.2 | Módulo Fichado QR | 1.4.2.A01 | Frontend cámara | Desarrollo del escáner en app web móvil . | [1.3.3](Diagrama-EDT-WBS) (FS) | Alumnos disponen de cámara móvil . | - | M. Aspilcueta / F. Blason | Remoto | Resource driven | `(1.4.2.A01) ➔ (1.4.2.A02)` | US$ 250 | Sin riesgo |
|  |  | 1.4.2.A02 | API Geofencing | Lógica de validación 100m + 50m margen . | 1.4.2.A01 y 1.4.1.A01 (ambas FS) | GPS habilitado . | - | M. Aspilcueta / F. Blason / V. Nolasco | Remoto | Resource driven | `(1.4.2.A02) ➔ (1.4.2.A03)` | US$ 350 | [R05 – Muy alto 16](Matriz-de-Riesgo) |
|  |  | 1.4.2.A03 | Anti-spoofing | Validaciones del servidor contra ubicación simulada (precisión reportada y saltos imposibles) . | 1.4.2.A02 | - | - | M. Aspilcueta / F. Blason | Remoto | Resource driven | `(1.4.2.A03)` | US$ 250 | [R05 – Muy alto 16](Matriz-de-Riesgo) |
| 1.4.3 | Módulo Contingencia | 1.4.3.A01 | Vista docentes | Lista de alumnos por comisión en pantalla . | [1.3.3](Diagrama-EDT-WBS) (FS) | Docente accede a web en clase . | - | Valentín Nolasco | Remoto | Resource driven | `(1.4.3.A01) ➔ (1.4.3.A02)` | US$ 100 | [R06 – Medio 6](Matriz-de-Riesgo) |
|  |  | 1.4.3.A02 | Backend excepciones | Lógica de marcación manual directa . | 1.4.3.A01 | - | - | Valentín Nolasco | Remoto | Resource driven | `(1.4.3.A02)` | US$ 100 | Sin riesgo |
| 1.4.4 | Justificaciones | 1.4.4.A01 | Carga adjuntos | Formulario de subida PDF/JPG para alumnos . | 1.4.1.A03 y 1.4.4.A03 | Documentación médica digitalizada . | - | F. Blason / M. Aspilcueta | Remoto | Resource driven | (1.4.4.A03) ➔ (1.4.4.A01) ➔ (1.4.4.A02) | US$ 150 | Sin riesgo |
|  |  | 1.4.4.A02 | Panel revisión | Panel docente (Pend/Aprob/Rechaz) . | 1.4.4.A01 | - | - | F. Blason / M. Aspilcueta | Remoto | Resource driven | (1.4.4.A03) ➔ (1.4.4.A01) ➔ (1.4.4.A02) | US$ 120 | [R07 – Medio 9](Matriz-de-Riesgo) |
|  |  | 1.4.4.A03 | Archivo seguro | Almacenamiento bajo Ley 25.326 . | 1.4.1.A03 | - | - | F. Blason / M. Aspilcueta | Remoto | Resource driven | (1.4.4.A03) ➔ (1.4.4.A01) ➔ (1.4.4.A02) | US$ 80 | Sin riesgo |
| 1.4.5 | Reportes y Alertas | 1.4.5.A01 | SQL optimizado | Consultas de presentismo < 5s . | [1.3.2 (PDT Modelo ER)](Diagrama-EDT-WBS) | Base de datos indexada . | - | V. Nolasco / M. Aspilcueta | Remoto | Resource driven | `(1.4.5.A01) ➔ (1.4.5.A02) ➔ (1.4.5.A03)` | US$ 100 | [R08 – Medio 8](Matriz-de-Riesgo) |
|  |  | 1.4.5.A02 | Exportación | Plantillas de generación PDF/Excel . | 1.4.5.A01 | - | - | V. Nolasco / M. Aspilcueta | Remoto | Resource driven | (1.4.5.A01) ➔ (1.4.5.A02) ➔ (1.4.5.A03) | US$ 80 | [R08 – Medio 8](Matriz-de-Riesgo) |
|  |  | 1.4.5.A03 | Alertas mail | Servicio de notificaciones por inasistencias . | 1.4.5.A02 | - | - | V. Nolasco / M. Aspilcueta | Remoto | Resource driven | (1.4.5.A01) ➔ (1.4.5.A02) ➔ (1.4.5.A03) | US$ 70 | Sin riesgo |

### Costo total: US$ 2.805 (sin contingencia)

### Costo total: US$ 3.089 (con contingencia de US$ 284, ver [Matriz de costo](Matriz-de-Costo))

**🧵 Hilo del proyecto — paso 7 de 10**

← **Viene de:** [Matriz de Trazabilidad (TP7)](Matriz-de-Trazabilidad): cada requisito quedó vinculado a un paquete de la EDT; acá esos paquetes se bajan a actividades concretas.

**Sigue en:** [Matriz de riesgo](Matriz-de-Riesgo) → sobre estas 23 actividades se identifican y evalúan los riesgos.

---

*Fuente: [Confluence – Identificacion y secuenciamiento de actividades](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/4620289)*
