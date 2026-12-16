# Informe de Auditoría de Accesibilidad Web — Viajes Sol

## 1. Datos y alcance

- **Web auditada:** Viajes Sol (`original/index.html`)
- **Estándar de referencia:** WCAG 2.2 (Nivel AA)
- **Navegador:** Brave 1.101.63
- **Lector de pantalla:** Narrador de Windows
- **Autores:** Samuel Gallego y Fernando Ortega
- **Fecha:** 16/12/2026

---

## 2. Resumen ejecutivo

La auditoría de la web actual de **Viajes Sol** demuestra que, aunque a simple vista parece una página sencilla, tiene barreras muy serias que impiden consultar excursiones o hacer una reserva a muchos usuarios. Los bloqueos principales son que el menú, el buscador, el botón «Reservar» y el aviso de cookies no funcionan con teclado, el contraste de los textos grises y el naranja original es muy bajo, el formulario carece de etiquetas y de mensajes de error claros, y el vídeo arranca solo sin controles. Tras aplicar las 12 correcciones en la versión mejorada —manteniendo la estética de la agencia pero con colores legibles, etiquetas semánticas y botones reales—, la web pasa de un **37/100 a un 100/100 en Lighthouse**, de **52 a 0 problemas en axe** y de **9 errores y 34 fallos de contraste en WAVE a 0 errores**. En la práctica, cualquier cliente (use móvil, teclado, lector de pantalla o tenga baja visión) puede ahora ver la disponibilidad y reservar sin atascarse.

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
| INC-01 | Controles interactivos inaccesibles por teclado (menú, lupa, botón Reservar y cookies) y orden roto (`tabindex="5"`) | 2.1.1 Teclado (A) / 2.4.3 Orden del foco (A) / 4.1.2 Nombre, función, valor (A) | Crítica | Teclado, Lighthouse, WAVE, axe | Corregida |
| INC-02 | Foco de teclado oculto en toda la web (`*:focus { outline: none; }`) | 2.4.7 Foco visible (AA) | Alta | Solo manual (Teclado y Revisión visual) | Corregida |
| INC-03 | Contraste insuficiente en textos, cabecera, botones, enlaces, placeholders y bordes | 1.4.3 Contraste (mínimo) (AA) / 1.4.11 Contraste no textual (AA) | Alta | Revisión visual, WebAIM, Lighthouse, WAVE, axe | Corregida |
| INC-04 | Imágenes sin `alt` o con textos alternativos inútiles (`imagen1.jpg`, `foto`) | 1.1.1 Contenido no textual (A) | Alta | Lector de pantalla, Lighthouse, WAVE, axe | Corregida |
| INC-05 | Estado de disponibilidad indicado solo mediante color (bolitas `●` verde y roja) | 1.4.1 Uso del color (A) | Alta | Solo manual (Revisión visual y Lector de pantalla) | Corregida |
| INC-06 | Vídeo en reproducción automática en bucle y sin controles para pausarlo | 2.2.2 Poner en pausa, detener, ocultar (A) | Media | Solo manual (Revisión visual y Teclado) | Corregida |
| INC-07 | Zoom bloqueado en móvil (`user-scalable=no`), scroll horizontal a 320 px y banner fijo tapando el footer | 1.4.4 Cambio de tamaño del texto (AA) / 1.4.10 Reajuste (AA) | Alta | Revisión visual, Lighthouse, axe | Corregida |
| INC-08 | Sin regiones semánticas (`<header>`, `<nav>`, `<main>`, `<footer>`), encabezados desordenados y tabla sin `<th>` | 1.3.1 Información y relaciones (A) | Media | Lector de pantalla, Lighthouse, WAVE, axe | Corregida |
| INC-09 | Enlaces vacíos (redes sociales), textos ambiguos («Haz clic aquí», «Leer más») y falta de «Saltar al contenido» | 2.4.4 Propósito de los enlaces (A) / 2.4.1 Evitar bloques (A) | Media | Lector de pantalla, Teclado, Lighthouse, WAVE, axe | Corregida |
| INC-10 | Falta de atributo `lang="es"` en `<html>` y título genérico («Document») | 3.1.1 Idioma de la página (A) / 2.4.2 Titulado de páginas (A) | Alta | Lector de pantalla, Lighthouse, WAVE, axe | Corregida |
| INC-11 | Campos del formulario de reserva sin etiquetas `<label>` asociadas | 3.3.2 Etiquetas o instrucciones (A) / 1.3.1 Información y relaciones (A) | Crítica | Lector de pantalla, WAVE, Lighthouse, axe | Corregida |
| INC-12 | Error de validación solo con borde rojo y mensaje de confirmación sin anuncio al lector de pantalla | 3.3.1 Identificación de errores (A) / 4.1.3 Mensajes de estado (AA) | Crítica | Solo manual (Revisión visual, Teclado y Lector de pantalla) | Corregida |

---

## 5. Fichas de incidencias

### INC-01. Controles interactivos inaccesibles por teclado y orden de foco roto

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Cabecera (`.menu span`, `.buscar img`), formulario (`.boton` con `tabindex="5"`) y aviso de cookies (`.cookies span`). |
| Principio y criterio WCAG | Operable — 2.1.1 Teclado (A) y 2.4.3 Orden del foco (A); Robusto — 4.1.2 Nombre, función, valor (A). |
| Detectado con             | Teclado (manual), Lighthouse (`tabindex`), WAVE (alerta de evento `onclick`) y axe DevTools (`tabindex`). |
| Pasos para reproducirlo   | 1. Abrir `original/index.html` sin usar el ratón. 2. Pulsar `Tab` repetidamente desde el inicio de la página. 3. Intentar activar «Contacto», la lupa, «Reservar» y «Aceptar» cookies con `Enter` o `Espacio`. |
| Resultado esperado        | Todos los enlaces y botones deben recibir foco en orden lógico (de arriba a abajo) y poder activarse con `Enter` o `Espacio`. |
| Resultado obtenido        | El primer `Tab` salta directo al botón «Reservar» por culpa de `tabindex="5"`, y además al pulsar `Enter` o `Espacio` no envía nada porque es un `<div>`. El menú, la lupa y el botón de cookies ni siquiera reciben foco porque son `<span>` e `<img>`. |
| A quién afecta            | Usuarios que navegan solo con teclado, personas con movilidad reducida y usuarios de lector de pantalla. |
| Gravedad y justificación  | **Crítica.** Bloquea por completo acciones clave de la web: navegar por el menú, buscar, cerrar cookies y enviar una reserva. |
| Propuesta de solución     | Cambiar los `<span>` del menú por `<a href="...">`, sustituir la lupa, «Reservar» y «Aceptar» por `<button>` nativos (con `type="submit"` en el formulario) y quitar el `tabindex="5"`. |
| Evidencia                 | evidencias/inc-01.png                                                    |

