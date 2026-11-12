# Matriz de tiempo

**Navegación:** [EDT/WBS (TP5)](Diagrama-EDT-WBS) · [Actividades (TP8)](Identificacion-y-Secuenciamiento-de-Actividades) · [Matriz de riesgo](Matriz-de-Riesgo) · **Matriz de tiempo** · [Matriz de costo](Matriz-de-Costo)

| **CONTROL DE VERSIONES** |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | FB | JV | JV | 25 Sep 2026 | Versión original |

# MATRIZ DE TIEMPO – RAMAS 1.1 Y 1.4

| NOMBRE DEL PROYECTO | SIGLAS DEL PROYECTO |
| --- | --- |
| Sistema de Control de Asistencia UNViMe | SAU |

Las actividades del [TP N°8](Identificacion-y-Secuenciamiento-de-Actividades) suman **265 horas-hombre de desarrollo**. Si ocurren todos los [riesgos asociados](Matriz-de-Riesgo), se agregan **59 horas-hombre de resolución**, con un máximo de **324 horas-hombre**.

**CÁLCULO:** Horas totales = Personas × Días × Horas por día. Cuando una actividad tiene dos grupos de recursos con distinta dedicación, los valores se separan con "/" en el mismo orden que los responsables.

## Rama 1.1: Dirección y Gestión del Proyecto

| Código | Actividad | DESARROLLO DE LA ACTIVIDAD | Riesgo | RESOLUCIÓN SI OCURRE EL RIESGO | Horas totales (desarrollo + riesgo) |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Responsables | Personas | Días | Horas por día | Horas totales | Responsables | Días | Horas por día | Horas totales |  |  |  |  |
| **1.1.1 Project Charter** |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.1.1.A01 | Reunión de alineación | JV (Lic. Muñoz participa) | 1 | 1 | 2 | 2 | R01 – Medio 8 | JV (1) | 1 | 1 | 1 | 3 |
| 1.1.1.A02 | Elaborar borrador Charter | JV / FB, MA, VN | 1 / 3 | 1 / 2 | 3 / 2,5 | 3 + 15 = 18 | Sin riesgo | — | — | — | 0 | 18 |
| 1.1.1.A03 | Revisión y firma formal | JV / FB, MA, VN (Lic. Muñoz firma) | 1 / 3 | 1 / 1 | 2 / 1 | 2 + 3 = 5 | R01 – Medio 8 | JV (1) | 2 | 1 | 2 | 7 |
| **Subtotal 1.1.1** | **25** |  | **3** | **28** |  |  |  |  |  |  |  |  |
| **1.1.2 Informes Quincenales** |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.1.2.A01 | Consolidar avances | FB, MA, VN | 3 | 6 | 0,5 | 9 | Sin riesgo | — | — | — | 0 | 9 |
| 1.1.2.A02 | Redactar informe | JV | 1 | 6 | 1,5 | 9 | Sin riesgo | — | — | — | 0 | 9 |
| 1.1.2.A03 | Envío a Sponsor | JV (Lic. Muñoz responde) | 1 | 2 | 1 | 2 | R02 – Medio 6 | JV (1) | 1 | 1 | 1 | 3 |
| **Subtotal 1.1.2** | **20** |  | **1** | **21** |  |  |  |  |  |  |  |  |
| **1.1.3 Control Cambios/Riesgos** |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.1.3.A01 | Monitoreo de riesgos | FB, MA, VN | 3 | 2 | 1 | 6 | R03 – Medio 9 | FB, MA, VN (3) | 1 | 2 | 6 | 12 |
| 1.1.3.A02 | Evaluar cambios | JV | 1 | 6 | 1 | 6 | Sin riesgo | — | — | — | 0 | 6 |
| 1.1.3.A03 | Elevación al Sponsor | JV | 1 | 3 | 1 | 3 | R02 – Medio 6 | JV (1) | 1 | 1 | 1 | 4 |
| **Subtotal 1.1.3** | **15** |  | **7** | **22** |  |  |  |  |  |  |  |  |
| **TOTAL RAMA 1.1** | **60** |  | **11** | **71** |  |  |  |  |  |  |  |  |

