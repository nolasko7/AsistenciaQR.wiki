# Matriz de riesgo

| **CONTROL DE VERSIONES** |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
| 1.0 | FB | JV | JV | 25 Sep 2026 | Versión original |

# MATRIZ DE RIESGO – RAMAS 1.1 Y 1.4

| NOMBRE DEL PROYECTO | SIGLAS DEL PROYECTO |
| --- | --- |
| Sistema de Control de Asistencia UNViMe | SAU |

Se evaluaron 8 riesgos de la rama 1.1 Dirección y Gestión del Proyecto y de la rama 1.4 Desarrollo Core y Avanzado. El riesgo más crítico es **R05 – Imprecisión del GPS (Muy alto, 16)**; los otros 7 quedan en nivel Medio.

## 1. Escalas de evaluación

**PROBABILIDAD:** ¿QUÉ TAN PROBABLE ES QUE OCURRA EL RIESGO EN ESTE PROYECTO?

| Valor | Nivel | Criterio |
| --- | --- | --- |
| 1 | Raro | No hay condiciones que lo provoquen y existen controles previstos |
| 2 | Poco probable | Existen condiciones que podrían provocarlo, pero hay controles planificados |
| 3 | Moderado | Las condiciones que lo provocan ya están presentes en el proyecto |
| 4 | Probable | Se espera que ocurra en el uso o la operación normal |
| 5 | Casi seguro | Ocurrirá salvo que se cambie el plan |

**IMPACTO:** ¿QUÉ TAN SEVEROS SERÍAN LOS RESULTADOS SI OCURRIERA EL RIESGO? Se toma el objetivo más afectado (alcance, tiempo, costo o calidad).

| Valor | Nivel | Criterio |
| --- | --- | --- |
| 1 | Insignificante | Sin efecto en plazos, costo ni calidad |
| 2 | Menor | Ajuste menor o 1 a 3 días de demora sin mover el hito |
| 3 | Significativo | Retrasa un PDT dentro de su hito o afecta la usabilidad |
| 4 | Mayor | Mueve un hito (H1 a H6) o incumple un criterio de aceptación |
| 5 | Severo | Compromete el cierre del 15/11/2026 o deja el sistema inutilizable o inseguro |

**NIVEL DE RIESGO:** Probabilidad × Impacto, clasificado según la celda de la matriz.

## 2. Matriz de riesgo 5×5

| Probabilidad ↓ / Impacto → | 1 Insignificante | 2 Menor | 3 Significativo | 4 Mayor | 5 Severo |
| --- | --- | --- | --- | --- | --- |
| 5 Casi seguro | Medio 5 | Alto 10 | Muy alto 15 | Extremo 20 | Extremo 25 |
| 4 Probable | Medio 4 | Medio 8 | Alto 12 | Muy alto 16<br>**R05** | Extremo 20 |
| 3 Moderado | Bajo 3 | Medio 6<br>**R02** | Medio 9<br>**R03 · R07** | Alto 12 | Muy alto 15 |
| 2 Poco probable | Muy bajo 2 | Bajo 4 | Medio 6<br>**R06** | Medio 8<br>**R01 · R04 · R08** | Alto 10 |
| 1 Raro | Muy bajo 1 | Muy bajo 2 | Bajo 3 | Medio 4 | Medio 5 |

## 3. Registro de riesgos