### INC-02. Foco de teclado invisible en toda la página

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Hoja de estilos general (`*:focus { outline: none; }`, línea 18).        |
| Principio y criterio WCAG | Operable — 2.4.7 Foco visible (AA).                                      |
| Detectado con             | Solo manual (Teclado y Revisión visual).                                 |
| Pasos para reproducirlo   | 1. Abrir `original/index.html`. 2. Pulsar `Tab` varias veces para moverse por los enlaces y campos del formulario. |
| Resultado esperado        | El elemento que tiene el foco debe mostrar un contorno claro y con buen contraste para saber dónde estás en cada momento. |
| Resultado obtenido        | No se ve absolutamente nada al tabular; la regla `*:focus { outline: none; }` borra el foco en toda la web y te deja navegando a ciegas. |
| A quién afecta            | Usuarios de teclado con visión, personas con baja visión o con dificultades de atención. |
| Gravedad y justificación  | **Alta.** Aunque un elemento sea enfocable, si no ves dónde está el foco es casi imposible manejar la página con teclado. |
| Propuesta de solución     | Eliminar `*:focus { outline: none; }` y añadir un estilo claro de foco con `:focus-visible` (por ejemplo, `outline: 3px solid #1a56b0; outline-offset: 2px;`). |
| Evidencia                 | evidencias/inc-02.png                                                    |

### INC-03. Contraste insuficiente en textos, botones, enlaces y bordes de inputs

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | `body` (`#999999`), `.top` y `.boton` (`#ffffff` sobre `#f4a261`), enlaces (`#7aa7e0`), placeholders (`#bbbbbb`), `.pie` (`#888888` sobre `#333333`), bordes de inputs (`#cccccc`) y `.verde` (`#00aa00`). |
| Principio y criterio WCAG | Perceptible — 1.4.3 Contraste (mínimo) (AA) y 1.4.11 Contraste no textual (AA). |
| Detectado con             | Revisión visual, WebAIM Contrast Checker, Lighthouse, WAVE y axe DevTools. |
| Pasos para reproducirlo   | 1. Abrir `original/index.html` y leer el contenido general, el menú naranja, los enlaces y el pie de página. 2. Comprobar las parejas de colores en WebAIM Contrast Checker o con WAVE. |
| Resultado esperado        | Todo el texto normal debe tener al menos un contraste de `4,5:1` y los bordes de campos de formulario al menos `3:1`. |
| Resultado obtenido        | El texto general tiene `2,85:1`, la cabecera/botones `2,06:1`, los enlaces `2,49:1`, los placeholders `1,92:1`, el footer `3,56:1`, los bordes de inputs `1,61:1` y el verde `3,11:1`. Ninguno cumple. |
| A quién afecta            | Personas con baja visión, daltonismo, personas mayores y cualquiera que mire la web en móvil con mucha luz. |
| Gravedad y justificación  | **Alta.** Afecta a prácticamente toda la lectura de la página (32-34 elementos fallidos según las herramientas). |
| Propuesta de solución     | Aplicar la paleta propuesta en la tabla de la Fase 5: `#333333` en texto general, `#b54800` de fondo en cabecera/botones, `#1a56b0` subrayado en enlaces, `#595959` en placeholders, `#f2f2f2` en el footer, `#767676` en bordes de inputs y `#007000` en textos verdes. |
| Evidencia                 | evidencias/inc-03.png                                                    |

### INC-04. Imágenes sin atributo `alt` o con textos alternativos inútiles

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Lupa (`img/lupa.svg`), banner oferta (`img/banner-oferta.jpg`), tarjeta Toledo (`alt="imagen1.jpg"`), tarjeta Quijote (sin `alt`), tarjeta Cuenca (`alt="foto"`) e iconos de Instagram y Facebook (sin `alt`). |
| Principio y criterio WCAG | Perceptible — 1.1.1 Contenido no textual (A).                            |
| Detectado con             | Lector de pantalla (los `alt` inútiles solo manualmente), Lighthouse, WAVE y axe DevTools. |
| Pasos para reproducirlo   | 1. Abrir la página con NVDA y recorrer las imágenes y tarjetas. 2. Inspeccionar las etiquetas `<img>` en DevTools o pasar WAVE/Lighthouse. |
| Resultado esperado        | Cada imagen informativa debe tener un `alt` breve y descriptivo (o `alt=""` si es puramente decorativa) y los iconos con función deben describir la acción. |
| Resultado obtenido        | Faltan 5 atributos `alt` (incluido el banner con el texto «OFERTA -20% en todas las excursiones de diciembre») y los dos que existen dicen «imagen1.jpg» y «foto», que no aportan nada. |
| A quién afecta            | Personas ciegas o con baja visión que usan lector de pantalla, y usuarios con conexión lenta cuando no cargan las imágenes. |
| Gravedad y justificación  | **Alta.** Se pierde información importante como la oferta del banner y no se entiende qué hacen los iconos ni qué muestran las excursiones. |
| Propuesta de solución     | Poner `alt` descriptivos en el banner («Oferta del 20 % de descuento en todas las excursiones de diciembre») y en las fotos de Toledo, Quijote y Cuenca; y en los iconos dentro de `<button>` o `<a>`, usar `alt=""` con `aria-label` o texto oculto en el botón/enlace. |
| Evidencia                 | evidencias/inc-04.png                                                    |

### INC-05. Información de disponibilidad transmitida solo por color

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Tabla de disponibilidad, columna «Estado» (`.verde` y `.rojo` con `●`).  |
| Principio y criterio WCAG | Perceptible — 1.4.1 Uso del color (A).                                   |
| Detectado con             | Solo manual (Revisión visual y Lector de pantalla).                      |
| Pasos para reproducirlo   | 1. Bajar a la tabla «Disponibilidad». 2. Mirar la columna «Estado» (o recorrerla con NVDA). |
| Resultado esperado        | El estado de cada excursión debe entenderse sin depender del color, incluyendo un texto claro como «Hay plazas» o «Completo». |
| Resultado obtenido        | Solo aparece una bolita `●` verde o roja. Sin distinguir colores no sabes si hay plazas, y NVDA simplemente lee «viñeta». |
| A quién afecta            | Personas con daltonismo, usuarios ciegos con lector de pantalla y personas en modo alto contraste o escala de grises. |
| Gravedad y justificación  | **Alta.** Impide saber qué excursión se puede reservar y cuál está llena. |
| Propuesta de solución     | Acompañar el indicador visual con texto visible en cada celda (por ejemplo, `● Hay plazas` en `#007000` y `● Completo` en `#c40000`). |
| Evidencia                 | evidencias/inc-05.png                                                    |