## Rama 1.4: Desarrollo Core y Avanzado

| Código | Actividad | DESARROLLO DE LA ACTIVIDAD | Riesgo | RESOLUCIÓN SI OCURRE EL RIESGO | Horas totales (desarrollo + riesgo) |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Responsables | Personas | Días | Horas por día | Horas totales | Responsables | Días | Horas por día | Horas totales |  |  |  |  |
| **1.4.1 Módulo Usuarios** |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.4.1.A01 | Autenticación | FB, MA | 2 | 5 | 1,5 | 15 | Sin riesgo | — | — | — | 0 | 15 |
| 1.4.1.A02 | Middleware roles | FB, MA | 2 | 5 | 1,5 | 15 | R04 – Medio 8 | FB, MA (2) | 2 | 2 | 8 | 23 |
| 1.4.1.A03 | Vistas base | JV / FB | 1 / 1 | 2 / 3 | 2 / 2 | 4 + 6 = 10 | R04 – Medio 8 | FB (1) | 1 | 2 | 2 | 12 |
| **Subtotal 1.4.1** | **40** |  | **10** | **50** |  |  |  |  |  |  |  |  |
| **1.4.2 Módulo Fichado QR** |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.4.2.A01 | Frontend cámara | MA, FB | 2 | 5 | 2,5 | 25 | Sin riesgo | — | — | — | 0 | 25 |
| 1.4.2.A02 | API Geofencing | MA, FB / VN | 2 / 1 | 5 / 5 | 2,5 / 2 | 25 + 10 = 35 | R05 – Muy alto 16 | MA, FB, VN (3) | 2 | 2 | 12 | 47 |
| 1.4.2.A03 | Anti-spoofing | MA, FB | 2 | 5 | 2,5 | 25 | R05 – Muy alto 16 | MA, FB (2) | 1 | 2 | 4 | 29 |
| **Subtotal 1.4.2** | **85** |  | **16** | **101** |  |  |  |  |  |  |  |  |
| **1.4.3 Módulo Contingencia** |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.4.3.A01 | Vista docentes | VN | 1 | 5 | 2 | 10 | R06 – Medio 6 | VN (1) | 1 | 2 | 2 | 12 |
| 1.4.3.A02 | Backend excepciones | VN | 1 | 5 | 2 | 10 | Sin riesgo | — | — | — | 0 | 10 |
| **Subtotal 1.4.3** | **20** |  | **2** | **22** |  |  |  |  |  |  |  |  |
| **1.4.4 Justificaciones** |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.4.4.A01 | Carga adjuntos | FB, MA | 2 | 5 | 1,5 | 15 | Sin riesgo | — | — | — | 0 | 15 |
| 1.4.4.A02 | Panel revisión | FB, MA | 2 | 3 | 2 | 12 | R07 – Medio 9 | FB, MA (2) | 2 | 2 | 8 | 20 |
| 1.4.4.A03 | Archivo seguro | FB, MA | 2 | 2 | 2 | 8 | Sin riesgo | — | — | — | 0 | 8 |
| **Subtotal 1.4.4** | **35** |  | **8** | **43** |  |  |  |  |  |  |  |  |
| **1.4.5 Reportes y Alertas** |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.4.5.A01 | SQL optimizado | VN, MA | 2 | 5 | 1 | 10 | R08 – Medio 8 | VN, MA (2) | 2 | 2 | 8 | 18 |
| 1.4.5.A02 | Exportación | VN, MA | 2 | 2 | 2 | 8 | R08 – Medio 8 | VN (1) | 2 | 2 | 4 | 12 |
| 1.4.5.A03 | Alertas mail | VN, MA | 2 | 2 | 1,75 | 7 | Sin riesgo | — | — | — | 0 | 7 |
| **Subtotal 1.4.5** | **25** |  | **12** | **37** |  |  |  |  |  |  |  |  |
| **TOTAL RAMA 1.4** | **205** |  | **48** | **253** |  |  |  |  |  |  |  |  |

