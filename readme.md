🤾‍♂️ ¡Aprende Balonmano! — Infografía PWA Interactiva

Una aplicación web progresiva (PWA) educativa diseñada para enseñar los fundamentos del balonmano a jóvenes de 12 a 17 años. Construida siguiendo los principios de diseño instruccional de Mayer, esta infografía digital se presenta en un único archivo HTML autocontenido, sin necesidad de servidores ni configuraciones complejas.

✨ Características Principales

100% Autocontenida: Toda la aplicación (HTML, CSS, JavaScript, Service Worker y Web App Manifest) reside en un solo archivo balonmano-ninos.html.

PWA Instalable y Offline: Incluye un Service Worker y un Manifest generados dinámicamente mediante Blobs de JavaScript. Funciona sin conexión a internet una vez cargada y muestra un banner de instalación interactivo.

Diseño Instruccional de Mayer: Fomenta el aprendizaje a través de una mascota guía (Leo), presenta información estructurada de arriba hacia abajo y elimina la carga cognitiva innecesaria.

Interactividad y Gamificación: Cuenta con un mini-cuestionario (Quiz) interactivo rotativo con feedback visual inmediato (aciertos/errores).

Animaciones y Efectos Visuales: Implementa animaciones CSS puras (@keyframes bounce, wiggle) y modernos efectos hover interactivos (Sweep to Right, Underline Reveal, Icon Slide).

Diseño Responsivo y Accesible: Adaptable a dispositivos móviles (Mobile-First) utilizando el sistema de grillas de Bootstrap 5. Incluye soporte para lectores de pantalla (aria-live, aria-label) y respeta la preferencia de reducción de movimiento (prefers-reduced-motion).

🛠️ Tecnologías Utilizadas

HTML5 Semántico: Estructura limpia y accesible (<header>, <main>, <section>, <footer>).

CSS3 Vanilla: Variables CSS, Grid/Flexbox, animaciones y transiciones.

JavaScript (ES6): Lógica del quiz, manipulación del DOM, registro del Service Worker y gestión del prompt de instalación de la PWA.

Bootstrap 5 (CDN): Para el sistema de grillas (row, col) y utilidades básicas de espaciado.

Google Fonts: Tipografías Baloo 2 (para títulos) y Nunito (para cuerpo de texto).

🚀 Cómo ejecutar el proyecto

Dado que el proyecto es un único archivo sin dependencias locales, su ejecución es extremadamente sencilla:

Descarga o copia el contenido del archivo balonmano-ninos.html.

Haz doble clic sobre el archivo para abrirlo directamente en tu navegador web predeterminado (Google Chrome, Firefox, Safari, Edge).

Para probar la PWA y el modo offline: * Es recomendable servir el archivo mediante un servidor local simple (por ejemplo, usando la extensión Live Server en VS Code o ejecutando python -m http.server en la terminal).

Al navegar, verás la opción de "Instalar App" y podrás desconectar la red para probar el funcionamiento sin internet.

📝 Instrucciones de Personalización (IMPORTANTE)

Antes de entregar o compartir este proyecto, debes actualizar los créditos de autoría en el pie de página (footer) del documento HTML.

Busca la siguiente sección al final del archivo balonmano-ninos.html:

<!-- ✏️ REEMPLAZA: Sonia Suasnabar -->
<p class="mb-0 fs-5">Creado por: <strong class="hover-effect-12 pr-1 pb-1">Sonia Suasnabar Centeno</strong></p>


Reemplaza "Sonia Suasnabar Centeno" con tu nombre o los datos requeridos por tu institución.

📚 Fuentes y Referencias

El contenido educativo y los datos clave de esta aplicación están basados en la infografía original de balonmano publicada por EL MUNDO (Coordinación: F.A. Anguís · Textos: Carolina G. Miranda).