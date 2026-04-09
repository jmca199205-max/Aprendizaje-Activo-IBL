📊 Infografía Interactiva: Aprendizaje Activo e IBL
Proyecto de infografía web interactiva de tipo lista ("Top 5"), construida exclusivamente con HTML semántico y CSS puro (Vanilla CSS).

HTML5CSS3VanillaResponsive

📁 Estructura del Proyecto
El proyecto es ligero y autocontenido. No requiere dependencias, npm ni servidores de compilación.

├── index.html      # Archivo principal (contiene HTML + CSS embebido)└── README.md       # Este archivo
🚀 Cómo visualizarlo
Descarga o clona el repositorio.
Haz doble clic en el archivo index.html.
Se abrirá en tu navegador. Pasa el cursor sobre los elementos de la lista para ver los efectos.
🎨 Diseño Visual
Paleta de Colores (Temática Científica)
Color
Código HEX
Uso
🔵 Azul Teal Profundo	#134E5E	Fondo de íconos (hover), títulos
🟢 Verde Teal Medio	#3CB4A0	Semicírculo inicial, etiquetas, bordes
🟠 Naranja Cálido	#F28C38	Línea ondulada animada (acento)

Tipografía e Íconos
Fuente: Inter (Sans-serif limpia).
Íconos (Emojis): 🔬 ❓ ⏳ 📖 🎯
⚙️ Guía Técnica y de Personalización
El archivo index.html contiene comentarios didácticos dentro del bloque <style> (marcados con ⚙️) para facilitar su edición. Aquí se explica la arquitectura de los dos efectos principales:

1. Efecto #18: Semicírculo Animado (Íconos)
El círculo numerado no es una imagen, se construye dinámicamente usando pseudoelementos y recortes geométricos:

::before crea la mitad superior (clip-path: inset(0 0 50% 0)).
::after crea la mitad inferior y se oculta rotándola 180 grados sobre su borde superior (transform: rotate(-180deg) con transform-origin: 50% 0%).
Al hacer :hover, la transición devuelve el ::after a rotate(0deg), revelando el círculo completo.
⚙️ Para cambiar la velocidad de rotación:
Busca .icon-circle::after dentro del <style> y modifica el tiempo en el transition:

css

/* Actual: 0.5s. Ejemplo para hacerlo más lento: */
transition: transform 0.8s ease-in-out, background-color 0.4s ease-in-out;
2. Efecto #24: Línea de Menú Ondulada (Subrayado)
El subrayado del título al pasar el cursor no es un borde, es un patrón SVG repetido como fondo (background-image):

En reposo, el fondo está desplazado fuera del texto (background-position: -200px).
Al hacer :hover, la animación @keyframes wave-slide desplaza el fondo de -100px a 0 repetidamente.
⚙️ Para cambiar el color de la onda:
Busca .item-title y localiza el background-image. El color está codificado como %23F28C38 (%23 es el símbolo #). Cambia F28C38 por tu color HEX.

⚙️ Para cambiar el SVG por un diseño propio en Base64:

Crea tu SVG (asegúrate de que el viewBox tenga ancho 100).
Pásalo a Base64.
Reemplaza el url("data:image/svg+xml,...") por:
css

background-image: url("data:image/svg+xml;base64,[TU_CADENA_BASE64_AQUÍ]");
(Asegúrate de que el nuevo ancho coincida con el valor de background-size)

⚙️ Para cambiar la velocidad de la onda:
Modifica el 1.2s en la regla .list-item:hover .item-title (ej: 0.6s para rápido, 2s para lento).

📱 Responsividad
El diseño es estrictamente Mobile First. El área táctil de cada ítem tiene un min-height de 80px. La escala se controla mediante 3 breakpoints: 640px (Tablets), 1024px (Escritorio) y 1280px (Pantallas grandes).

📄 Créditos y Fuente
Diseñado por: Joshely Camacho Agip

Fuente bibliográfica:

Navigating Pedagogical Innovation in Higher Education: Education Academics' Experiences with Active and Inquiry-Based Learning in Intensive Teaching
DOI: https://doi.org/10.1007/s10755-025-09807-y