## Resumen

| Rama | Horas de desarrollo | Horas de resolución de riesgos | Horas totales |
| --- | --- | --- | --- |
| 1.1 Dirección y Gestión del Proyecto | 60 | 11 | 71 |
| 1.4 Desarrollo Core y Avanzado | 205 | 48 | 253 |
| **TOTAL** | **265** | **59** | **324** |

## Justificación

- **Horas de desarrollo:** respetan las horas por paquete del [Diccionario WBS del TP N°5](Diagrama-EDT-WBS) y los responsables del [TP N°8](Identificacion-y-Secuenciamiento-de-Actividades).
- **Informes quincenales (1.1.2):** hay 6 envíos entre el 21/08 y el 15/11/2026 (días 15 y 30), por eso sus actividades duran 6 días de trabajo.
- **Dedicación diaria:** entre 0,5 y 2,5 horas por día por persona, porque el equipo trabaja en paralelo con otras materias.
- **Resolución de riesgos:** las horas corresponden al plan de contingencia de cada riesgo en la [Matriz de riesgo](Matriz-de-Riesgo). Solo se consumen si el riesgo ocurre.
- **R05 es el riesgo con más horas de resolución (16 h):** recalibrar la validación GPS requiere sumar a VN para repetir las pruebas de campo. Ver su evaluación en el [Registro de riesgos](Matriz-de-Riesgo).

## Justificación de la estimación por actividad

Cada estimación sale de cuántas personas trabajan, cuántos días y cuántas horas por día, dentro del rango de 0,5 a 2,5 h diarias que permite la cursada en paralelo. Las actividades más complejas o centrales del sistema reciben la dedicación diaria máxima; las de gestión, la mínima.

