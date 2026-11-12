# Matriz de costo

**Navegación:** [EDT/WBS (TP5)](Diagrama-EDT-WBS) · [Actividades (TP8)](Identificacion-y-Secuenciamiento-de-Actividades) · [Matriz de riesgo](Matriz-de-Riesgo) · [Matriz de tiempo](Matriz-de-Tiempo) · **Matriz de costo**

| **CONTROL DE VERSIONES** |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | FB | JV | JV | 25 Sep 2026 | Versión original |

# MATRIZ DE COSTO – RAMAS 1.1 Y 1.4

| NOMBRE DEL PROYECTO | SIGLAS DEL PROYECTO |
| --- | --- |
| Sistema de Control de Asistencia UNViMe | SAU |

El desarrollo de las ramas 1.1 y 1.4 cuesta **US$ 2.805** (línea base). La reserva de contingencia se calcula por valor esperado (probabilidad × costo de resolver cada riesgo) y suma **US$ 284** (10,1 % de la línea base), lo que da un **presupuesto total de US$ 3.089**. Si ocurrieran todos los riesgos, su resolución sumaría US$ 620 (escenario máximo: US$ 3.425).

## 1. Costo unitario de los recursos

| Recurso | Rol | Unidad | Valor de la hora |
| --- | --- | --- | --- |
| JV – Julio Villegas | Director de Proyecto / Arquitecto | Hr - H | US$ 15 |
| FB – Francisco Blason | Desarrollador | Hr - H | US$ 10 |
| MA – Matías Aspilcueta | Desarrollador / Analista | Hr - H | US$ 10 |
| VN – Valentín Nolasco | Desarrollador / QA | Hr - H | US$ 10 |
| Lic. Muñoz | Sponsor | Hr - H | Sin costo imputado (tiempo institucional) |

**CÁLCULO:** Costo = Horas totales (de la [Matriz de tiempo](Matriz-de-Tiempo)) × Valor de la hora del recurso.

## 2. Costo por actividad – Rama 1.1: Dirección y Gestión del Proyecto

| Código | Actividad | DESARROLLO DE LA ACTIVIDAD | Riesgo | RESOLUCIÓN SI OCURRE EL RIESGO | Costo total (desarrollo + riesgo) |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Recursos | Horas | Valor de la hora | Costo | Horas | Costo |  |  |  |  |
| **1.1.1 Project Charter** |  |  |  |  |  |  |  |  |  |
| 1.1.1.A01 | Reunión de alineación | JV | 2 | US$ 15 | US$ 30 | R01 – Medio 8 | 1 (JV) | US$ 15 | US$ 45 |
| 1.1.1.A02 | Elaborar borrador Charter | JV / FB, MA, VN | 3 / 15 | US$ 15 / US$ 10 | US$ 195 | Sin riesgo | 0 | US$ 0 | US$ 195 |
| 1.1.1.A03 | Revisión y firma formal | JV / FB, MA, VN | 2 / 3 | US$ 15 / US$ 10 | US$ 60 | R01 – Medio 8 | 2 (JV) | US$ 30 | US$ 90 |
| **Subtotal 1.1.1** | **25** |  | **US$ 285** |  | **3** | **US$ 45** | **US$ 330** |  |  |
| **1.1.2 Informes Quincenales** |  |  |  |  |  |  |  |  |  |
| 1.1.2.A01 | Consolidar avances | FB, MA, VN | 9 | US$ 10 | US$ 90 | Sin riesgo | 0 | US$ 0 | US$ 90 |
| 1.1.2.A02 | Redactar informe | JV | 9 | US$ 15 | US$ 135 | Sin riesgo | 0 | US$ 0 | US$ 135 |
| 1.1.2.A03 | Envío a Sponsor | JV | 2 | US$ 15 | US$ 30 | R02 – Medio 6 | 1 (JV) | US$ 15 | US$ 45 |
| **Subtotal 1.1.2** | **20** |  | **US$ 255** |  | **1** | **US$ 15** | **US$ 270** |  |  |
| **1.1.3 Control Cambios/Riesgos** |  |  |  |  |  |  |  |  |  |
| 1.1.3.A01 | Monitoreo de riesgos | FB, MA, VN | 6 | US$ 10 | US$ 60 | R03 – Medio 9 | 6 (FB, MA, VN) | US$ 60 | US$ 120 |
| 1.1.3.A02 | Evaluar cambios | JV | 6 | US$ 15 | US$ 90 | Sin riesgo | 0 | US$ 0 | US$ 90 |
| 1.1.3.A03 | Elevación al Sponsor | JV | 3 | US$ 15 | US$ 45 | R02 – Medio 6 | 1 (JV) | US$ 15 | US$ 60 |
| **Subtotal 1.1.3** | **15** |  | **US$ 195** |  | **7** | **US$ 75** | **US$ 270** |  |  |
| **TOTAL RAMA 1.1** | **60** |  | **US$ 735** |  | **11** | **US$ 135** | **US$ 870** |  |  |

