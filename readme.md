# HTML - CSS

- HTML5 Y CSS3 AF 75948 - Grupo 103047
- Duración: 25 horas
- Fecha inicio: 30/11/2026
- Fecha fin: 04/12/2026
- Horario: 9:00 - 14:00

- Instructor: Alejandro Cerezo Lasne <alce65@hotmail.es>
- Repositorio: <https://github.com/IconoTC/HTML5-Y-CSS3-AF-75948---Grupo-103047.git>

## Temario original

- HTML. 
    - Arquitectura de aplicaciones Web. 
    - El lenguaje HTML. 
    - Estructura básica de un documento HTML. 
    - Organización de texto. 
    - Hipertexto: links HTML. 
    - Imágenes. 
    - Tablas. 
    - La entrada de usuario. Formularios. 
    - Interacción con CSS. 
    - Interacción con JavaScript. 
- HTML5. 
    - Compatibilidad de los navegadores. 
    - Artículos, secciones, cabeceras. 
    - Nuevos componentes de formulario. 
    - Audio. 
    - Video. 
    - Otras APIs de intercambio de información. 
- CSS3. 
    - Arquitectura, propósito y alcance de CSS. 
    - Inclusión de elementos CSS en páginas HTML5. 
    - Hojas de estilo, reglas y propiedades. 
    - Herencia de estilos: resolución de conflictos. 
    - Tratamiento de textos. 
    - Gestión de imágenes. 
    - Organización de tablas. 
    - Definición de la estructura de una página HTML5. 
    - Transformaciones, transiciones y animaciones.

## Desarrollo

### Dia 1 (Lunes 30/11/2026)

- Presentación formador y alumnos. Curso
- Requisitos técnicos
  - Navegador web actualizado (Google Chrome, ...)
  - Editor de código (Visual Studio Code, ...)
  - Repositorio GitHub
    - Documentación
    - Recursos y tools

- Introducción a HTML  
  - Arquitectura de aplicaciones Web
  - El lenguaje HTML (demo-01)
    - Etiquetas y atributos
    - Hipertexto: links HTML
    - Imágenes
    - Comentario
    - Etiquetas más usadas: p, h1-h6, a, img, div, span
  
- Validación y estructura de un documento HTML (demo-02)
  - Elementos imprescindibles y recomendables
  - Documentos HTML5: html, head, body
  - Favicon: .ico v. .svg

- HTML en la Web (demo-03)
  - Interacción con CSS
  - Interacción con JavaScript

[descanso] 11:30 - 12:00

- Elementos del head (demo-04)
  - Metadatos
  - Título de la página
  - Enlaces a recursos externos: favicon, CSS, JavaScript, fuentes, ... 
  - Metadatos para SEO y redes sociales

- Revisión del estándar HTML. Clasificación de etiquetas.

- Etiquetas principales de HTML (demo-05): tags

- Sectioning:
  - `<header>`: Encabezado de una sección o página.
  - `<footer>`: Pie de página o sección.
  - headings: `<h1>` a `<h6>`: Títulos y subtítulos de secciones.
  - `<hgroup>`: Agrupación de encabezados y párrafos relacionados.
  - `<nav>`: Contenedor de enlaces de navegación.
  - `<section>`: Agrupación temática de contenido.
  - `<article>`: Contenido independiente y autocontenible.
  - `<address>`: Información de contacto del autor o propietario de la página.
  - `<aside>`: Contenido relacionado pero separado del contenido principal.

  - header y footer en secciones y artículos
  - uso de hgroup y headings
  - validación de la estructura
  - section v. article

### Dia 2 (Martes 01/12/2026)

- Sectioning (2):
  - `<main>`: (grouping) Contenido principal de la página (etiqueta de grouping).

  - Semántica en HTML5 y roles Aria
    - uso de clases y css para cambiar la estética de los elementos semánticos (e.g. headings)
    - roles aria y aria-label

Otras etiquetas:
  - grouping
    - párrafos: `<p>`
    - `<pre>`: Texto preformateado.
    - `<blockquote>`
    - `<hr>` 
    - listas: `<ul>`, `<ol>`, `<li>`, `<menu>` 
    - `<dl>`, `<dt>` and `<dd>`
    - `<div>`: Contenedor genérico sin significado semántico específico (etiqueta de grouping).

- Text formatting:
  - `<strong>`: Texto importante.
  - `<em>`: Texto enfatizado.
  - `<small>`: Texto de menor importancia.
  - ...

- enlaces (anchor): `<a>`: enlaces externos o internos a la página 

[descanso] 11:30 - 12:00

- Nuevas páginas: enlaces entre páginas (demo-06): porfolio
- Embedding content:
  - `<img>`: Incrustación de imágenes en la página.
  - `<figure>` and `<figcaption>` 
  - `<iframe>`: Incrustación de otra página web dentro de la actual.
  - `<iframe>`: Videos de YouTube.
  - `<video>`: Reproducción de video.
  - `<audio>`: Reproducción de audio.

- Tablas en html
  - `<table>`: Contenedor para una tabla de datos.
  - `<tr>`: Fila de la tabla.
  - `<th>`: Celda de encabezado de la tabla.
  - `<td>`: Celda de datos de la tabla.

