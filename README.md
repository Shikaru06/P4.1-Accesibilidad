# Práctica 4.1 — Auditoría y corrección de accesibilidad web (DIW)

## Autores
- Samuel Gallego
- Fernando Ortega

## Asignatura y práctica
- **Asignatura:** Diseño de Interfaces Web (DIW) — 2º DAW
- **Práctica:** P4.1 — Auditoría y corrección de accesibilidad web (WCAG 2.2 Nivel AA)

## Descripción de la práctica
En esta práctica se realiza una auditoría completa de accesibilidad web (nivel AA de WCAG 2.2) sobre la página de la agencia ficticia **Viajes Sol** (`original/index.html`), combinando pruebas manuales (revisión visual, zoom al 200 % y 400 %, ancho de 320 px, navegación solo con teclado y lector de pantalla) con herramientas automáticas (Lighthouse, WAVE, axe DevTools y WebAIM Contrast Checker).

A partir de las pruebas se documentan **12 incidencias** con sus capturas de evidencia en `evidencias/`, se aplica una versión corregida en `corregido/index.html` y se realiza la reauditoría final, pasando de `37/100` a **`100/100` en Lighthouse**, de `52` a **`0` problemas en axe** y de `9` errores y `34` fallos de contraste a **`0` errores en WAVE**.

## Estructura del proyecto
- `original/` — Versión original de la web auditada (sin modificar).
- `corregido/` — Versión corregida cumpliendo WCAG 2.2 Nivel AA.
- `evidencias/` — Capturas de pantalla de las 12 incidencias (`inc-01.png` a `inc-12.png`) y de WAVE antes y después.
- `informe.md` — Informe completo de la auditoría, tablas, fichas de incidencias, comparativa de código y conclusiones.

## Instrucciones de ejecución
No requiere instalación de dependencias ni servidor complejo:

1. Descarga o clona el repositorio.
2. Abre la carpeta del proyecto en **Visual Studio Code** (o tu editor habitual).
3. Para probar la web original o la corregida:
   - Puedes abrir directamente `original/index.html` o `corregido/index.html` haciendo doble clic en tu navegador.
   - *(Recomendado para pasar Lighthouse / WAVE / axe)*: haz clic derecho sobre `original/index.html` o `corregido/index.html` en VS Code y selecciona **Open with Live Server**.
4. Consulta el informe completo en `informe.md`.

## Repositorio en GitHub
- **Código fuente:** https://github.com/Shikaru06/P4.1-Accesibilidad
