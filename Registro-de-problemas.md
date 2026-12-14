# Registro de problemas resueltos

## Política de gestión del conocimiento

1. **Fuente única:** la GitHub Wiki es la versión oficial; si no está en la wiki, no está documentado.
2. **Registro en 48 h:** toda decisión, problema resuelto o lección aprendida se carga dentro de las 48 h de ocurrida.
3. **Tácito a explícito:** lo que se resuelve en Discord, reuniones o Pull Requests se pasa por escrito al portal.
4. **Revisión por hito:** en cada cierre de hito se revisa que el portal coincida con Confluence y Jira.
5. **Sin datos sensibles:** el portal no guarda credenciales ni datos personales (ver [Normativa](Normativa)).
6. **Continuidad:** al H6 el portal se transfiere con el repositorio y un responsable técnico nombrado en el Acta.

## Problemas resueltos

| ID | Problema | Solución | Fecha | Dónde quedó |
| --- | --- | --- | --- | --- |
| PR-01 | La Matriz de Trazabilidad omitía 8 de los 49 requisitos y usaba un ID inexistente (BR-01). | Se agregaron las 8 filas y BR-01 pasó a BR-01.1. | 23/10/2026 | [Matriz de Trazabilidad](Matriz-de-Trazabilidad) |
| PR-02 | StR del TP3 derivaban de BR-01.3 y BR-01, que no existen. | Se corrigieron a BR-01.1 y BR-01.2. | 23/10/2026 | [Documentos de Requisitos](Documentos-de-Requisitos) |
| PR-03 | Meta de reportes inconsistente entre el Acta y los demás TPs. | Se unificó en menos de 5 s. | 23/10/2026 | [Acta de Constitución](Acta-de-Constitucion-del-Proyecto), punto 6 |
| PR-04 | El escenario de RS-06 inyectaba 500 solicitudes/min. | Se corrigió a 300 solicitudes/min. | 23/10/2026 | [Matriz de Trazabilidad](Matriz-de-Trazabilidad) |
| PR-05 | El PDT 1.2.2 usaba códigos viejos (NEG/RI, RS-01 a 10). | Se corrigió a BR/StR/RS y RS-01 a RS-16. | 23/10/2026 | [Diagrama EDT/WBS](Diagrama-EDT-WBS) |
| PR-06 | Base de conocimiento dispersa y sin historial. | Migración a la GitHub Wiki (19 páginas). | 12/11/2026 | [Gestión del Conocimiento](Gestion-del-Conocimiento), v2.0 |
| PR-07 | Las ramas 1.2, 1.3, 1.5 y 1.6 no tenían riesgos evaluados. | Se agregaron R09 a R17 y se recalculó la reserva (US$ 432). | 30/11/2026 | [Matriz de Riesgo](Matriz-de-Riesgo), v1.1 |

Cada fila enlaza el documento donde quedó la corrección. Para agregar un problema nuevo, seguí la guía de [Cómo hacer](Como-hacer#registrar-una-lección-aprendida-o-un-problema-resuelto).

---

*Fuente: [Confluence – Gestión de conocimiento, punto 14](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/21430276)*