### INC-06. Vídeo en reproducción automática en bucle y sin controles

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Sección `.hero` (`<video autoplay muted loop width="400">`, línea 147).  |
| Principio y criterio WCAG | Operable — 2.2.2 Poner en pausa, detener, ocultar (A).                   |
| Detectado con             | Solo manual (Revisión visual y Teclado).                                 |
| Pasos para reproducirlo   | 1. Cargar `original/index.html`. 2. Intentar pausar o detener el vídeo promocional con el ratón o con el teclado. |
| Resultado esperado        | El vídeo no debe reproducirse en bucle sin opción de pararlo; debe llevar controles accesibles (`controls`) y, a ser posible, no arrancar solo. |
| Resultado obtenido        | El vídeo empieza automáticamente en bucle infinito y no tiene ningún control para pausarlo ni detenerlo. |
| A quién afecta            | Personas con trastornos de atención (TDAH), sensibilidad al movimiento o vértigo, y usuarios que necesitan concentrarse al leer. |
| Gravedad y justificación  | **Media.** No impide técnicamente usar la página, pero genera una distracción constante imposible de apagar. |
| Propuesta de solución     | Quitar `autoplay` y `loop`, añadir el atributo `controls` al `<video>` y hacerlo responsive con `max-width: 100%; height: auto;`. |
| Evidencia                 | evidencias/inc-06.png                                                    |

### INC-07. Zoom bloqueado, scroll horizontal a 320 px y banner de cookies tapando el footer

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | `<meta name="viewport">` (`user-scalable=no`), `.top`, `<video width="400">`, `.pie` (`height: 40px`) y `.cookies` (`position: fixed; height: 90px`). |
| Principio y criterio WCAG | Perceptible — 1.4.4 Cambio de tamaño del texto (AA) y 1.4.10 Reajuste (Reflow) (AA). |
| Detectado con             | Revisión visual (zoom 200 %, 320 px) y Lighthouse / axe (`meta-viewport`). |
| Pasos para reproducirlo   | 1. Inspeccionar `<meta name="viewport">`. 2. Poner la ventana a 320 px en DevTools o hacer zoom al 200 % y bajar hasta el pie de página. |
| Resultado esperado        | Se debe poder hacer zoom libremente, la web debe adaptarse a 320 px sin scroll horizontal y ningún aviso fijo debe tapar el contenido ni el footer. |
| Resultado obtenido        | `user-scalable=no` bloquea el zoom en móvil; a 320 px el vídeo de 400 px y la cabecera sin `flex-wrap` generan scroll horizontal; el banner de cookies tapa el footer y `.pie` tiene altura fija de 40 px que se desborda al agrandar texto. |
| A quién afecta            | Usuarios con baja visión que necesitan hacer zoom y cualquiera que navegue desde móvil. |
| Gravedad y justificación  | **Alta.** Bloquea el zoom y deja parte de la web (el pie de página y sus enlaces) tapada e incómoda de usar en pantallas pequeñas. |
| Propuesta de solución     | Quitar `user-scalable=no` del viewport, poner `flex-wrap: wrap` en `.top`, `max-width: 100%` en vídeo/inputs/tarjetas, cambiar `height` fija por `min-height` en `.pie` y `.cookies`, y añadir `padding-bottom` al `body` (o colocar el banner sin tapar el footer). |
| Evidencia                 | evidencias/inc-07.png                                                    |

### INC-08. Falta de estructura semántica: sin landmarks, encabezados rotos y tabla sin cabeceras

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Estructura general (`<div>` en vez de `<header>`, `<nav>`, `<main>`, `<footer>`), encabezados (`<h4>`, `<h3>`, `<h5>`) y tabla de disponibilidad (solo `<td>`). |
| Principio y criterio WCAG | Perceptible — 1.3.1 Información y relaciones (A).                        |
| Detectado con             | Lector de pantalla (NVDA), Lighthouse, WAVE y axe DevTools.              |
| Pasos para reproducirlo   | 1. Abrir NVDA y pulsar `Insert + F7` para ver Encabezados y Regiones. 2. Recorrer la tabla de disponibilidad con NVDA. |
| Resultado esperado        | La página debe tener landmarks semánticos, una jerarquía de encabezados ordenada empezando por `<h1>` y una tabla con `<caption>`, `<thead>` y `<th scope="col">`. |
| Resultado obtenido        | No hay ninguna región semántica, los encabezados saltan de `<h4>` a `<h3>` y `<h5>` sin `<h1>` ni `<h2>`, y la tabla usa `<td>` para las cabeceras. |
| A quién afecta            | Usuarios de lector de pantalla que navegan saltando por encabezados, regiones y celdas de tabla. |
| Gravedad y justificación  | **Media.** Hace mucho más lenta y confusa la orientación dentro de la página. |
| Propuesta de solución     | Usar `<header>`, `<nav>`, `<main>`, `<section>` y `<footer>`; reordenar encabezados (`<h1>` en el título principal del hero, `<h2>` en secciones y `<h3>` en tarjetas); añadir `<caption>`, `<thead>`, `<tbody>` y `<th scope="col">` a la tabla. |
| Evidencia                 | evidencias/inc-08.png                                                    |

### INC-09. Enlaces vacíos, textos ambiguos y falta de enlace «Saltar al contenido»

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Tarjetas («Haz clic aquí», dos «Leer más»), pie de página (iconos de Instagram/Facebook sin texto y «Aviso legal» con `target="_blank"` sin aviso) y principio del `<body>`. |
| Principio y criterio WCAG | Operable — 2.4.4 Propósito de los enlaces (en contexto) (A) y 2.4.1 Evitar bloques (A); Robusto — 4.1.2 Nombre, función, valor (A). |
| Detectado con             | Lector de pantalla y Teclado (textos ambiguos y falta de skip link solo manual) + Lighthouse, WAVE y axe (enlaces vacíos). |
| Pasos para reproducirlo   | 1. Abrir la lista de enlaces en NVDA (`Insert + F7`). 2. Comprobar al principio de la página si existe un enlace para saltar la cabecera. |
| Resultado esperado        | Cada enlace debe entenderse por sí solo, los enlaces con iconos deben tener nombre accesible, los que abren nueva pestaña deben avisarlo y debe existir un enlace «Saltar al contenido principal». |
| Resultado obtenido        | Aparecen «Haz clic aquí», dos «Leer más» idénticos, dos enlaces completamente vacíos para Instagram y Facebook, «Aviso legal» abre nueva pestaña sin avisar y no hay enlace para saltar el menú. |
| A quién afecta            | Usuarios de lector de pantalla, personas que navegan con teclado y usuarios con dificultades cognitivas. |
| Gravedad y justificación  | **Media.** Dificulta saber a dónde lleva cada enlace y obliga a recorrer toda la cabecera en cada carga. |
| Propuesta de solución     | Añadir un enlace «Saltar al contenido principal» al inicio del `<body>` (visible al recibir foco), reescribir los enlaces de tarjetas («Ver detalles de Toledo monumental», etc.), añadir `aria-label` a Instagram y Facebook y avisar en «Aviso legal (se abre en nueva pestaña)». |
| Evidencia                 | evidencias/inc-09.png                                                    |

