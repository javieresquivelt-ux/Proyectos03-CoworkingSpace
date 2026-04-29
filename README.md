# Proyecto 03 - Coworking Space Landing Page

Este proyecto consiste en la maquetación de una landing page para un espacio de coworking llamado "Cozy Corner", desarrollado con HTML5 y CSS3 moderno.

## Objetivos
El proyecto fue construido para poner en práctica y consolidar los siguientes conceptos:
* Maquetación estructurada con **HTML5** semántico.
* Uso de **Flexbox** para la alineación y distribución de elementos (Header, Navegación, Categorías).
* Uso de **CSS Grid** para la disposición de listas en formato de cuadrícula (Servicios).
* Implementación de **Variables CSS (Custom Properties)** para el control centralizado de colores y tipografías.
* Creación de detalles visuales mediante pseudo-elementos (`::before`).
* Efectos visuales modernos como transparencias y desenfoques usando `backdrop-filter`.
* Importación y aplicación de tipografías desde **Google Fonts**.

## Estructura de archivos
```text
Proyectos03-CoworkingSpace/
├── css/
│   └── style.css            # Hoja de estilos principal del proyecto
├── img/                     # Carpeta de assets gráficos e imágenes (SVGs, JPGs, PNGs)
│   ├── check.svg, location.svg, logo_cozy_corner.svg, room.svg, search.svg, wifi.svg
│   └── office.jpg, office@2x.jpg, rectangle.png
├── js/
│   ├── app.js               # Archivo principal de JavaScript
│   └── vendor/              # Librerías de terceros
├── index.html               # Página principal del proyecto
├── 404.html                 # Página de error 404
├── favicon.ico / icon.png / icon.svg # Iconos para pestañas de navegadores y accesos directos
├── package.json             # Manifiesto del proyecto y dependencias de NPM
├── webpack.common.js        # Configuración común de Webpack
├── webpack.config.dev.js    # Configuración de desarrollo de Webpack
├── webpack.config.prod.js   # Configuración de producción de Webpack
├── robots.txt               # Archivo de directivas para motores de búsqueda
├── site.webmanifest         # Manifiesto de la aplicación web
└── LICENSE.txt              # Archivo de licencia del proyecto
```

## Secciones del sitio

### Header
* Utiliza **Flexbox** (`display: flex; align-items: center;`) para disponer los elementos horizontalmente.
* El logotipo se posiciona a la izquierda, la navegación principal se centra usando márgenes automáticos (`margin-left: auto; margin-right: auto;`) y los accesos de usuario ("Sign In", "Sign Up") a la derecha.
* El botón de "Sign Up" destaca con color de fondo y padding específico, creando una clara llamada a la acción (Call to Action).

### Hero Section
* Presenta una composición asimétrica atractiva. 
* La imagen principal de la oficina está establecida como fondo (`background-image`) ocupando aproximadamente el 61% del ancho.
* **Caja de Contenido (Hero Content):** Se utiliza `backdrop-filter: blur(8px)` sobre un fondo blanco semi-transparente (`rgba(255, 255, 255, 0.70)`) para asegurar que el texto sea completamente legible sobre la imagen de fondo fotográfica.
* **Título:** Hace uso de un pseudo-elemento `::before` posicionado de manera absoluta (`position: absolute;`) para generar una línea horizontal decorativa incrustada al lado derecho del encabezado `h1`.
* **Servicios (Checklist):** Utiliza **CSS Grid** (`display: grid; grid-template-columns: repeat(2, 1fr)`) para disponer los beneficios en dos columnas, y reemplaza la viñeta por defecto de las etiquetas `li` insertando la imagen `check.svg` como fondo posicionado al centro de la izquierda.

### Categorías
* Una fila inferior de tres bloques informativos que utilizan iconos en formato SVG.
* Utiliza **Flexbox** con `justify-content: center` y un espaciado amplio de `gap: 200px` para separar de manera simétrica y homogénea los tres artículos destacados.

## Tecnologías
* HTML5
* CSS3
* Webpack (Configurado para empaquetamiento y optimización)
* NPM (Gestor de paquetes)

## Instalación y uso
1. Clonar el repositorio en tu máquina local o descargar el código fuente.
2. Para visualizar el proyecto de manera estática, basta con abrir el archivo `index.html` directamente en tu navegador web de preferencia.
3. **Uso Avanzado:** Si se desea utilizar el flujo de trabajo de empaquetamiento (Webpack), abrir una terminal en la raíz del proyecto, instalar dependencias con `npm install` y ejecutar los scripts de compilación definidos en el `package.json` (ej: `npm run start`).

## Paleta de colores
El proyecto emplea una paleta de colores contenida en variables CSS globales (`:root`):
* **Verde Oliva / Green Dark** (`#9B9A78`): Usado principalmente como acento visual y en el fondo del botón destacado (Sign Up).
* **Gris Oscuro / Black** (`#313131`): Utilizado como color principal para los textos de títulos, subtítulos y enlaces de navegación, asegurando buen contraste sin llegar a la estridencia del negro puro.
* **Gris Medio / Gray 2** (`#909090`): Empleado en los textos de párrafo y en la línea decorativa del título, logrando establecer una jerarquía de lectura más suave para descripciones.
* **Blanco / White** (`#FFFFFF`): Usado en los textos que van sobre fondos coloreados como en el botón principal.

## Tipografías
Se usan dos familias tipográficas servidas desde **Google Fonts** para crear contraste y jerarquía entre los elementos de texto:
* **Secundaria (Títulos):** `Playfair Display` (Pesos: 400, 600) - Aporta un estilo elegante serif a los encabezados, en especial el `h1`.
* **Primaria (Cuerpo de texto):** `Poppins` (Pesos: 300, 400, 500) - Una tipografía sans-serif geométrica y de alta legibilidad reservada para párrafos, botones, menú de navegación y textos de descripción general.

## Aprendizajes clave
* **Sinergia entre CSS Grid y Flexbox:** Este proyecto demuestra en la práctica que Flexbox resulta excelente para distribuciones uni-dimensionales como alinear los elementos de una barra de navegación, mientras que CSS Grid destaca resolviendo estructuras bi-dimensionales precisas, como la cuadricula (2x2) requerida para la lista de "Servicios" en el Hero Section.
* **Estética Moderna con Backdrop Filter:** La técnica aplicada de combinar fondos semi-transparentes (`rgba`) con un efecto de desenfoque (`blur`) resultó un enfoque óptimo para integrar grandes bloques de texto legibles sobre fondos fotográficos irregulares, aportando a su vez un acabo sumamente elegante ("Glassmorphism").
* **Uso avanzado de Pseudo-elementos:** Se implementó `::before` para renderizar el segmento decorativo del título principal. Esta técnica resultó muy útil ya que permitió enriquecer el estilo visual ahorrando código y evitando incorporar etiquetas vacías (`<span>` o `<div>`) en el HTML, preservando así la pureza semántica de la maquetación.

---

> Proyecto desarrollado como ejercicio de práctica de maquetación web con HTML y CSS.