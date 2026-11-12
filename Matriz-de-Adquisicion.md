# Matriz de Adquisicion

**Navegación:** [EDT/WBS (TP5)](Diagrama-EDT-WBS) · [Actividades (TP8)](Identificacion-y-Secuenciamiento-de-Actividades) · [Matriz de riesgo](Matriz-de-Riesgo) · [Matriz de tiempo](Matriz-de-Tiempo) · [Matriz de costo](Matriz-de-Costo) · **Matriz de adquisiciones**

| **CONTROL DE VERSIONES** |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| **Versión** | **Hecha por** | **Revisada por** | **Aprobada por** | **Fecha** | **Motivo** |
| 1.0 | FB | JV | JV | 2026-10-20 | Versión original |

# *MATRIZ DE ADQUISICIONES DEL PROYECTO*

| **NOMBRE DEL PROYECTO** | **SIGLAS DEL PROYECTO** |
| --- | --- |
| **Sistema de Control de Asistencia UNViMe** | **SAU** |

| **PRODUCTO O SERVICIO A ADQUIRIR** | **CÓDIGO DE ELEMENTO WBS** | **TIPO DE CONTRATO** | **PROCEDIMIENTO DE CONTRATACIÓN** | **FORMA DE CONTACTAR PROVEEDORES** | **REQUERIMIENTO DE ESTIMACIONES INDEPENDIENTES** | **ÁREA / ROL / PERSONA RESPONSABLE DE LA COMPRA** | **MANEJO DE MÚLTIPLES PROVEEDORES** | **PROVEEDORES PRE-CALIFICADOS** | **CRONOGRAMA DE ADQUISICIONES REQUERIDAS** |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| *Planif. Contrat.* | *Solic. Resp.* | *Selecc. Proveed.* | *Admin. Contrato* | *Cerrar Contrato* |  |  |  |  |  |  |  |  |  |
| *Del – al* | *Del – al* | *Del – al* | *Del – al* | *Del – al* |  |  |  |  |  |  |  |  |  |
| Hosting VPS de producción (Hostinger KVM 1: 1 vCPU, 4 GB RAM, 50 GB NVMe) | 1.6.1 Infraestructura de Producción | Contrato de Precio Fijo – Costo Unitario por mes (suscripción) | - Relevamiento de requisitos técnicos (arquitectura 1.3.1).<br>- Comparación de planes y precios publicados.<br>- Selección del plan.<br>- Contratación online y pago mensual.<br>- Transferencia de titularidad a la UNViMe. | - Sitio web oficial del proveedor (planes publicados).<br>- Chat / ticket de soporte técnico.<br>- Correo electrónico. | Sí<br>Comparativa de precios de lista entre proveedores | FB / JV | Lista de Proveedores | HOSTINGER<br>DONWEB<br>DIGITALOCEAN | 18/09/26 | 26/10/26 | 30/10/26 | 07/11/26 | 13/11/26 |
| Dominio institucional .com.ar (registro anual) | 1.6.1 Infraestructura de Producción | Compra de Precio Fijo – Costo Anual | - Verificación de disponibilidad del nombre.<br>- Registro online a nombre de la UNViMe.<br>- Pago del arancel anual.<br>- Configuración de DNS hacia el VPS. | - Trámite online en el sitio del registro.<br>- Correo electrónico de la entidad registrante. | No<br>Arancel fijo del registro | FB / JV | Proveedor único | NIC ARGENTINA | 18/09/26 | 26/10/26 | 30/10/26 | 02/11/26 | 13/11/26 |
| Certificado SSL y backups semanales | 1.6.1 Infraestructura de Producción | Sin costo adicional – Incluido en el plan VPS | Proveedor Predefinido | Proveedor Predefinido | No | FB | Proveedor único | HOSTINGER | 18/09/26 | 30/10/26 | 30/10/26 | 07/11/26 | 13/11/26 |
| Ampliación del plan VPS por 1 mes (contingencia del riesgo R08) | 1.4.5 Reportes y Alertas<br>1.6.1 Infraestructura de Producción | Contrato de Precio Fijo – Diferencia de costo mensual | - Disparador: reportes > 5 s tras optimizar consultas.<br>- Solicitud de upgrade de plan.<br>- Pago de la diferencia (~US$ 5).<br>- Descuento de la reserva de contingencia. | - Panel de cliente del proveedor.<br>- Chat / ticket de soporte técnico. | Sí<br>Diferencia de precio entre planes | VN / JV | Proveedor único | HOSTINGER | 10/10/26 | 27/10/26 | 27/10/26 | 07/11/26 | 13/11/26 |
| Impresión de documentación formal (Acta de Constitución y Acta de Aceptación Definitiva) | 1.1.1 Project Charter<br>1.6.3 Transferencia y Firma del Acta | Compra de Precio Fijo – Costo Unitario por Copia | Proveedor Predefinido | Proveedor Predefinido | No | JV | Proveedor único | Fotocopiadora del campus UNViMe | 21/08/26 | 21/08/26 | 21/08/26 | 26/08/26 | 13/11/26 |
| Herramientas de gestión y documentación (Jira / Confluence) | 1.1.2 Informes Quincenales<br>1.1.3 Control de Cambios y Riesgos | Licencia sin costo – Plan gratuito por usuario | - Alta del sitio y de los 4 integrantes.<br>- Creación de espacios y proyecto en Jira.<br>- Exportación de la documentación al cierre. | - Sitio web oficial del proveedor. | No | JV | Proveedor único | ATLASSIAN | 21/08/26 | 21/08/26 | 21/08/26 | 22/09/26 | 13/11/26 |

