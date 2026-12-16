# Informe de Auditoría de Accesibilidad Web — Viajes Sol

## 1. Datos y alcance

- **Web auditada:** Viajes Sol (`original/index.html`)
- **Estándar de referencia:** WCAG 2.2 (Nivel AA)
- **Navegador:** *(indicar navegador y versión)*
- **Lector de pantalla:** *(indicar NVDA / VoiceOver y versión)*
- **Autores:** *(indicar nombres)*
- **Fecha:** *(indicar fecha)*

---

## 2. Resumen ejecutivo

*(5-8 líneas explicando el estado general de la web, los principales bloqueos encontrados y el impacto de las correcciones, en un lenguaje entendible por el director de la agencia.)*

---

## 3. Metodología y herramientas utilizadas

1. **Revisión visual (Fase 1):** zoom al 200 % y 400 %, ancho de 320 px, revisión de color y movimiento.
2. **Navegación con teclado (Fase 2):** pruebas sin ratón (Tab, Mayús + Tab, Enter, Espacio, Esc, flechas).
3. **Lector de pantalla (Fase 3):** pruebas con NVDA / VoiceOver.
4. **Herramientas automáticas (Fase 4):** Lighthouse, WAVE y axe DevTools.
5. **Contraste de color (Fase 5):** WebAIM Contrast Checker.

---

## 4. Tabla resumen de incidencias

| ID     | Problema | Criterio WCAG | Gravedad | Detectado con | Estado final |
| ------ | -------- | ------------- | -------- | ------------- | ------------ |
| INC-01 |          |               |          |               |              |
| INC-02 |          |               |          |               |              |
| INC-03 |          |               |          |               |              |
| INC-04 |          |               |          |               |              |
| INC-05 |          |               |          |               |              |
| INC-06 |          |               |          |               |              |
| INC-07 |          |               |          |               |              |
| INC-08 |          |               |          |               |              |
| INC-09 |          |               |          |               |              |
| INC-10 |          |               |          |               |              |
| INC-11 |          |               |          |               |              |
| INC-12 |          |               |          |               |              |

---

## 5. Fichas de incidencias

### INC-01. Título breve del problema

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 |                                                                          |
| Principio y criterio WCAG |                                                                          |
| Detectado con             | Teclado / Lector de pantalla / Lighthouse / WAVE / axe / Revisión visual |
| Pasos para reproducirlo   | 1. ... 2. ... 3. ...                                                     |
| Resultado esperado        |                                                                          |
| Resultado obtenido        |                                                                          |
| A quién afecta            |                                                                          |
| Gravedad y justificación  |                                                                          |
| Propuesta de solución     |                                                                          |
| Evidencia                 | evidencias/inc-01.png                                                    |

*(Duplica esta ficha para INC-02 hasta INC-12 o más. Recuerda: mínimo 12 incidencias, al menos 1 de cada principio WCAG, al menos 3 detectadas solo manualmente y al menos 2 de formularios.)*

---

## 6. Resultados de las pruebas manuales y herramientas automáticas

### 6.1. Revisión visual (Fase 1)

- **Primeras impresiones:** 
- **Zoom 200 % / 400 % y 320 px:** 
- **Colores y movimiento:** 

### 6.2. Navegación con teclado (Fase 2)

| N.º | Tarea                                                | ¿Lo consigues? (Sí / No / Con dificultad) | Observaciones |
| --- | ---------------------------------------------------- | ----------------------------------------- | ------------- |
| T1  | Llegar al enlace "Contacto" del menú y activarlo.    |                                           |               |
| T2  | Usar el buscador (icono de lupa).                    |                                           |               |
| T3  | Abrir el detalle de la excursión "Ruta del Quijote". |                                           |               |
| T4  | Rellenar el formulario de reserva completo.          |                                           |               |
| T5  | Enviar la reserva.                                   |                                           |               |
| T6  | Aceptar o cerrar el aviso de cookies.                |                                           |               |
| T7  | Llegar al enlace del pie de página.                  |                                           |               |

### 6.3. Lector de pantalla (Fase 3)

