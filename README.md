# Manual de Buenas Prácticas para Trabajos Universitarios en Grupo

Repositorio colaborativo gestionado con **Git** y **GitHub** para elaborar un manual práctico sobre cómo planificar, redactar, citar y presentar trabajos académicos en equipo en la **Universidad Valle del Momboy**.

## Objetivo del proyecto
Fomentar el uso de **Git** y **GitHub** como herramientas de colaboración y control de versiones aplicadas a la redacción de documentos (sin programar), promoviendo buenas prácticas de trabajo en equipo, revisión entre pares y trazabilidad de cambios.

## Estructura del repositorio
* `README.md`: Descripción general del proyecto, estructura de carpetas y guía de uso y contribución.
* `CHANGELOG.md`: Registro cronológico de versiones y cambios relevantes (`v1.0`, `v1.1`, etc.).
* `documentos/`: Secciones del manual redactadas en Markdown (`01-organizacion-y-tiempos.md`, `02-formatos-y-redaccion.md`, `03-citacion-y-referencias.md`, `04-presentacion-y-defensa.md`).
* `imagenes/`: Recursos gráficos o esquemas de apoyo (incluye `.gitkeep` para conservar la carpeta en el repositorio).
* `referencias/`: Fuentes y bases bibliográficas consultadas (`bibliografia-base.md`).
* `entregas/`: Versión final exportada en PDF (`manual-buenas-practicas-v1.0.pdf`).

## Flujo de trabajo y guía de contribución
1. **Planificación en Issues y Kanban:** Cada sección o mejora nace como un *Issue* en GitHub y se gestiona en el tablero de proyecto (*GitHub Projects* tipo Kanban) por columnas (*Por hacer*, *En progreso*, *En revisión*, *Hecho*).
2. **Trabajo en ramas desde `main`:** Nunca se edita `main` directamente para cambios en curso. Cada sección o ajuste se trabaja en una rama propia:
   * `seccion/organizacion-tiempos`
   * `seccion/formatos-redaccion`
   * `seccion/citacion-referencias`
   * `seccion/presentacion-defensa`
3. **Commits descriptivos:** Guardar avances con mensajes claros que expliquen el cambio realizado (por ejemplo: `feat: redactar seccion de organizacion y tiempos`).
4. **Pull Requests (PR) y revisión cruzada:** Abrir un PR hacia `main`, asignar al compañero como revisor, comentar mejoras o correcciones y resolver conflictos si ocurren antes de hacer *Merge*.
5. **Versionado y entrega:** Registrar cambios relevantes en `CHANGELOG.md`, exportar el manual en PDF dentro de `entregas/` y crear la etiqueta correspondiente (`v1.0`, `v1.1`, etc.) en GitHub.

## Integrantes del equipo
* **José Manuel:** Organización y gestión de tiempos (`01-organizacion-y-tiempos.md`) y presentación/defensa (`04-presentacion-y-defensa.md`).
* **Diego:** Formatos y redacción (`02-formatos-y-redaccion.md`) y citación y referencias (`03-citacion-y-referencias.md`).

## Institución
* **Universidad Valle del Momboy**