## 3. Costo por actividad – Rama 1.4: Desarrollo Core y Avanzado

| Código | Actividad | DESARROLLO DE LA ACTIVIDAD | Riesgo | RESOLUCIÓN SI OCURRE EL RIESGO | Costo total (desarrollo + riesgo) |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Recursos | Horas | Valor de la hora | Costo | Horas | Costo |  |  |  |  |
| **1.4.1 Módulo Usuarios** |  |  |  |  |  |  |  |  |  |
| 1.4.1.A01 | Autenticación | FB, MA | 15 | US$ 10 | US$ 150 | Sin riesgo | 0 | US$ 0 | US$ 150 |
| 1.4.1.A02 | Middleware roles | FB, MA | 15 | US$ 10 | US$ 150 | R04 – Medio 8 | 8 (FB, MA) | US$ 80 | US$ 230 |
| 1.4.1.A03 | Vistas base | JV / FB | 4 / 6 | US$ 15 / US$ 10 | US$ 120 | R04 – Medio 8 | 2 (FB) | US$ 20 | US$ 140 |
| **Subtotal 1.4.1** | **40** |  | **US$ 420** |  | **10** | **US$ 100** | **US$ 520** |  |  |
| **1.4.2 Módulo Fichado QR** |  |  |  |  |  |  |  |  |  |
| 1.4.2.A01 | Frontend cámara | MA, FB | 25 | US$ 10 | US$ 250 | Sin riesgo | 0 | US$ 0 | US$ 250 |
| 1.4.2.A02 | API Geofencing | MA, FB / VN | 25 / 10 | US$ 10 | US$ 350 | R05 – Muy alto 16 | 12 (MA, FB, VN) | US$ 120 | US$ 470 |
| 1.4.2.A03 | Anti-spoofing | MA, FB | 25 | US$ 10 | US$ 250 | R05 – Muy alto 16 | 4 (MA, FB) | US$ 40 | US$ 290 |
| **Subtotal 1.4.2** | **85** |  | **US$ 850** |  | **16** | **US$ 160** | **US$ 1.010** |  |  |
| **1.4.3 Módulo Contingencia** |  |  |  |  |  |  |  |  |  |
| 1.4.3.A01 | Vista docentes | VN | 10 | US$ 10 | US$ 100 | R06 – Medio 6 | 2 (VN) | US$ 20 | US$ 120 |
| 1.4.3.A02 | Backend excepciones | VN | 10 | US$ 10 | US$ 100 | Sin riesgo | 0 | US$ 0 | US$ 100 |
| **Subtotal 1.4.3** | **20** |  | **US$ 200** |  | **2** | **US$ 20** | **US$ 220** |  |  |
| **1.4.4 Justificaciones** |  |  |  |  |  |  |  |  |  |
| 1.4.4.A01 | Carga adjuntos | FB, MA | 15 | US$ 10 | US$ 150 | Sin riesgo | 0 | US$ 0 | US$ 150 |
| 1.4.4.A02 | Panel revisión | FB, MA | 12 | US$ 10 | US$ 120 | R07 – Medio 9 | 8 (FB, MA) | US$ 80 | US$ 200 |
| 1.4.4.A03 | Archivo seguro | FB, MA | 8 | US$ 10 | US$ 80 | Sin riesgo | 0 | US$ 0 | US$ 80 |
| **Subtotal 1.4.4** | **35** |  | **US$ 350** |  | **8** | **US$ 80** | **US$ 430** |  |  |
| **1.4.5 Reportes y Alertas** |  |  |  |  |  |  |  |  |  |
| 1.4.5.A01 | SQL optimizado | VN, MA | 10 | US$ 10 | US$ 100 | R08 – Medio 8 | 8 (VN, MA) | US$ 80 | US$ 180 |
| 1.4.5.A02 | Exportación | VN, MA | 8 | US$ 10 | US$ 80 | R08 – Medio 8 | 4 (VN) | US$ 40 | US$ 120 |
| 1.4.5.A03 | Alertas mail | VN, MA | 7 | US$ 10 | US$ 70 | Sin riesgo | 0 | US$ 0 | US$ 70 |
| **Subtotal 1.4.5** | **25** |  | **US$ 250** |  | **12** | **US$ 120** | **US$ 370** |  |  |
| **TOTAL RAMA 1.4** | **205** |  | **US$ 2.070** |  | **48** | **US$ 480** | **US$ 2.550** |  |  |