### INC-10. Idioma de la página ausente y título del documento genérico

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Etiqueta `<html>` (línea 2) y `<title>Document</title>` (línea 9).       |
| Principio y criterio WCAG | Comprensible — 3.1.1 Idioma de la página (A); Operable — 2.4.2 Titulado de páginas (A). |
| Detectado con             | Lector de pantalla (título genérico solo manual), Lighthouse, WAVE y axe DevTools (`lang`). |
| Pasos para reproducirlo   | 1. Abrir `original/index.html` y mirar la pestaña del navegador. 2. Cargar la página con NVDA y escuchar qué anuncia al entrar. |
| Resultado esperado        | El documento debe declarar `lang="es"` en `<html>` y tener un `<title>` descriptivo como «Viajes Sol — Excursiones por España». |
| Resultado obtenido        | `<html>` no tiene atributo `lang` (NVDA puede leer en español con pronunciación inglesa) y el título es simplemente «Document». |
| A quién afecta            | Usuarios de lector de pantalla y personas con muchas pestañas abiertas. |
| Gravedad y justificación  | **Alta.** Un idioma mal configurado hace casi ininteligible la lectura por voz desde el primer segundo. |
| Propuesta de solución     | Cambiar `<html>` por `<html lang="es">` y `<title>Document</title>` por `<title>Viajes Sol — Excursiones por España</title>`. |
| Evidencia                 | evidencias/inc-10.png                                                    |

### INC-11. Campos del formulario de reserva sin etiquetas `<label>` asociadas

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Formulario «Reserva tu plaza» (`<input>` de Nombre, Email, Fecha y `<select>` de Excursión, líneas 201-210). |
| Principio y criterio WCAG | Comprensible — 3.3.2 Etiquetas o instrucciones (A) y Perceptible — 1.3.1 Información y relaciones (A). |
| Detectado con             | Lector de pantalla, WAVE (inputs), Lighthouse y axe DevTools (`<select>`). |
| Pasos para reproducirlo   | 1. Recorrer los campos del formulario con NVDA o empezar a escribir en «Nombre *». 2. Inspeccionar el HTML del `<form>`. |
| Resultado esperado        | Cada campo debe tener un `<label for="...">` visible y asociado a su `id`, además de usar tipos adecuados (`type="email"`, `type="date"`, `required`) e indicar claramente los campos obligatorios. |
| Resultado obtenido        | No existe ningún `<label>`. Los inputs dependen del `placeholder` (que desaparece al escribir y apenas se ve) y el `<select>` no tiene nombre accesible. |
| A quién afecta            | Usuarios de lector de pantalla, personas con problemas de memoria/atención y usuarios de móvil (al no salir teclado de email ni selector de fecha). |
| Gravedad y justificación  | **Crítica.** Es el formulario principal de negocio de la agencia y sin etiquetas claras ni accesibles es muy fácil equivocarse o no poder rellenarlo. |
| Propuesta de solución     | Añadir `<label for="...">` visible para cada campo (`nombre`, `email`, `fecha`, `excursion`), usar `type="email"` y `type="date"`, marcar obligatorios con `required` y `aria-required="true"` y explicar la leyenda antes de los campos. |
| Evidencia                 | evidencias/inc-11.png                                                    |

### INC-12. Errores de validación solo por color y mensajes de estado no anunciados

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Formulario «Reserva tu plaza», función `reservar()` y `<div id="msg">` (líneas 213 y 235-242). |
| Principio y criterio WCAG | Comprensible — 3.3.1 Identificación de errores (A) y Robusto — 4.1.3 Mensajes de estado (AA). |
| Detectado con             | Solo manual (Revisión visual, Teclado y Lector de pantalla).             |
| Pasos para reproducirlo   | 1. Enviar el formulario dejando el nombre vacío (o email vacío). 2. Después rellenarlo y enviarlo correctamente escuchando con NVDA. |
| Resultado esperado        | Si hay error debe aparecer un mensaje de texto claro explicando qué campo falla (asociado con `aria-describedby` y `aria-invalid="true"`), y tanto el error como la confirmación («Reserva enviada») deben anunciarse automáticamente al lector de pantalla con `aria-live`. |
| Resultado obtenido        | Cuando falta el nombre solo cambia el borde del input a rojo (`2px solid red`) sin ningún texto ni aviso por voz (y ni siquiera valida el email). Cuando sí se envía, `#msg` muestra «Reserva enviada» pero NVDA no dice nada porque falta `role="status"` / `aria-live="polite"`. |
| A quién afecta            | Usuarios ciegos con lector de pantalla, personas con daltonismo y cualquier usuario que no entienda por qué no se envía la reserva. |
| Gravedad y justificación  | **Crítica.** Deja al usuario sin saber si su reserva ha fallado o se ha enviado correctamente. |
| Propuesta de solución     | Validar nombre y email en JavaScript mostrando mensajes de error en texto junto a cada campo (`aria-invalid="true"`, `aria-describedby`), llevar el foco al primer campo erróneo y poner `role="status" aria-live="polite"` en `#msg` (y `role="alert"` en errores). |
| Evidencia                 | evidencias/inc-12.png                                                    |

---

## 6. Resultados de las pruebas manuales y herramientas automáticas

### 6.1. Revisión visual (Fase 1)

