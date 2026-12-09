AUTOR:[THOMAS CALLE DURANGO]
CLAN:[TURING]
COHORTE:[8]
# Landing page — Valhalla
Proyecto de práctica basado en la Prueba Técnica Frontend · Coder Junior.
# PRACTICAS OBLIGATORIAS
1. Se usan `header`, `nav`, `main`, `section`, `article`, `aside` y `footer` para representar la función de cada bloque y mejorar navegación asistida.
2. CSS Grid organiza las composiciones de dos columnas y las tarjetas; Flexbox resuelve navegación, formularios y alineación de componentes.
3. El menú móvil usa un checkbox asociado a un `label`; las preguntas usan `details/summary`; el acceso a testimonios se resuelve con enlaces a anclas.
# COMMITS
1. CREACIÓN DEL PROYECTO
2. CREACIÓN HEADER
3. CREACIÓN HERO (PRIMERA SECTION)

# QUE SE HA UTILIZADO HASTA EL MOMENTO:
HTML
• Accesibilidad integrada desde la base: incluye .skip-link para saltar directo al contenido con teclado, etiquetas semánticas (<header>, <nav>, <main>, <section>) y atributos aria-* para dar contexto a lectores de pantalla y ocultar elementos decorativos (aria-hidden="true").
• Menú móvil sin JavaScript: usa la pareja <input type="checkbox" id="menu-toggle"> + <label for="menu-toggle"> para controlar la apertura y cierre de la navegación desde HTML y CSS puros.

CSS
• Sistema de diseño con variables (:root) y fluidez: centraliza colores, radios y anchos en Custom Properties, y combina funciones modernas como clamp() en el h1 y min() en .container para adaptarse a distintos tamaños de pantalla sin depender de múltiples media queries.
• Interactividad y estados accesibles sin JS: usa .menu-toggle:checked ~ .site-nav para desplegar el menú, :focus-visible para resaltar el foco por teclado y :invalid:not(:placeholder-shown) para validar visualmente el correo solo después de que el usuario empieza a escribir. (Ojo: en el bloque :root falta la llave de cierre } antes de * { box-sizing: border-box; } y sobra una  al final del archivo).