| N.º | Tarea                                                                   | Qué escuchas | ¿Se entiende? |
| --- | ----------------------------------------------------------------------- | ------------ | ------------- |
| L1  | Escuchar el título y el idioma al cargar la página.                     |              |               |
| L2  | Abrir la lista de encabezados. ¿Refleja la estructura de la página?     |              |               |
| L3  | Abrir la lista de regiones o landmarks.                                 |              |               |
| L4  | Abrir la lista de enlaces. ¿Se entiende cada uno por sí solo?           |              |               |
| L5  | Recorrer las tarjetas de excursiones. ¿Se entienden las imágenes?       |              |               |
| L6  | Recorrer la tabla de disponibilidad. ¿Se sabe qué plazas hay?           |              |               |
| L7  | Recorrer el formulario: ¿se anuncia la etiqueta de cada campo?          |              |               |
| L8  | Provocar un error en el formulario (envíalo vacío). ¿Te enteras?        |              |               |
| L9  | Enviar la reserva correctamente. ¿Se anuncia el resultado?              |              |               |

- **Pregunta clave:** *Con tu lector de pantalla y sin mirar, ¿has podido reservar una excursión? Explica qué te lo ha impedido o dificultado.*

### 6.4. Herramientas automáticas (Fase 4)

| Herramienta  | Puntuación o n.º de problemas | Problemas más relevantes |
| ------------ | ----------------------------- | ------------------------ |
| Lighthouse   |                               |                          |
| WAVE         |                               |                          |
| axe DevTools |                               |                          |

#### Contraste entre lo manual y lo automático (8-10 líneas)

- ¿Qué problemas encontraste **solo** con pruebas manuales?
- ¿Qué problemas detectó **solo** una herramienta?
- ¿Alguna herramienta señaló algo que en realidad no era un problema (falso positivo)?
- ¿Tiene sentido que Lighthouse dé una buena nota y la web siga teniendo problemas serios? ¿Por qué?

---

## 7. Tabla de contraste (Fase 5)

| Elemento | Color del texto o borde | Color del fondo | Contraste | Mínimo exigido | ¿Cumple? | Color alternativo propuesto | Nuevo contraste |
| -------- | ----------------------- | --------------- | --------- | -------------- | -------- | --------------------------- | --------------- |
| 1.       |                         |                 |           |                |          |                             |                 |
| 2.       |                         |                 |           |                |          |                             |                 |
| 3.       |                         |                 |           |                |          |                             |                 |
| 4.       |                         |                 |           |                |          |                             |                 |
| 5.       |                         |                 |           |                |          |                             |                 |

---

## 8. Correcciones realizadas y reauditoría (Fases 7 y 8)

### 8.1. Comparativa de código (antes y después por cada incidencia)

*(Incluye aquí los fragmentos de código antes y después vinculados a cada INC-XX.)*

### 8.2. Tabla comparativa de reauditoría

| Prueba                                           | Antes | Después |
| ------------------------------------------------ | ----- | ------- |
| Lighthouse (puntuación de accesibilidad)         |       |         |
| WAVE (n.º de errores)                            |       |         |
| axe (n.º de problemas)                           |       |         |
| Tareas con teclado completadas (de 7)            |       |         |
| Tareas con lector de pantalla completadas (de 9) |       |         |
| Incidencias corregidas (de las documentadas)     |       |         |

### 8.3. Análisis de la reauditoría

1. ¿Queda algún problema sin corregir? ¿Por qué?
2. ¿Has introducido algún problema nuevo al corregir?
3. ¿Qué corrección ha tenido más impacto real para un usuario? ¿Y cuál menos, aunque mejorase la nota de una herramienta?

---

## 9. Conclusiones y reflexión final

1. ¿Qué barrera te ha sorprendido más al navegar solo con teclado o con lector de pantalla?
2. ¿Qué cambiarías en tu forma de diseñar y programar interfaces a partir de ahora?
3. Si el director de la agencia te dijera que "arreglar la accesibilidad es caro", ¿qué le responderías?
