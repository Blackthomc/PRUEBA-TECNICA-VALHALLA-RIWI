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
4. CREAR "ABOUT" Y "SERVICE"
5. CREAR "PRICING" Y "TESTIMONIALS"

# QUE SE HA UTILIZADO HASTA EL MOMENTO:
HTML
• Accesibilidad integrada desde la base: incluye .skip-link para saltar directo al contenido con teclado, etiquetas semánticas (<header>, <nav>, <main>, <section>) y atributos aria-* para dar contexto a lectores de pantalla y ocultar elementos decorativos (aria-hidden="true").
• Menú móvil sin JavaScript: usa la pareja <input type="checkbox" id="menu-toggle"> + <label for="menu-toggle"> para controlar la apertura y cierre de la navegación desde HTML y CSS puros.

CSS
• Sistema de diseño con variables (:root) y fluidez: centraliza colores, radios y anchos en Custom Properties, y combina funciones modernas como clamp() en el h1 y min() en .container para adaptarse a distintos tamaños de pantalla sin depender de múltiples media queries.
• Interactividad y estados accesibles sin JS: usa .menu-toggle:checked ~ .site-nav para desplegar el menú, :focus-visible para resaltar el foco por teclado y :invalid:not(:placeholder-shown) para validar visualmente el correo solo después de que el usuario empieza a escribir. (Ojo: en el bloque :root falta la llave de cierre } antes de * { box-sizing: border-box; } y sobra una  al final del archivo).


HTML

• Semántica específica por tipo de contenido: usa <figure> y <figcaption> para asociar la ilustración con su pie de foto en Nosotros, y <article> para cada tarjeta de servicio, indicando que cada tarjeta es una unidad de contenido independiente y reutilizable.
• Accesibilidad en imágenes e íconos: incluye un alt descriptivo en el <img> para explicar la escena a lectores de pantalla, mientras marca los símbolos decorativos (→, ↗, ⌁, ◎) con aria-hidden="true" para evitar ruido en la lectura por voz.

CSS

• Layout reutilizable con CSS Grid y Flexbox: agrupa .two-column y .services-grid bajo un mismo display: grid para estructurar las secciones, y combina display: flex + flex: 0 0 46px en .service-card y .service-icon para que el círculo del ícono nunca se deforme sin importar cuánto texto tenga la tarjeta.
• Microinteracciones y selectores avanzados: usa :not(.eyebrow) para dar estilo solo al párrafo descriptivo sin afectar la etiqueta superior, y añade microinteracciones sutiles en :hover (como ampliar el gap en .text-link o elevar suavemente las tarjetas con transform: translateY(-3px)).
 
 
 **Tailwind CSS (Utility-first):** estilizado directo en el HTML con clases responsivas (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`), estados de foco accesibles (`focus-visible:outline`) y paleta consistente (`slate-900` + `lime-200`).
- **Carrusel de testimonios sin JavaScript:** implementado con inputs `type="radio"` ocultos (`sr-only`) y modificadores `peer/s1` + `peer-checked/s1:block` de Tailwind, permitiendo navegar entre slides con flechas e indicadores (`<label>`).
- **Semántica y rendimiento:** uso de `<article>`, `<figure>`, `<blockquote>` y `<figcaption>` para citas, más `loading="lazy"` en las imágenes de clientes para optimizar la carga inicial.

 **Footer semántico y accesible:** uso de `<footer>` y `<nav aria-label="Navegación del pie de página">` con enlaces internos a cada sección y botón de retorno rápido al inicio (`#home`).
- **Flexbox adaptativo en pie de página:** diseño *mobile-first* apilado en columna (`flex-direction: column`) con `flex-wrap: wrap` para evitar desbordamientos en pantallas pequeñas.
- **Media queries responsivas:** adaptación progresiva del layout (navegación horizontal en escritorio, formularios en línea, grillas de dos/tres columnas y distribución horizontal del footer) manteniendo consistencia visual en cualquier dispositivo.