## 4. Otros costos

| Concepto | Tipo | Costo | Observación |
| --- | --- | --- | --- |
| Ampliación del plan del VPS | Contingencia de R08 | US$ 5 | Diferencia estimada de un mes de un plan superior, solo si la optimización de consultas no alcanza. |
| Documentación impresa y licencias digitales (1.1.1) | Materiales | US$ 0 | Incluido en las horas académicas del proyecto, según el Diccionario WBS. |

## 5. Presupuesto

| Concepto | Rama 1.1 | Rama 1.4 | Total |
| --- | --- | --- | --- |
| **Línea base de costo** (desarrollo de las actividades) | US$ 735 | US$ 2.070 | US$ 2.805 |
| **Reserva de contingencia** (valor esperado de los riesgos) | US$ 58,50 | US$ 225,50 | US$ 284 |
| **PRESUPUESTO TOTAL** | **US$ 793,50** | **US$ 2.295,50** | **US$ 3.089** |

**Cálculo de la reserva (valor esperado = probabilidad × costo de resolución):**

| Riesgo | Nivel de probabilidad | Probabilidad asumida | Costo de resolución | Valor esperado |
| --- | --- | --- | --- | --- |
| R01 | 2 | 30 % | US$ 45 | US$ 13,50 |
| R02 | 3 | 50 % | US$ 30 | US$ 15 |
| R03 | 3 | 50 % | US$ 60 | US$ 30 |
| R04 | 2 | 30 % | US$ 100 | US$ 30 |
| R05 | 4 | 70 % | US$ 160 | US$ 112 |
| R06 | 2 | 30 % | US$ 20 | US$ 6 |
| R07 | 3 | 50 % | US$ 80 | US$ 40 |
| R08 | 2 | 30 % | US$ 125 (120 + 5 de VPS) | US$ 37,50 |
| **Total** |  |  | **US$ 620** | **US$ 284** |

## 6. Justificación

- **Horas:** se toman de la [Matriz de tiempo](Matriz-de-Tiempo), tanto las de desarrollo como las de resolución de riesgos.
- **Valor de la hora:** el Director tiene una tarifa mayor por su responsabilidad de gestión y arquitectura. Los montos se expresan en dólares, igual que el costo del VPS y del dominio en el [PDT 1.6.1 (EDT, TP5)](Diagrama-EDT-WBS).
- **Sponsor:** su participación no se imputa al proyecto porque forma parte de su función institucional en la UNViMe.
- **Reserva de contingencia:** se calcula por valor esperado: para cada riesgo se multiplica su probabilidad por el costo de resolverlo (tabla de la sección 5). Las probabilidades salen de los [niveles de la Matriz de riesgo](Matriz-de-Riesgo) (1 = 10 %, 2 = 30 %, 3 = 50 %, 4 = 70 %, 5 = 90 %). El escenario en que ocurren todos los riesgos (US$ 620) queda como cota máxima.
- **R05 es el riesgo más caro de resolver (US$ 160):** afecta dos actividades del módulo de fichado y requiere sumar a VN para las pruebas de campo. Ver su evaluación en el [Registro de riesgos](Matriz-de-Riesgo).

