# Lecciones aprendidas

Cada lección se registra al cerrar una solicitud de cambio o un hito, con el formato *qué pasó · por qué · qué hacemos distinto*. Estas son las registradas hasta hoy, todas tomadas de problemas reales del proyecto.

| ID | Origen | Qué pasó | Qué hacemos distinto |
| --- | --- | --- | --- |
| LA-01 | Evaluación ISO 33000, 23/10/2026 | La checklist de coherencia marcaba como corregidos 8 requisitos que faltaban en la Matriz de Trazabilidad (cobertura real del 84 %). | Cada corrección se verifica abriendo el documento corregido, y la verifica alguien distinto de quien la hizo. |
| LA-02 | Evaluación ISO 33000 | 6 de los 16 RS se agregaron después de la línea base del H1 sin solicitud de cambio. | Todo cambio a un requisito con línea base se registra en Jira con la etiqueta *solicitud-cambio*. |
| LA-03 | Evaluación ISO 33000 | La meta de los reportes era menos de 10 s en el Acta y menos de 5 s en el resto de los TPs. | Cada métrica tiene un único valor, definido en el SRS; los demás documentos lo enlazan en vez de copiarlo. |
| LA-04 | Gestión del conocimiento v2.0, 12/11/2026 | La wiki en Notion no tenía historial por commit ni se transfería con el código. | Se migró a la GitHub Wiki: documentación y código viajan juntos. |
| LA-05 | Matriz de riesgo v1.1, 30/11/2026 | Al sumar los riesgos R09 a R17 hubo que recalcular tiempo, costo, reserva y el Plan de Gestión de Cambios. | Un cambio en la matriz de riesgo dispara, en la misma solicitud, la revisión de las matrices de tiempo y costo. |

## Cómo agregar una lección

Seguí la guía [Cómo hacer](Como-hacer#registrar-una-lección-aprendida-o-un-problema-resuelto) y usá el siguiente ID libre (LA-06, LA-07…). La política de registro (48 h) está en [Registro de problemas](Registro-de-problemas).

---

*Fuente: [Confluence – Gestión de conocimiento, punto 11](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/21430276)*
