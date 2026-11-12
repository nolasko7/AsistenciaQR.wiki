# Gestión de conocimiento

## 1. Objetivo

Centralizar en un único lugar todo el conocimiento del proyecto (decisiones, documentación técnica, procesos, accesos, avances y aprendizajes) para que cualquier integrante del equipo pueda consultarlo de forma rápida, ordenada y siempre actualizada, evitando que la información quede dispersa o dependa de una sola persona.

**Meta:** que todo lo que el equipo necesite saber sobre el proyecto se encuentre en un solo lugar: la wiki del proyecto en Notion.

## 2. Estrategia

Se utilizará una **wiki en Notion** como fuente única de verdad del proyecto. Toda la información relevante se documenta allí y es el punto de consulta oficial para el equipo.

- **Herramienta:** Notion (wiki del proyecto).
- **Alcance:** todo lo relacionado con el proyecto.
- **Principio:** si no está en la wiki, no está documentado.

## 3. Forma de trabajo

1. **Documentar en la wiki:** toda información nueva del proyecto se registra en Notion.
2. **Organizar por secciones:** la wiki se estructura en secciones claras para encontrar cada tema fácilmente.
3. **Consultar primero la wiki:** ante cualquier duda, el primer paso es buscar en Notion antes de preguntar.
4. **Mantener actualizado:** quien realiza un cambio o toma una decisión actualiza la página correspondiente.
5. **Revisar periódicamente:** el equipo revisa la wiki cada cierto tiempo para corregir o eliminar información desactualizada.

## 4. Estructura propuesta de la wiki

| Sección | Contenido |
| --- | --- |
| Resumen del proyecto | Descripción, objetivos y alcance |
| Equipo y roles | Integrantes y responsabilidades |
| Documentación técnica | Arquitectura, herramientas, configuraciones |
| Procesos y guías | Instructivos y pasos a seguir |
| Decisiones | Registro de decisiones tomadas y su motivo |
| Reuniones | Actas y acuerdos |
| Avances y pendientes | Estado actual y próximas tareas |

## 5. Automatización hacia Notion

Para que la información llegue a la wiki sin que una persona tenga que subirla manualmente, se automatiza el envío desde las herramientas donde el equipo ya trabaja.

### Herramienta

**activepieces + API de Notion.** Alternativas: Zapier, Make o los conectores nativos de Notion.

### Cómo funciona

1. Se crea una integración en Notion y se le da acceso a la base de datos de la wiki.
2. En n8n se arma un workflow con tres partes: un **trigger** (evento de la fuente o ejecución programada), una **transformación** (título, resumen, enlace a la fuente, autor y fecha) y un nodo de **Notion** que crea o actualiza la página.
3. Para evitar duplicados, el ID de la fuente se guarda en una propiedad de Notion y el workflow busca primero: si existe actualiza, si no crea.

### Qué se automatiza

### Control de calidad

Todo lo que entra de forma automática se marca con el estado **“Sin revisar”**. No se revisa cada entrada: se hace un barrido periódico para depurar lo que haga ruido o esté desactualizado.

## 6. Responsables

- Responsable de la wiki: *Blason* *Francisco*

---

*Fuente: [Confluence – Gestión de conocimiento](https://ingensoft.atlassian.net/wiki/spaces/~712020dc3cc3bda29b4f0297c08b7df203b0f7/pages/21430276)*
