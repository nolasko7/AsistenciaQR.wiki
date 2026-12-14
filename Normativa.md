# Normativa y datos sensibles

## Marco legal

Normativa nacional y de la provincia de San Luis que alcanza a la UNViMe como organización que opera el SAU, y cómo responde el proyecto a cada una.

| Norma | Ámbito | Qué exige o habilita | Cómo lo cumple el proyecto |
| --- | --- | --- | --- |
| Ley 24.521 de Educación Superior y Ley 26.542 (creación de la UNViMe) | Nacional | Marco institucional y autonomía de la universidad, que la habilitan a reglamentar la asistencia de sus alumnos. | La Secretaría de Innovación y Articulación Tecnológica es Sponsor y futura dueña del sistema. |
| Ley 25.326 de Protección de Datos Personales y Decreto 1558/2001 | Nacional | Consentimiento, finalidad, seguridad y confidencialidad; los datos de salud son sensibles. | BR-02, StR-02, RS-12 (consentimiento), RS-13 (acceso al adjunto) y RC-03. |
| Resolución AAIP 47/2018 | Nacional | Medidas de seguridad recomendadas para datos personales y gestión de incidentes. | Base del documento de seguridad y del procedimiento de incidentes (ver más abajo). |
| Leyes 27.483 y 27.699 (Convenio 108 y 108+) | Nacional | Tratamiento automatizado de datos con transparencia, proporcionalidad y responsabilidad. | Solo se piden los datos necesarios para registrar asistencia y justificarla. |
| Ley 11.723 de Propiedad Intelectual (modificada por la Ley 25.036) | Nacional | El software y las bases de datos son obras protegidas. | La titularidad del código y la wiki se transfiere por escrito a la UNViMe en el PDT 1.6.3. |
| Ley 26.388 de Delitos Informáticos | Nacional | Penaliza el acceso indebido a sistemas y a bancos de datos personales. | Control de acceso por roles y registro de autoría en cada acción. |
| Ley 25.506 de Firma Digital | Nacional | Validez de la firma digital y electrónica. | Permite firmar digitalmente el Acta de Constitución y el Acta de Aceptación Definitiva. |
| Ley 27.275 de Acceso a la Información Pública | Nacional | Transparencia del sector público nacional. | Los reportes agregados de asistencia pueden publicarse sin datos personales. |
| Ley V-0591-2007 | San Luis | Adhesión provincial a la Ley 25.506 de firma digital. | Firma digital válida también ante organismos provinciales. |
| Ley V-0924-2015 | San Luis | Régimen provincial de acceso a la información pública. | Mismo criterio que la Ley 27.275 para pedidos de organismos provinciales. |

> La UNViMe es una universidad nacional, así que la norma principal de datos es la Ley 25.326. Las leyes de San Luis se incluyen porque el sistema opera en la provincia y puede intercambiar actas firmadas con organismos provinciales. Este relevamiento es académico: antes de producción la vigencia debe confirmarla el área legal de la UNViMe.

## Manejo de información sensible

El SAU ya tiene controles definidos en los requisitos (BR-02, StR-02, RS-12, RS-13, RC-03) y en [Calidad del Producto y del Servicio](Calidad-del-Producto-y-del-Servicio) (ISO 25010: confidencialidad, integridad, autenticidad y no repudio; ISO 20000-1: 8.7.3, seguridad de la información). Esta sección los extiende a la información del proyecto y del portal.

| Clasificación | Ejemplos | Dónde se guarda | Quién accede | Controles |
| --- | --- | --- | --- | --- |
| **Pública** | Manual de usuario, reportes agregados sin nombres | Wiki | Cualquiera | Revisión antes de publicar |
| **Interna** | TPs, lecciones aprendidas, problemas resueltos, estadísticas | Confluence, wiki, Jira | Equipo y Sponsor | Repositorio y espacios privados |
| **Confidencial** | Credenciales del VPS, de la base y del dominio; variables de entorno | Gestor de contraseñas y variables de entorno del VPS; nunca en la wiki ni en Git | JV y FB; desde el H6, el administrador designado | Traspaso formal en el PDT 1.6.3 y cambio de contraseñas al traspasar |
| **Sensible** (Ley 25.326) | Certificados médicos de justificaciones, datos de salud | Almacenamiento seguro del SAU (PDT 1.4.4.A03) | Alumno autor, docente de la comisión y administrador (RS-13) | Consentimiento explícito (RS-12), HTTPS, control de roles y registro de quién accede |

## Ante un incidente de seguridad

Acceso indebido, fuga o pérdida de datos:

1. Quien lo detecta avisa a JV y se registra un issue en Jira con la etiqueta *urgente*.
2. Se contiene el incidente (revocar accesos, cambiar credenciales) y se evalúa qué datos y qué usuarios fueron afectados.
3. Se informa al Sponsor y se documenta la naturaleza del incidente, los datos y usuarios afectados y las medidas tomadas, el contenido que la Resolución AAIP 47/2018 recomienda para notificar un incidente.
4. Se registra como [problema resuelto](Registro-de-problemas) y [lección aprendida](Lecciones-aprendidas).

---

*Fuente: [Confluence – Gestión de conocimiento, puntos 15 y 16](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/21430276)*