| Código | Actividad | Cálculo | Por qué ese tiempo |
| --- | --- | --- | --- |
| **Rama 1.1: Dirección y Gestión del Proyecto** |  |  |  |
| 1.1.1.A01 | Reunión de alineación | 1 × 1 × 2 = 2 h | Es una única reunión con el Sponsor. Dos horas alcanzan para acordar alcance, recursos y fecha de firma. |
| 1.1.1.A02 | Elaborar borrador Charter | JV 1 × 1 × 3 + equipo 3 × 2 × 2,5 = 18 h | El equipo redacta en paralelo las secciones del Acta durante dos jornadas. JV dedica 3 h a consolidar y unificar criterios. |
| 1.1.1.A03 | Revisión y firma formal | JV 1 × 1 × 2 + equipo 3 × 1 × 1 = 5 h | JV incorpora las observaciones del Sponsor. Cada integrante revisa su sección durante una hora. |
| 1.1.2.A01 | Consolidar avances | 3 × 6 × 0,5 = 9 h | Son 6 informes quincenales. Cada integrante dedica media hora por informe a reportar su avance. |
| 1.1.2.A02 | Redactar informe | 1 × 6 × 1,5 = 9 h | JV redacta los 6 informes, a razón de 1,5 h cada uno. |
| 1.1.2.A03 | Envío a Sponsor | 1 × 2 × 1 = 2 h | El envío en sí es breve. Las 2 h cubren el procesamiento del feedback en las instancias en que el Sponsor devuelva observaciones. |
| 1.1.3.A01 | Monitoreo de riesgos | 3 × 2 × 1 = 6 h | Cada desarrollador actualiza en el registro los riesgos de sus PDT en dos sesiones de revisión. |
| 1.1.3.A02 | Evaluar cambios | 1 × 6 × 1 = 6 h | JV analiza las solicitudes de cambio una hora en cada uno de los 6 hitos (H1 a H6). |
| 1.1.3.A03 | Elevación al Sponsor | 1 × 3 × 1 = 3 h | Se prevén hasta 3 solicitudes que superen el umbral del 10 % y deban elevarse. |
| **Rama 1.4: Desarrollo Core y Avanzado** |  |  |  |
| 1.4.1.A01 | Autenticación | 2 × 5 × 1,5 = 15 h | Hash de contraseñas y tokens con librerías estándar: trabajo acotado a una semana hábil. |
| 1.4.1.A02 | Middleware roles | 2 × 5 × 1,5 = 15 h | Tres roles con permisos distintos, más las pruebas de acceso cruzado que validan el PDT. |
| 1.4.1.A03 | Vistas base | JV 1 × 2 × 2 + FB 1 × 3 × 2 = 10 h | JV define la estructura de las vistas según los prototipos (4 h) y FB las implementa (6 h). |
| 1.4.2.A01 | Frontend cámara | 2 × 5 × 2,5 = 25 h | Es la funcionalidad central del sistema y debe funcionar en navegadores de distintos celulares, por eso recibe la dedicación diaria máxima. |
| 1.4.2.A02 | API Geofencing | MA, FB 2 × 5 × 2,5 + VN 1 × 5 × 2 = 35 h | Incluye el cálculo de distancia al punto central del campus, la tolerancia de 50 m y la validación del timestamp del token. Se fijó en 5 días para que el PDT 1.4.2 entre en 15 días hábiles; para cubrir las 35 h del EDT sin superar 2,5 h diarias se suma VN (participante de 1.4.2 en el EDT), que prueba el cálculo de distancia con puntos reales. |
| 1.4.2.A03 | Anti-spoofing | 2 × 5 × 2,5 = 25 h | Controles del servidor sobre la precisión reportada y los saltos de posición imposibles, que requieren pruebas con ubicaciones simuladas. |
| 1.4.3.A01 | Vista docentes | 1 × 5 × 2 = 10 h | Una sola vista (lista de alumnos por comisión) a cargo de VN. |
| 1.4.3.A02 | Backend excepciones | 1 × 5 × 2 = 10 h | Lógica de marcación manual sobre el modelo de asistencia ya existente. |
| 1.4.4.A01 | Carga adjuntos | 2 × 5 × 1,5 = 15 h | Formulario de subida con validación de formato (PDF/JPG) y tamaño. |
| 1.4.4.A02 | Panel revisión | 2 × 3 × 2 = 12 h | Tres estados (pendiente, aprobada, rechazada) sobre datos que ya carga 1.4.4.A01. |
| 1.4.4.A03 | Archivo seguro | 2 × 2 × 2 = 8 h | Almacenamiento con acceso restringido según la Ley 25.326; reutiliza el control de roles de 1.4.1. |
| 1.4.5.A01 | SQL optimizado | 2 × 5 × 1 = 10 h | Consultas sobre los índices previstos en el Modelo ER (1.3.2). Se reparte en 5 días para medir tiempos de respuesta entre iteraciones. |
| 1.4.5.A02 | Exportación | 2 × 2 × 2 = 8 h | Plantillas de PDF y Excel con librerías estándar. |
| 1.4.5.A03 | Alertas mail | 2 × 2 × 1,75 = 7 h | Servicio de envío programado de notificaciones por inasistencias. |

## Planes de contingencia

Cada plan se activa solo si se cumple su disparador. Las horas de cada acción son las de la columna «Resolución si ocurre el riesgo» de las tablas anteriores (Personas × Días × Horas por día). El costo de cada plan está en la [Matriz de costo](Matriz-de-Costo) y la evaluación de cada riesgo en la [Matriz de riesgo](Matriz-de-Riesgo).