### Dia 3 (Miércoles 02/12/2026)

- Formularios:
  - `<form>`: Contenedor para elementos de formulario.
  - `<input>`: Campos de entrada de datos.
  - `<input type="checkbox">`: Casilla de verificación.
  - `<input type="radio">`: Botón de opción.
  - `<textarea>`: Área de texto multi-linear.
  - `<select>`: Menú desplegable.
  - `<button>`: Botón interactivo.
  - `<label>`: Etiqueta para elementos de formulario.
  - `<fieldset>`: Contenedor para agrupar elementos de formulario.
  - `<legend>`: Título para un grupo de elementos (fieldset) de formulario.

- Elementos interactivos
  - De otros tipos: `<a>`, `<button>`, `<input>` ...     
  - `<details>`: Contenido adicional que el usuario puede mostrar u ocultar.
    - `<summary>`: Resumen o título para el contenido de `<details>`.
  - `<dialog>`: Diálogo modal o ventana emergente.
  - atributo `popover`
  - JS: in-line v. scripts internos o externos

- CSS
  - Concepto de CSS: propósito
  - Inclusión de CSS en HTML: inline, interno, externo 
  - Arquitectura de CSS: selectores, propiedades, valores, reglas, hojas de estilo

[descanso] 11:10 - 11:40

- Selectores CSS
  - Selectores básicos: por etiqueta, clase, id
  - Selectores de atributos
  - Selectores de agrupación y descendencia
  - Alternativa actual: anidamiento (nesting) de selectores
  - Pseudo-clases y pseudo-elementos


- Especificidad y herencia de estilos
  - Reglas de especificidad: inline > id > clase > etiqueta
  - Herencia de estilos: cómo los estilos se propagan a través del árbol DOM
  - Resolución de conflictos: cómo se aplican los estilos cuando hay múltiples reglas que coinciden

- Elementos del lenguaje CSS
  - Pseudo-elementos: 
    - `::first-letter`, 
    - `::first-line`,
    - `::before`, 
    - `::after`,
    - `::marker`,
  - Pseudo-clases: 
    - `:hover`, 
    - `:focus`, 
    - `:nth-child()`, ...

- Posibles ejercicios

  - [🕹️ 🌍QUIZ: Well aimed? How well do you know CSS selectors?](https://codepen.io/pehaa/full/ROapJZ)
    Juego de preguntas sobre selectores CSS

  - [🕹️ 🌍CSS Quiz - Specificity Wars](https://codepen.io/pehaa/pen/dEpvXN)
    Juego de preguntas sobre la especificidad de los selectores CSS

### Dia 4 (Jueves 03/12/2026)

- Especificidad y herencia de estilos (2)
  - Cascada en caso de igual especificidad: último estilo declarado
  - Herencia de estilos: cómo los estilos se propagan a través del árbol DOM

- Elementos del lenguaje CSS
  - Pseudo-clases: 
    - `:target`

  - Variables y funciones CSS
    - Variables CSS: `--nombre-variable`
    - Funciones CSS: `calc()`, `var()`, `rgb()`, ...
    - Paletas de colores
    - Escala de tamaños para la tipografía
    - Guías de estilo (Style Guides)
    - Hojas de CSS básicas: reset 

[descanso] 11:15 - 11:45

- Elementos del lenguaje CSS (continuación)
  - Unidades de medida en CSS
    - Absolutas: `cm`, `mm`, `in`, `pt`, `pc`
    - "Absolutas": `px`
    - Relativas: `%`, `em`, `rem`, `vw`, `vh`, `vmin`, `vmax`
    - Rem vs Em

- Diseño (Layout) de páginas web con CSS
  - Box model: contenido, padding, border, margin
    - Box-sizing: content-box vs border-box
  - Display: block, inline, inline-block, none
<!-- 
  - Layouts clásicos: float, clear, inline-block
-->
  - Flexbox: diseño flexible para contenedores y elementos hijos (1)


### Dia 5 (Viernes 04/12/2026)

- Diseño (Layout) de páginas web con CSS
 - Flexbox: diseño flexible para contenedores y elementos hijos  (2)
    - Ejemplo de un layout realista

  - Grid: diseño de cuadrícula para organizar elementos en filas y columnas 

[descanso] 11:30 - 12:00
[Encuesta] 

- Position: static, relative, absolute, fixed & anchors

- Responsive Web Design (RWD)
  - Media queries: diseño adaptativo para diferentes tamaños de pantalla
  - Enfoques de diseño:
    - Mobile-first
    - Desktop-first
    - Mobile-only
  - Mobile-first design: enfoque de diseño que prioriza la experiencia móvil
    - Menus hamburguesa

  - Ejemplo final: página web responsive con HTML5 y CSS3
    - RWD Mobile First
      - Menus
      - Cambios en el layout
      - Responsive directamente con Grid 
      - Transformaciones y transiciones
      - Cambios en las variables de :root
      - Imágenes responsive en HTML

<!-- No incluido
  - CSS Dinámico: Transiciones y animaciones
  - Theme selector solo con CSS: has()
  - Recortes de imágenes: shape-outside 
-->