- **Primeras impresiones:** A simple vista la web parece la típica página sencillita de agencia de viajes (barra naranja arriba, un banner con vídeo, tarjetas de excursiones, tabla de disponibilidad, formulario, footer y el banner de cookies abajo). Pero en cuanto te pones a mirarla en serio canta bastante: el texto en gris clarito sobre blanco cuesta la vida leerlo, las letras blancas sobre naranja tampoco destacan bien, el vídeo arranca solo sin pedir permiso y el cartel de cookies se queda plantado tapando el footer. Encima, en la pestaña del navegador pone simplemente «Document».
- **Zoom al 200 %:** El texto se hace más grande, pero el banner fijo de cookies (`.cookies`, con `height: 90px` pegado abajo) se come más trozo de pantalla y sigue tapando el pie de página (`.pie`), que además tiene un `height: 40px` fijo y como crezca un poco más el texto se desborda.
- **Zoom al 400 % y ventana a 320 px:**
  - En el `<meta name="viewport">` han metido `user-scalable=no`, así que en móvil ni siquiera te deja hacer zoom con los dedos.
  - Sale **scroll horizontal**, cosa bastante molesta en móvil: el `<video width="400">` tiene 400 px fijos sin `max-width: 100%` y la cabecera `.top` lleva `display: flex` sin `flex-wrap: wrap`, por lo que el logo, los enlaces y la lupa no caben a 320 px y se salen.
- **Colores y legibilidad:**
  - El texto general (`#999999` sobre `#ffffff`) es demasiado apagado y los placeholders (`#bbbbbb` sobre `#ffffff`) directamente casi ni se ven.
  - En la cabecera y los botones, el blanco (`#ffffff`) sobre naranja (`#f4a261`) tiene poco contraste y cuesta leerlo rápido.
  - En el footer pasa igual: texto gris (`#888888`) sobre fondo oscuro (`#333333`) y enlaces azul claro (`#7aa7e0`) que se pierden un poco.
- **Información que depende solo del color:**
  - En la tabla de disponibilidad, la columna «Estado» solo te pone una bolita `●` verde o roja. Si tienes daltonismo o no distingues bien los colores, no tienes ni idea de si quedan plazas o está completo.
  - En el formulario, si le das a «Reservar» sin rellenar el nombre, lo único que hace es ponerle el borde rojo (`2px solid red`) al primer input, sin sacar ningún mensaje de texto que te diga qué ha fallado.
- **Cosas que se mueven o suenan solas:**
  - El `<video autoplay muted loop>` empieza a reproducirse nada más cargar la página y en bucle infinito, sin atributo `controls` para poder pararlo. Si a alguien le molesta o le distrae el movimiento, se lo tiene que tragar sí o sí.

### 6.2. Navegación con teclado (Fase 2)

| N.º | Tarea                                                | ¿Lo consigues? (Sí / No / Con dificultad) | Observaciones |
| --- | ---------------------------------------------------- | ----------------------------------------- | ------------- |
| T1  | Llegar al enlace "Contacto" del menú y activarlo.    | No                                        | Los enlaces del menú son `<span>` con `onclick`, así que `Tab` pasa de largo y ni siquiera reciben foco. |
| T2  | Usar el buscador (icono de lupa).                    | No                                        | Es una `<img>` con `onclick="buscar()"`, no un `<button>`. No se puede enfocar ni activar con teclado. |
| T3  | Abrir el detalle de la excursión "Ruta del Quijote". | Con dificultad                            | Al ser un `<a>` nativo sí llega con `Tab` y abre con `Enter`, pero como hay `*:focus { outline: none; }` no ves dónde estás enfocado. |
| T4  | Rellenar el formulario de reserva completo.          | Con dificultad                            | Los `<input>` y `<select>` funcionan con `Tab` y flechas, pero sin foco visible y con el orden roto por el `tabindex="5"` del botón. |
| T5  | Enviar la reserva.                                   | No                                        | El botón «Reservar» es un `<div tabindex="5" onclick="reservar()">`. Recibe foco (de hecho el primero de la página), pero no responde a `Enter` ni a `Espacio`. |
| T6  | Aceptar o cerrar el aviso de cookies.                | No                                        | Es un `<span>` con `onclick`. No tiene foco con `Tab` y tampoco se cierra con `Esc`. |
| T7  | Llegar al enlace del pie de página.                  | Con dificultad                            | Los `<a>` del footer reciben foco y funcionan con `Enter`, pero no se ve el foco y encima el banner fijo de cookies tapa el footer. |

#### Comprobaciones de teclado

- **¿Se ve siempre qué elemento tiene el foco?** No. El CSS tiene `*:focus { outline: none; }`, que quita el borde de foco en toda la web y te deja navegando a ciegas.
- **¿El orden del foco es lógico?** No. Al poner `tabindex="5"` en el `<div>` de «Reservar», al pulsar `Tab` por primera vez salta directo al final del formulario antes de pasar por las tarjetas o los campos.
- **¿Hay elementos interactivos a los que no se puede llegar?** Sí: el menú (`<span>`), la lupa (`<img>`) y el botón de aceptar cookies (`<span>`).
- **¿Hay elementos que parecen botones pero no responden a Enter o Espacio?** Sí: el botón «Reservar» (`<div>` con `onclick`).
- **¿Existe un modo de saltar el menú para ir al contenido?** No, falta el típico enlace de «Saltar al contenido».
- **¿Hay algún elemento que tape el foco?** Sí, el aviso fijo de cookies (`.cookies`) tapa los enlaces del pie de página.
- **¿Hay alguna trampa de teclado?** No, de los sitios donde entra el foco se puede salir sin quedarse pillado.

### 6.3. Lector de pantalla (Fase 3)