| Riesgo | Disparador | Acciones de contingencia | Responsables | Horas | Efecto en el cronograma |
| --- | --- | --- | --- | --- | --- |
| **R01** – Demora en la firma del Acta | El Sponsor no confirma la reunión o la firma 3 días hábiles antes de la fecha impuesta. | 1) JV reprograma la reunión y envía una versión resumida del Acta (1.1.1.A01: 1 × 1 × 1 = 1 h).<br>2) JV gestiona la firma por un medio alternativo e incorpora las últimas observaciones (1.1.1.A03: 1 × 2 × 1 = 2 h). | JV | 3 | Se absorbe dentro del H1 si la demora es menor a una semana. |
| **R02** – Falta de retroalimentación del Sponsor | No hay respuesta a los 5 días hábiles del envío. | 1) JV envía un recordatorio y propone una reunión breve (1.1.2.A03: 1 h).<br>2) JV vuelve a elevar la solicitud de cambio con un resumen de impacto (1.1.3.A03: 1 h).<br>Mientras tanto el equipo sigue trabajando con la versión vigente. | JV | 2 | No bloquea el trabajo. |
| **R03** – Subregistro de riesgos menores | En un cierre de hito aparece un desvío que no figuraba en el registro. | Revisión extraordinaria del registro: cada desarrollador revisa sus PDT y carga los riesgos menores omitidos (1.1.3.A01: 3 × 1 × 2 = 6 h). | FB, MA, VN | 6 | Dentro del hito en curso. |
| **R04** – Fallas de control de acceso | Falla una prueba de acceso cruzado en QA (un rol accede a vistas de otro). | 1) FB y MA corrigen el middleware y repiten las pruebas cruzadas para los 3 roles (1.4.1.A02: 2 × 2 × 2 = 8 h).<br>2) FB ajusta las vistas que exponían funciones de otro rol (1.4.1.A03: 1 × 1 × 2 = 2 h). | FB, MA | 10 | Dentro del período de desarrollo, antes del pase a producción. |
| **R05** – Imprecisión del GPS | En las pruebas de campo se rechazan fichajes válidos de forma recurrente o se acepta un fichaje fuera del radio. | 1) Recalibración en campo: MA, FB y VN repiten pruebas en aulas interiores con celulares de gama baja y ajustan la tolerancia y el umbral de precisión (1.4.2.A02: 3 × 2 × 2 = 12 h).<br>2) MA y FB ajustan los umbrales anti-spoofing para no rechazar fichajes legítimos (1.4.2.A03: 2 × 1 × 2 = 4 h).<br>Mientras dura la recalibración, los alumnos rechazados se derivan al registro manual docente (1.4.3). | MA, FB, VN | 16 | Se resuelve dentro del H3, donde está prevista la calibración del GPS. |
| **R06** – Resistencia del docente a la interfaz manual | El docente de referencia no logra completar el registro manual sin ayuda. | VN simplifica la vista (menos pasos) y prepara una guía rápida de uso (1.4.3.A01: 1 × 1 × 2 = 2 h). | VN | 2 | Sin efecto en hitos. |
| **R07** – Ambigüedad en reglas de justificaciones | El Sponsor define o cambia las reglas de aprobación de justificaciones médicas. | FB y MA adaptan los estados y las reglas del panel de revisión (1.4.4.A02: 2 × 2 × 2 = 8 h). | FB, MA | 8 | Retrabajo dentro del período de desarrollo, sin mover el hito. |
| **R08** – Reportes con tiempo mayor a 5 s | Una consulta de reportes supera los 5 s con el volumen de prueba. | 1) VN y MA agregan índices y reescriben las consultas lentas (1.4.5.A01: 2 × 2 × 2 = 8 h).<br>2) VN ajusta la exportación para generar por lotes (1.4.5.A02: 1 × 2 × 2 = 4 h).<br>3) Si la optimización no alcanza, se amplía el plan del VPS por un mes (sin horas adicionales; costo en la Matriz de costo). | VN, MA | 12 | Dentro del período de desarrollo, antes de la UAT. |
| **TOTAL** | **59** |  |  |  |  |

**🧵 Hilo del proyecto — paso 9 de 10**

← **Viene de:** [Matriz de riesgo](Matriz-de-Riesgo): los riesgos identificados aportan las horas de resolución de esta matriz.

**Sigue en:** [Matriz de costo](Matriz-de-Costo) → las horas multiplicadas por la tarifa de cada recurso dan el costo.

---

*Fuente: [Confluence – Matriz de tiempo](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/5373967)*