## Notas

- **Origen de los ítems:** VPS, dominio, SSL y backups salen del Punto 11 del [Acta de Constitución](Acta-de-Constitucion-del-Proyecto) y del PDT 1.6.1 del [EDT](Diagrama-EDT-WBS); la ampliación del VPS, de la contingencia de R08 en la [Matriz de costo](Matriz-de-Costo); la impresión, de los materiales del PDT 1.1.1.
- **Cierre de contrato:** en todos los casos coincide con la transferencia de operaciones del 13/11/2026 (Hito H6), cuando la titularidad del VPS y del dominio pasa al personal designado por la Secretaría de Innovación.
- **Ampliación del VPS:** solo se contrata si se activa el plan de contingencia de R08; si no ocurre, la fila queda sin ejecutar.
- **Software sin licencia comercial:** PostgreSQL, Node.js/Express y Tailwind CSS son open source y no requieren adquisición.

## Justificación de la selección de proveedores

Esta sección explica por qué se eligió cada proveedor frente a las alternativas consideradas. Los criterios de decisión salen de las restricciones del [Acta de Constitución](Acta-de-Constitucion-del-Proyecto) (Puntos 4 y 11): costo recurrente bajo el techo aprobado, preferencia por herramientas de bajo costo u open source, disponibilidad mínima del 99 %, protección de datos personales (Ley N.º 25.326) y entrega antes del cierre del 13/11/2026.

### Criterios de decisión

| Criterio | Por qué importa en el SAU |
| --- | --- |
| **Costo recurrente** | El presupuesto de infraestructura es acotado y cualquier desvío superior al 10 % requiere aprobación formal del Sponsor. |
| **Ajuste técnico** | La arquitectura (Node.js/Express + PostgreSQL) necesita un VPS con acceso completo. Alcanza con 1 vCPU, 4 GB de RAM y 50 GB NVMe para el volumen esperado. |
| **Servicios incluidos** | Certificado SSL y backups son obligatorios por seguridad y por continuidad. Que vengan en el plan evita costos y tareas extra. |
| **Simplicidad de contratación y transferencia** | Contratación online con precio de lista publicado y traspaso de la titularidad a la UNViMe en el Hito H6. |
| **Plazos** | Todo debe estar contratado y configurado antes de las UAT (H5) y del despliegue (H6). |

### Hosting VPS: por qué Hostinger frente a DonWeb y DigitalOcean

| Proveedor | Resultado | Motivo |
| --- | --- | --- |
| **Hostinger (KVM 1)** | **Elegido** | Es el plan de menor costo que cumple la arquitectura, con un precio aproximado de US$ 4,99/mes. El certificado SSL y la copia de seguridad semanal gratuita vienen incluidos en el plan, por lo que no suman costos aparte. Su precio fijo mensual es predecible y permite pasar a un plan superior si se activa la contingencia de R08, con un costo adicional de unos US$ 5. Se contrata y paga online, sin trámites presenciales. |
| DonWeb | Descartado | Fue pre-calificado como alternativa local, pero no mejoró la combinación de costo, recursos incluidos y facilidad de contratación que ofrece Hostinger para este plan de entrada. Se mantiene como proveedor de respaldo en caso de que Hostinger falle. |
| DigitalOcean | Descartado | Es muy flexible, pero su modelo de cobro por recurso hace menos predecible el costo mensual y obliga a gestionar por separado servicios que Hostinger incluye. Para un sistema de este tamaño, esa flexibilidad no justifica el costo ni la complejidad extra. |

La comparación se hizo sobre los precios de lista publicados por cada proveedor (ver columna "Requerimiento de estimaciones independientes"). Antes de cerrar la matriz conviene adjuntar la captura o el cuadro con los precios y los recursos de cada plan en la fecha de selección (26/10/2026), para dejar respaldo de la decisión.

### Resto de las adquisiciones

| Ítem | Proveedor elegido | Por qué no hubo competencia ni alternativas |
| --- | --- | --- |
| Dominio .com.ar | NIC Argentina | Es la entidad que registra los dominios .com.ar, es decir que es proveedor único. El arancel es fijo y el registro se hace a nombre de la UNViMe, lo que facilita la transferencia al cierre. |
| Certificado SSL y backups | Hostinger | Vienen incluidos en el plan VPS elegido, por lo que se descarta contratar un servicio aparte y se evita duplicar costos y proveedores. |
| Ampliación del VPS (contingencia R08) | Hostinger | Se contrata con el mismo proveedor para no migrar datos ni configuración a mitad del proyecto. Solo se activa si los reportes superan los 5 segundos tras optimizar las consultas. |
| Impresión de documentación formal | Fotocopiadora del campus UNViMe | Está dentro del campus, el costo es mínimo y no requiere contratación. Resuelve la impresión del Acta de Constitución y del Acta de Aceptación Definitiva el mismo día. |
| Jira / Confluence | Atlassian | Se usa el plan gratuito por usuario, sin costo de licencia, para los 4 integrantes. Cubre gestión de tareas, control de cambios y documentación, y permite exportar todo al cierre. |

### Conclusión

La selección privilegió el menor costo recurrente que cumple los requisitos técnicos y de seguridad, la inclusión de servicios obligatorios en el mismo plan y la simplicidad de contratación y de transferencia a la UNViMe. De este modo se mantiene el presupuesto dentro de la tolerancia del 10 % y se cumplen los plazos de los hitos H5 y H6.

---

*Fuente: [Confluence – Matriz de Adquisicion](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/19398657)*