| Código | PDT | Riesgo | P | I | P × I | Nivel | Justificación de la probabilidad | Justificación del impacto |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R05 | 1.4.2 | Imprecisión del GPS que rechace fichajes válidos o acepte inválidos | 4 | 4 | 16 | MUY ALTO | Gran parte de los alumnos usa celulares de gama baja y las aulas interiores tienen baja cobertura GPS: el fallo es esperable en uso normal. | Incumple el [criterio de aceptación del TP4](Enunciado-del-Alcance-del-Proyecto) "0 fichajes aceptados fuera del radio de 100 m" del módulo central del sistema. |
| R03 | 1.1.3 | Subregistro de riesgos menores que, acumulados, generan desvíos no visibles | 3 | 3 | 9 | MEDIO | El registro depende del reporte proactivo de un equipo de 4 personas que cursa otras materias: la condición ya está presente. | La revisión formal es solo en cierres de hito, así que un desvío acumulado se detecta tarde y retrasa PDTs dentro del hito. |
| R07 | 1.4.4 | Ambigüedad en las reglas de negocio de justificaciones médicas | 3 | 3 | 9 | MEDIO | La condición ya está presente: el [PDT 1.2.1 (EDT, TP5)](Diagrama-EDT-WBS) identifica esta ambigüedad y las reglas de aprobación de justificaciones médicas todavía no fueron validadas con el Sponsor. | Reglas nuevas cambian la funcionalidad del módulo y generan retrabajo dentro del periodo de desarrollo, sin mover el hito. |
| R01 | 1.1.1 | Demora en la firma del Acta de Constitución | 2 | 4 | 8 | MEDIO | Depende de la agenda del Sponsor y de la Resolución Rectoral, pero es una única firma que se agenda con anticipación. | 1.1.1 es el primer PDT y 1.2.1 depende de él: una semana de demora mueve el H1 (04/09/2026). |
| R04 | 1.4.1 | Fallas de control de acceso que permitan a un alumno operar funciones de docente o admin | 2 | 4 | 8 | MEDIO | Con 3 roles y 40 hs de desarrollo hay margen de error, pero la prueba de acceso cruzado es la forma de aceptación del PDT. | Incumple el criterio "los tres roles acceden únicamente a sus vistas"; no llega a Severo porque se detectaría en QA antes de producción. |
| R08 | 1.4.5 | Reportes con tiempo de generación mayor a 5 s | 2 | 4 | 8 | MEDIO | El [PDT 1.3.2 (EDT, TP5)](Diagrama-EDT-WBS) ya prevé índices, pero el VPS de plan básico puede quedarse corto con volúmenes altos de asistencias. | Incumple el criterio de aceptación de 1.4.5 (generación en menos de 5 segundos). |
| R02 | 1.1.2 | Falta de retroalimentación oportuna del Sponsor | 3 | 2 | 6 | MEDIO | Hay unos 6 envíos quincenales y el Sponsor tiene otras responsabilidades: es probable que alguno quede sin respuesta en plazo. | No bloquea el trabajo; solo genera correcciones menores cuando las observaciones llegan tarde. |
| R06 | 1.4.3 | Resistencia del docente a usar la interfaz de registro manual | 2 | 3 | 6 | MEDIO | El módulo solo se usa cuando falla el fichado, y la vista se valida con un docente de referencia en 1.3.3. | Si el docente no lo usa se pierden registros en contingencias: afecta la usabilidad, no el criterio principal del sistema. |

## 4. Riesgos por actividad del TP N°8

**Navegación:** [EDT/WBS (TP5)](Diagrama-EDT-WBS) · [Actividades (TP8)](Identificacion-y-Secuenciamiento-de-Actividades) · **Matriz de riesgo** · [Matriz de tiempo](Matriz-de-Tiempo) · [Matriz de costo](Matriz-de-Costo)

13 de las 23 actividades del [TP N°8](Identificacion-y-Secuenciamiento-de-Actividades) tienen un riesgo asociado. Las horas y el costo de resolución provienen de la [Matriz de tiempo](Matriz-de-Tiempo) y la [Matriz de costo](Matriz-de-Costo).