## 7. Justificación del costo por actividad

El costo de cada actividad depende de dos cosas: las horas que justifica la [Matriz de tiempo](Matriz-de-Tiempo) y quién las trabaja. Las horas del Director (JV) valen US$ 15 por su responsabilidad de gestión y arquitectura; las de los desarrolladores, US$ 10. Por eso las actividades de gestión a cargo de JV cuestan más por hora, aunque el grueso del presupuesto está en el desarrollo.

| Código | Actividad | Cálculo | Costo | Por qué ese costo |
| --- | --- | --- | --- | --- |
| **Rama 1.1: Dirección y Gestión del Proyecto** |  |  |  |  |
| 1.1.1.A01 | Reunión de alineación | 2 h × US$ 15 | US$ 30 | Solo se imputa a JV; el tiempo del Sponsor no tiene costo para el proyecto. |
| 1.1.1.A02 | Elaborar borrador Charter | 3 h × US$ 15 + 15 h × US$ 10 | US$ 195 | La mayor parte la redacta el equipo a tarifa de desarrollador; JV solo consolida. |
| 1.1.1.A03 | Revisión y firma formal | 2 h × US$ 15 + 3 h × US$ 10 | US$ 60 | JV incorpora las observaciones y el equipo revisa sus secciones. |
| 1.1.2.A01 | Consolidar avances | 9 h × US$ 10 | US$ 90 | Media hora por desarrollador en cada uno de los 6 informes. |
| 1.1.2.A02 | Redactar informe | 9 h × US$ 15 | US$ 135 | Tarea exclusiva del Director: es la actividad de gestión más cara de la rama. |
| 1.1.2.A03 | Envío a Sponsor | 2 h × US$ 15 | US$ 30 | Envío y procesamiento del feedback por parte de JV. |
| 1.1.3.A01 | Monitoreo de riesgos | 6 h × US$ 10 | US$ 60 | Cada desarrollador actualiza los riesgos de sus PDT. |
| 1.1.3.A02 | Evaluar cambios | 6 h × US$ 15 | US$ 90 | Decisión de gestión a cargo de JV en cada hito. |
| 1.1.3.A03 | Elevación al Sponsor | 3 h × US$ 15 | US$ 45 | Hasta 3 elevaciones previstas, a cargo de JV. |
| **Rama 1.4: Desarrollo Core y Avanzado** |  |  |  |  |
| 1.4.1.A01 | Autenticación | 15 h × US$ 10 | US$ 150 | Desarrollo estándar a tarifa de desarrollador. |
| 1.4.1.A02 | Middleware roles | 15 h × US$ 10 | US$ 150 | Incluye las pruebas de acceso cruzado de los tres roles. |
| 1.4.1.A03 | Vistas base | 4 h × US$ 15 + 6 h × US$ 10 | US$ 120 | JV participa como arquitecto definiendo la estructura; FB implementa. |
| 1.4.2.A01 | Frontend cámara | 25 h × US$ 10 | US$ 250 | Funcionalidad central con dedicación máxima. |
| 1.4.2.A02 | API Geofencing | 25 h × US$ 10 (MA, FB) + 10 h × US$ 10 (VN) | US$ 350 | Actividad más cara del proyecto por ser el núcleo de la validación anti-fraude. |
| 1.4.2.A03 | Anti-spoofing | 25 h × US$ 10 | US$ 250 | Controles del servidor con pruebas de ubicación simulada. |
| 1.4.3.A01 | Vista docentes | 10 h × US$ 10 | US$ 100 | Una sola vista a cargo de VN. |
| 1.4.3.A02 | Backend excepciones | 10 h × US$ 10 | US$ 100 | Lógica de marcación manual simple. |
| 1.4.4.A01 | Carga adjuntos | 15 h × US$ 10 | US$ 150 | Formulario con validación de formato y tamaño. |
| 1.4.4.A02 | Panel revisión | 12 h × US$ 10 | US$ 120 | Tres estados de revisión sobre datos ya cargados. |
| 1.4.4.A03 | Archivo seguro | 8 h × US$ 10 | US$ 80 | Reutiliza el control de roles de 1.4.1, por eso es la más barata del paquete. |
| 1.4.5.A01 | SQL optimizado | 10 h × US$ 10 | US$ 100 | Consultas sobre índices ya previstos en el Modelo ER. |
| 1.4.5.A02 | Exportación | 8 h × US$ 10 | US$ 80 | Plantillas con librerías estándar. |
| 1.4.5.A03 | Alertas mail | 7 h × US$ 10 | US$ 70 | Servicio de envío programado. |