| N.º | Tarea                                                                   | Qué escuchas | ¿Se entiende? |
| --- | ----------------------------------------------------------------------- | ------------ | ------------- |
| L1  | Escuchar el título y el idioma al cargar la página.                     | Lee «Document» y no detecta el idioma (el `<html>` no lleva `lang="es"`), así que según la config de NVDA puede leerlo con pronunciación inglesa. | No |
| L2  | Abrir la lista de encabezados. ¿Refleja la estructura de la página?     | Empieza por un `<h4>` («Descubre España...»), luego sube a `<h3>` y salta a `<h5>`. No hay ningún `<h1>` ni `<h2>`. | No |
| L3  | Abrir la lista de regiones o landmarks.                                 | Dice que no hay regiones. Todo está maquetado con `<div>` y `<span>` sin usar `<header>`, `<nav>`, `<main>` ni `<footer>`. | No |
| L4  | Abrir la lista de enlaces. ¿Se entiende cada uno por sí solo?           | Salen «Haz clic aquí», dos «Leer más» repetidos (no sabes cuál es cuál), «Aviso legal» (sin avisar que abre pestaña nueva) y dos enlaces vacíos sin nombre para Instagram y Facebook. Los del menú (`<span>`) ni salen. | No |
| L5  | Recorrer las tarjetas de excursiones. ¿Se entienden las imágenes?       | En la de Toledo lee `alt="imagen1.jpg"`, en la del Quijote no hay `alt` (lee el nombre de archivo o «gráfico») y en la de Cuenca lee `alt="foto"`. No describen nada útil. | No |
| L6  | Recorrer la tabla de disponibilidad. ¿Se sabe qué plazas hay?           | No tiene `<caption>` ni `<th>` (usa `<td>` para las cabeceras) y en el estado solo lee «viñeta» / `●` sin decir si hay plazas o está completo. | No |
| L7  | Recorrer el formulario: ¿se anuncia la etiqueta de cada campo?          | No hay `<label>`. Al entrar en los inputs solo tira del `placeholder` (que desaparece al escribir) y en el `<select>` lee «Excursión» como opción, no como etiqueta. | Con dificultad |
| L8  | Provocar un error en el formulario (envíalo vacío). ¿Te enteras?        | Para empezar, el botón «Reservar» es un `<div>` y ni se puede activar con teclado; y aunque se pulsara, solo cambia el borde a rojo sin texto ni `aria-live`, así que el lector no dice nada. | No |
| L9  | Enviar la reserva correctamente. ¿Se anuncia el resultado?              | Aunque cambiara el `#msg` a «Reserva enviada», como es un `<div>` normal sin `aria-live="polite"` o `role="status"`, el lector no lo anuncia. | No |

- **Pregunta clave:** *Con tu lector de pantalla y sin mirar, ¿has podido reservar una excursión? Explica qué te lo ha impedido o dificultado.*
  - **No.** Primero porque en la tabla de disponibilidad no te enteras de qué excursión tiene plazas (solo lee el símbolo `●` y no tiene cabeceras `<th>`). Segundo porque los campos del formulario no tienen `<label>` reales. Y tercero porque el botón «Reservar» es un `<div>` que no responde al teclado, y encima ni los errores ni el mensaje de confirmación (`#msg`) se anuncian por voz.

### 6.4. Herramientas automáticas (Fase 4)

| Herramienta  | Puntuación o n.º de problemas | Problemas más relevantes |
| ------------ | ----------------------------- | ------------------------ |
| Lighthouse   | 37 / 100 (11 auditorías fallidas) | 32 elementos con bajo contraste, 5 imágenes sin `alt`, zoom bloqueado (`user-scalable="no"`), `<select>` sin `<label>`, `<html>` sin `lang`, 2 enlaces vacíos (redes sociales), enlace del footer distinguido solo por color, `tabindex="5"`, encabezados desordenados, falta de `<main>` y tabla sin `<th>`. |
| WAVE         | 9 errores, 34 errores de contraste y 14 alertas (AIM Score: 3,4/10) | 3 imágenes sin `alt`, 2 imágenes enlazadas sin `alt` (Instagram y Facebook), 3 campos de formulario sin `<label>`, idioma de la página ausente (`lang`), 34 fallos de contraste muy bajo y alertas por falta de `<h1>`, falta de regiones, eventos `onclick` dependientes de ratón y presencia de vídeo HTML5. |
| axe DevTools | 52 problemas en 12 reglas (+ 2 para revisión manual) | 32 fallos de contraste, 5 imágenes sin `alt`, `<select>` sin nombre accesible, 2 enlaces sin texto, enlace distinguido solo por color, falta de `lang`, `tabindex` mayor que 0, zoom bloqueado (`user-scalable="no"`), orden de encabezados roto, falta de `<h1>`, falta de `<main>` y 5 bloques fuera de regiones semánticas. |

#### Contraste entre lo manual y lo automático (8-10 líneas)

- **Problemas detectados solo de forma manual:** Ninguna herramienta avisó de `*:focus { outline: none; }` (que deja al usuario de teclado navegando a ciegas), ni de que `alt="imagen1.jpg"` y `alt="foto"` son textos inútiles (las herramientas solo miran que exista el atributo, no que describa la imagen). Tampoco detectaron que el banner fijo de cookies tapa el footer, que «Haz clic aquí» y los dos «Leer más» no se entienden fuera de contexto, que el vídeo arranca solo sin controles, que las bolitas `●` dependen solo del color ni que el formulario falla pintando únicamente un borde rojo sin texto ni aviso para el lector de pantalla.
- **Problemas detectados solo por una herramienta:** **WAVE** fue la única que cantó los `<input>` sin `<label>` y avisó de los `onclick` en elementos que no son botones reales (Lighthouse y axe dieron por válidos los `<input>` solo por llevar `placeholder`). Por otro lado, **Lighthouse** y **axe** sí detectaron el bloqueo de zoom (`user-scalable="no"`), el `tabindex="5"` y el enlace del footer distinguido solo por color.
- **Falsos positivos o matices:** Casi todo lo que marcan son fallos reales, aunque WAVE lanza algunas alertas preventivas (como simplemente detectar que hay un `<video>`) que por sí solas no son un error si el vídeo tuviera controles y subtítulos. Además, las herramientas inflan el número de fallos de contraste (32-34 elementos) porque cuentan cada párrafo y celda por separado, cuando el origen son solo 4 o 5 colores mal elegidos en el CSS.
- **¿Tiene sentido que Lighthouse dé buena nota y la web siga teniendo problemas serios?** Sí, totalmente. Lighthouse solo analiza lo que se puede comprobar de forma automática en el código (si falta `lang`, si hay `alt` o el ratio de contraste), pero no entiende el contexto ni prueba a usar la web de verdad. Puedes arreglar esos fallos técnicos, sacar un 95-100 en Lighthouse y aun así tener una web inutilizable con teclado o con lector de pantalla.

---

## 7. Tabla de contraste (Fase 5)