| Código | Actividad | Riesgo | Nivel | Horas de resolución | Costo de resolución |
| --- | --- | --- | --- | --- | --- |
| **1.1.1 Project Charter** |  |  |  |  |  |
| 1.1.1.A01 | Reunión de alineación | R01 – Demora en la firma del Acta | MEDIO 8 | 1 | US$ 15 |
| 1.1.1.A02 | Elaborar borrador Charter | Sin riesgo | — | 0 | US$ 0 |
| 1.1.1.A03 | Revisión y firma formal | R01 – Demora en la firma del Acta | MEDIO 8 | 2 | US$ 30 |
| **1.1.2 Informes Quincenales** |  |  |  |  |  |
| 1.1.2.A01 | Consolidar avances | Sin riesgo | — | 0 | US$ 0 |
| 1.1.2.A02 | Redactar informe | Sin riesgo | — | 0 | US$ 0 |
| 1.1.2.A03 | Envío a Sponsor | R02 – Falta de retroalimentación del Sponsor | MEDIO 6 | 1 | US$ 15 |
| **1.1.3 Control Cambios/Riesgos** |  |  |  |  |  |
| 1.1.3.A01 | Monitoreo de riesgos | R03 – Subregistro de riesgos menores | MEDIO 9 | 6 | US$ 60 |
| 1.1.3.A02 | Evaluar cambios | Sin riesgo | — | 0 | US$ 0 |
| 1.1.3.A03 | Elevación al Sponsor | R02 – Falta de retroalimentación del Sponsor | MEDIO 6 | 1 | US$ 15 |
| **1.4.1 Módulo Usuarios** |  |  |  |  |  |
| 1.4.1.A01 | Autenticación | Sin riesgo | — | 0 | US$ 0 |
| 1.4.1.A02 | Middleware roles | R04 – Fallas de control de acceso | MEDIO 8 | 8 | US$ 80 |
| 1.4.1.A03 | Vistas base | R04 – Fallas de control de acceso | MEDIO 8 | 2 | US$ 20 |
| **1.4.2 Módulo Fichado QR** |  |  |  |  |  |
| 1.4.2.A01 | Frontend cámara | Sin riesgo | — | 0 | US$ 0 |
| 1.4.2.A02 | API Geofencing | R05 – Imprecisión del GPS | MUY ALTO 16 | 12 | US$ 120 |
| 1.4.2.A03 | Anti-spoofing | R05 – Imprecisión del GPS | MUY ALTO 16 | 4 | US$ 40 |
| **1.4.3 Módulo Contingencia** |  |  |  |  |  |
| 1.4.3.A01 | Vista docentes | R06 – Resistencia del docente a la interfaz manual | MEDIO 6 | 2 | US$ 20 |
| 1.4.3.A02 | Backend excepciones | Sin riesgo | — | 0 | US$ 0 |
| **1.4.4 Justificaciones** |  |  |  |  |  |
| 1.4.4.A01 | Carga adjuntos | Sin riesgo | — | 0 | US$ 0 |
| 1.4.4.A02 | Panel revisión | R07 – Ambigüedad en reglas de justificaciones | MEDIO 9 | 8 | US$ 80 |
| 1.4.4.A03 | Archivo seguro | Sin riesgo | — | 0 | US$ 0 |
| **1.4.5 Reportes y Alertas** |  |  |  |  |  |
| 1.4.5.A01 | SQL optimizado | R08 – Reportes con tiempo mayor a 5 s | MEDIO 8 | 8 | US$ 80 |
| 1.4.5.A02 | Exportación | R08 – Reportes con tiempo mayor a 5 s | MEDIO 8 | 4 | US$ 40 |
| 1.4.5.A03 | Alertas mail | Sin riesgo | — | 0 | US$ 0 |
| **TOTAL** | **59** | **US$ 615** |  |  |  |

**🧵 Hilo del proyecto — paso 8 de 10**

← **Viene de:** [Identificación y secuenciamiento de actividades (TP8)](Identificacion-y-Secuenciamiento-de-Actividades): sobre esas 23 actividades se identificaron los riesgos.

**Sigue en:** [Matriz de tiempo](Matriz-de-Tiempo) → cada riesgo suma horas de resolución a las actividades que afecta.

---

*Fuente: [Confluence – Matriz de riesgo](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/5439490)*