## 8. Costo de los planes de contingencia

Cada riesgo tiene un plan de contingencia con disparador, acciones y responsables, detallado en los [Planes de contingencia de la Matriz de tiempo](Matriz-de-Tiempo). Esta tabla muestra cuánto cuesta ejecutar cada plan y cuánto aporta a la reserva según su probabilidad.

| Riesgo | Plan de contingencia | Cálculo | Costo del plan | Probabilidad | Aporte a la reserva |
| --- | --- | --- | --- | --- | --- |
| **R01** – Demora en la firma del Acta | JV reprograma la reunión y gestiona la firma por un medio alternativo. | 3 h × US$ 15 | US$ 45 | 30 % | US$ 13,50 |
| **R02** – Falta de feedback del Sponsor | JV envía recordatorio y vuelve a elevar la solicitud con resumen de impacto. | 2 h × US$ 15 | US$ 30 | 50 % | US$ 15 |
| **R03** – Subregistro de riesgos | Revisión extraordinaria del registro por los tres desarrolladores. | 6 h × US$ 10 | US$ 60 | 50 % | US$ 30 |
| **R04** – Fallas de control de acceso | FB y MA corrigen el middleware y las vistas, y repiten las pruebas cruzadas. | 10 h × US$ 10 | US$ 100 | 30 % | US$ 30 |
| **R05** – Imprecisión del GPS | Recalibración en campo con VN sumado al equipo y ajuste de umbrales anti-spoofing; los rechazados van al registro manual mientras tanto. | 16 h × US$ 10 | US$ 160 | 70 % | US$ 112 |
| **R06** – Resistencia docente | VN simplifica la vista manual y prepara una guía rápida. | 2 h × US$ 10 | US$ 20 | 30 % | US$ 6 |
| **R07** – Reglas de justificaciones ambiguas | FB y MA adaptan estados y reglas del panel de revisión. | 8 h × US$ 10 | US$ 80 | 50 % | US$ 40 |
| **R08** – Reportes de más de 5 s | VN y MA optimizan consultas y exportación; si no alcanza, se amplía el VPS por un mes. | 12 h × US$ 10 + US$ 5 de VPS | US$ 125 | 30 % | US$ 37,50 |
| **TOTAL (59 h)** | **US$ 620** |  | **US$ 284** |  |  |

**Uso de la reserva:** cuando un riesgo ocurre, el costo de su plan se descuenta de la reserva de US$ 284. No se espera que ocurran todos a la vez, por eso la reserva cubre el valor esperado y no el total. Si los riesgos ocurridos superan la reserva (el máximo posible es US$ 620), el excedente se trata como solicitud de cambio y JV lo eleva al Sponsor según el procedimiento de control de cambios (1.1.3).

**🧵 Hilo del proyecto — paso 10 de 10**

← **Viene de:** [Matriz de tiempo](Matriz-de-Tiempo): las horas de desarrollo y de resolución se multiplican por la tarifa de cada recurso.

**Cierre del hilo:** el presupuesto total (línea base + reserva) completa la planificación que empezó en el [Acta de Constitución (TP2)](Acta-de-Constitucion-del-Proyecto). **Continúa en el Hilo de calidad:** [TP ISII-011 Matriz de competencia](Matriz-de-Competencia-y-Plan-de-Mejora) → [TP ISII-012 Calidad](Calidad-del-Producto-y-del-Servicio).

---

*Fuente: [Confluence – Matriz de costo](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/6127627)*