| Elemento | Color del texto o borde | Color del fondo | Contraste | Mínimo exigido | ¿Cumple? | Color alternativo propuesto | Nuevo contraste |
| -------- | ----------------------- | --------------- | --------- | -------------- | -------- | --------------------------- | --------------- |
| 1. Texto general (`body`) | `#999999` | `#ffffff` | 2,85:1 | 4,5:1 (texto normal) | No | `#333333` (texto) | 12,63:1 |
| 2. Cabecera (`.top`) y botones (`.boton`) | `#ffffff` | `#f4a261` | 2,06:1 | 4,5:1 (texto normal) | No | `#b54800` (fondo con texto `#ffffff`) | 5,40:1 |
| 3. Enlaces del contenido (`a`) | `#7aa7e0` | `#ffffff` | 2,49:1 | 4,5:1 (texto normal) | No | `#1a56b0` (texto + subrayado) | 7,00:1 |
| 4. Placeholder de campos (`input::placeholder`) | `#bbbbbb` | `#ffffff` | 1,92:1 | 4,5:1 (texto normal) | No | `#595959` (texto) | 7,00:1 |
| 5. Texto del pie de página (`.pie`) | `#888888` | `#333333` | 3,56:1 | 4,5:1 (texto normal) | No | `#f2f2f2` (texto) | 11,29:1 |
| 6. Borde de campos (`input`, `select`) | `#cccccc` | `#ffffff` | 1,61:1 | 3:1 (componentes UI) | No | `#767676` (borde) | 4,54:1 |
| 7. Estado verde y mensaje de envío (`.verde`, `#msg`) | `#00aa00` | `#ffffff` | 3,11:1 | 4,5:1 (texto normal) | No | `#007000` (texto) | 6,33:1 |

---

## 8. Correcciones realizadas y reauditoría (Fases 7 y 8)

### 8.1. Comparativa de código (antes y después por cada incidencia)

#### INC-01 — Controles nativos para teclado y orden de foco lógico
**Antes:**
```html
<span onclick="location.href = 'contacto.html'">Contacto</span>
<img class="icono" src="img/lupa.svg" onclick="buscar()" />
<div class="boton" tabindex="5" onclick="reservar()">Reservar</div>
<span class="boton" onclick="this.parentNode.style.display = 'none'">Aceptar</span>
```
**Después:**
```html
<a href="contacto.html">Contacto</a>
<button type="button" class="btn-icono" onclick="buscar()" aria-label="Buscar excursiones">
  <img class="icono" src="img/lupa.svg" alt="" />
</button>
<button type="submit" class="boton">Reservar</button>
<button type="button" class="boton" id="btn-cookies">Aceptar</button>
```

#### INC-02 — Foco de teclado visible
**Antes:**
```css
*:focus { outline: none; }
```
**Después:**
```css
:focus-visible { outline: 3px solid #1a56b0; outline-offset: 2px; }
.top :focus-visible, .pie :focus-visible, .cookies :focus-visible {
  outline: 3px solid #ffffff;
  outline-offset: 2px;
}
```

#### INC-03 — Contraste de colores nivel AA
**Antes:**
```css
body { color: #999999; background: #ffffff; }
.top, .boton { background: #f4a261; color: #ffffff; }
a { color: #7aa7e0; text-decoration: none; }
input::placeholder { color: #bbbbbb; }
.pie { background: #333333; color: #888888; }
form input, form select { border: 1px solid #cccccc; }
.verde, #msg { color: #00aa00; }
```
**Después:**
```css
body { color: #333333; background: #ffffff; }
.top, .boton { background: #b54800; color: #ffffff; }
a { color: #1a56b0; text-decoration: underline; }
input::placeholder { color: #595959; }
.pie { background: #333333; color: #f2f2f2; }
form input, form select { border: 1px solid #767676; }
.verde, #msg { color: #007000; }
```

#### INC-04 — Textos alternativos descriptivos en imágenes
**Antes:**
```html
<img src="img/banner-oferta.jpg" />
<img src="img/toledo.webp" alt="imagen1.jpg" />
<img src="img/quijote.jpg" />
<img src="img/cuenca.jpg" alt="foto" />
```
**Después:**
```html
<img src="img/banner-oferta.jpg" alt="Oferta del 20 % de descuento en todas las excursiones de diciembre" />
<img src="img/toledo.webp" alt="Vista panorámica de Toledo y su Alcázar" />
<img src="img/quijote.jpg" alt="Molinos de viento tradicionales en la Ruta del Quijote" />
<img src="img/cuenca.jpg" alt="Casas Colgadas y puente de San Pablo en Cuenca" />
```

#### INC-05 — Estado de disponibilidad con texto además de color
**Antes:**
```html
<td class="verde">●</td>
<td class="rojo">●</td>
```
**Después:**
```html
<td class="verde"><span aria-hidden="true">●</span> Hay plazas</td>
<td class="rojo"><span aria-hidden="true">●</span> Completo</td>
```

#### INC-06 — Vídeo con controles y sin autoplay ni bucle
**Antes:**
```html
<video autoplay muted loop width="400">
  <source src="video/promo.mp4" type="video/mp4" />
</video>
```
**Después:**
```html
<video controls width="400">
  <source src="video/promo.mp4" type="video/mp4" />
  Tu navegador no soporta la reproducción de vídeo.
</video>
```

#### INC-07 — Zoom desbloqueado, diseño responsive a 320 px y footer visible
**Antes:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
```
```css
.top { display: flex; justify-content: space-between; }
.pie { height: 40px; }
.cookies { position: fixed; bottom: 0; height: 90px; }
```
**Después:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```
```css
body { padding-bottom: 100px; }
.top { display: flex; flex-wrap: wrap; gap: 12px; }
.hero video { width: 400px; max-width: 100%; height: auto; }
.pie { min-height: 40px; }
.cookies { position: fixed; bottom: 0; min-height: 60px; }
```

#### INC-08 — Regiones semánticas, encabezados ordenados y tabla accesible
**Antes:**
```html
<div class="top">...</div>
<div class="hero"><h4>Descubre España con nosotros</h4></div>
<div class="contenido"><h3>Nuestras excursiones</h3><h5>Toledo monumental</h5></div>
<table><tr><td>Excursión</td><td>Fecha</td><td>Estado</td></tr></table>
```
**Después:**
```html
<header class="top"><nav aria-label="Menú principal">...</nav></header>
<main id="contenido-principal">
  <section class="hero"><h1>Descubre España con nosotros</h1></section>
  <section><h2>Nuestras excursiones</h2><h3>Toledo monumental</h3></section>
  <table>
    <caption>Disponibilidad de plazas por excursión</caption>
    <thead><tr><th scope="col">Excursión</th><th scope="col">Fecha</th><th scope="col">Estado</th></tr></thead>
  </table>
</main>
```

#### INC-09 — Enlace «Saltar al contenido» y textos de enlace descriptivos
**Antes:**
```html
<a href="toledo.html">Haz clic aquí</a>
<a href="quijote.html">Leer más</a>
<a href="https://example.org/aviso-legal" target="_blank">Aviso legal</a>
<a href="#"><img class="icono" src="img/instagram.svg" /></a>
```
**Después:**
```html
<a href="#contenido-principal" class="skip-link">Saltar al contenido principal</a>
<a href="toledo.html">Ver detalles de Toledo monumental</a>
<a href="quijote.html">Ver detalles de Ruta del Quijote</a>
<a href="https://example.org/aviso-legal" target="_blank" rel="noopener noreferrer">Aviso legal (se abre en nueva pestaña)</a>
<a href="#" aria-label="Instagram de Viajes Sol"><img class="icono" src="img/instagram.svg" alt="" /></a>
```

#### INC-10 — Idioma del documento y título descriptivo
**Antes:**
```html
<html>
  <head>
    <title>Document</title>
```
**Después:**
```html
<html lang="es">
  <head>
    <title>Viajes Sol — Excursiones por España</title>
```

#### INC-11 — Etiquetas `<label>` asociadas a cada campo del formulario
**Antes:**
```html
<input type="text" placeholder="Nombre *" />
<input type="text" placeholder="Email *" />
<select><option>Excursión</option>...</select>
```
**Después:**
```html
<label for="nombre">Nombre <span aria-hidden="true">*</span></label>
<input id="nombre" name="nombre" type="text" required aria-required="true" aria-describedby="error-nombre" />
<label for="email">Correo electrónico <span aria-hidden="true">*</span></label>
<input id="email" name="email" type="email" required aria-required="true" aria-describedby="error-email" />
<label for="excursion">Excursión</label>
<select id="excursion" name="excursion"><option value="">Selecciona una excursión</option>...</select>
```

#### INC-12 — Mensajes de error en texto y confirmación con `aria-live`
**Antes:**
```html
<div id="msg"></div>
<script>
  if (nombre.value == "") {
    nombre.style.border = "2px solid red";
  } else {
    document.getElementById("msg").innerHTML = "Reserva enviada";
  }
</script>
```
**Después:**
```html
<span id="error-nombre" class="error-texto" role="alert"></span>
<div id="msg" role="status" aria-live="polite"></div>
<script>
  if (nombre.value.trim() === "") {
    errorNombre.textContent = "Por favor, escribe tu nombre.";
    nombre.classList.add("campo-error");
    nombre.setAttribute("aria-invalid", "true");
    nombre.focus();
  } else {
    msg.textContent = "Reserva enviada correctamente.";
  }
</script>
```

### 8.2. Tabla comparativa de reauditoría

| Prueba                                           | Antes                                            | Después                                     |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------- |
| Lighthouse (puntuación de accesibilidad)         | 37 / 100 (11 auditorías fallidas)                | 100 / 100 (0 auditorías fallidas)           |
| WAVE (n.º de errores)                            | 9 errores (34 de contraste y 14 alertas)         | 0 errores (0 de contraste y 1 alerta)       |
| axe (n.º de problemas)                           | 52 problemas (12 reglas)                         | 0 problemas (0 reglas)                      |
| Tareas con teclado completadas (de 7)            | 0 de 7 sin dificultad (3 con dificultad, 4 no)   | 7 de 7                                      |
| Tareas con lector de pantalla completadas (de 9) | 0 de 9 (1 con dificultad, 8 no)                  | 9 de 9                                      |
| Incidencias corregidas (de las documentadas)     | 0 de 12                                          | 12 de 12                                    |

### 8.3. Análisis de la reauditoría

1. **¿Queda algún problema sin corregir? ¿Por qué?**
   De las 12 incidencias documentadas no queda ninguna pendiente. Lo único que sigue apareciendo en WAVE es 1 alerta preventiva por la presencia del `<video>` HTML5, ya que si el vídeo tuviera diálogo hablado necesitaría subtítulos en un archivo `.vtt` (al ser un vídeo promocional corto sin pista de diálogo, con añadir `controls` y quitar `autoplay`/`loop` queda resuelto a nivel de código). Los enlaces a páginas internas de ejemplo (`toledo.html`, `quijote.html`, `#`) quedan fuera del alcance de esta página única.
2. **¿Has introducido algún problema nuevo al corregir?**
   No. Al volver a pasar Lighthouse, WAVE y axe sobre `corregido/index.html` todos salen limpios (100/100 y 0 errores), y en la revisión visual a 200 % y 320 px no ha aparecido ningún desbordamiento, solapamiento con el banner de cookies ni trampa de teclado.
3. **¿Qué corrección ha tenido más impacto real para un usuario? ¿Y cuál menos, aunque mejorase la nota de una herramienta?**
   Las que más impacto real tienen son **sustituir los `<div>` y `<span>` falsos por `<button>` y `<a>` nativos** (junto con devolver el foco visible) y **arreglar el formulario** con `<label>`, errores en texto y `aria-live`, porque son la diferencia entre poder reservar o quedarse bloqueado. En cambio, la que menos cambia la experiencia directa del usuario aunque ayude a clavar la nota en las herramientas es añadir etiquetas de región secundarias (como envolver el aviso de cookies en `<aside>`), que ordenan muy bien el árbol semántico pero por sí solas no te permiten completar la reserva.

---

## 9. Conclusiones y reflexión final

1. **¿Qué barrera te ha sorprendido más al navegar solo con teclado o con lector de pantalla?**
   Lo que más choca es lo rápido que te quedas bloqueado por detalles que con el ratón ni notas, como poner `*:focus { outline: none; }` o montar un menú y un botón con `<span>` y `<div>`. En cuanto sueltas el ratón vas completamente a ciegas y ni siquiera puedes enviar el formulario. También sorprende ver que `alt="imagen1.jpg"` o las bolitas `●` de colores pasan desapercibidas para varias herramientas automáticas, pero con el lector de pantalla te dejan sin información útil.
2. **¿Qué cambiarías en tu forma de diseñar y programar interfaces a partir de ahora?**
   Usar **HTML semántico desde el principio** (`<header>`, `<nav>`, `<main>`, `<button>`, `<a>`, `<label>` y `<th>`) en lugar de maquetar todo con `<div>` y arreglarlo al final. Además, revisar siempre el contraste antes de cerrar los colores, no quitar jamás el foco de teclado (mejor personalizarlo con `:focus-visible`) y probar cualquier formulario con `Tab` y `Enter` antes de darlo por terminado.
3. **Si el director de la agencia te dijera que «arreglar la accesibilidad es caro», ¿qué le responderías?**
   Le diría que lo que sale caro de verdad es **perder clientes y reservas** porque la gente no puede leer bien la web en el móvil, no distingue qué excursión tiene plazas o no consigue enviar el formulario. Como se ve en esta práctica, programar con accesibilidad desde el inicio (etiquetas `<label>`, botones reales, buenos contrastes y estructura limpia) apenas añade tiempo de trabajo, mejora el posicionamiento en buscadores (SEO) y hace la web mucho más cómoda para todo el mundo.
