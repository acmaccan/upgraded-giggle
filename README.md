# Portafolio Personal - Práctica Formativa Obligatoria 1 - Individual

## Descripción del Proyecto
Este es un Trabajo Práctico para la materia de Desarrollo de Sistemas Web (Front End). Consiste en un portafolio personal responsive. Se implementan buenas prácticas de HTML5, CSS3 con Flexbox y Grid, accesibilidad y animaciones interactivas.

---

## Checklist

### Estructura del Proyecto
- [x] Archivo "index.html" ubicado en la raíz
- [x] Carpeta "css" que contenga el archivo "styles.css"
- [x] (Opcional) Carpeta "img" para recursos gráficos
- [x] Archivo "README.md" creado con descripción del TP y este checklist

### Repositorio y Publicación
- [x] Repositorio en GitHub creado
- [x] Proyecto subido al repositorio
- [x] Proyecto publicado utilizando GitHub Pages
- [x] En el "README.md" se indica la URL de GitHub Pages

**URL de GitHub Pages**: https://acmaccan.github.io/upgraded-giggle/

### Uso de Google Fonts
- [x] Enlace a Google Fonts incluido en la sección "head" del HTML
- [x] La tipografía importada se aplica en el sitio
- [x] Se eligieron dos fuentes complementarias:
- **Roboto**: Para el cuerpo del texto. Es una fuente sans-serif, permite una lectura clara del contenido, especialmente en párrafos extensos.
- **Poppins**: Para títulos y encabezados. Es una fuente geométrica que destaca bien en títulos, aporta contraste visual con el cuerpo de texto y mejora la jerarquía visual.

### HTML
- [x] El documento inicia con la declaración DOCTYPE y usa el atributo lang="es"
- [x] Se han incluido las metaetiquetas obligatorias: charset y viewport
- [x] Se ha definido un título descriptivo
- [x] Se han vinculado correctamente el archivo CSS y el enlace a Google Fonts

### Secciones obligatorias en "main"
- [x] Barra de navegación ("nav") presente y contiene al menos 3 enlaces
- [x] Se han insertado al menos 4 comentarios explicativos en el código HTML

### CSS
- [x] Existe el archivo "styles.css" con estilos personalizados
- [x] Se utilizan selectores basados en clases e identificadores
- [x] La tipografía importada desde Google Fonts se aplica correctamente en todos los elementos

### Layout y Organización
- [x] Se ha organizado el layout (especialmente en la sección "tarjetas") utilizando Flexbox o Grid
- ¿Qué ventajas encontraste al utilizar Flexbox o Grid en tu proyecto?
Se utilizó **Flexbox** en la sección de tarjetas y **CSS Grid** en las secciones de habilidades y películas. Ambos métodos hacen el código más limpio, mantenible y verdaderamente responsivo sin duplicación de código. Mejor control sobre la distribución y alineación de elementos, adaptándose automáticamente a diferentes tamaños de pantalla sin necesidad de media queries adicionales.

### Estilización de Componentes
- [x] Se han personalizado los estilos de botones, enlaces y formularios
- [x] Se han ajustado las dimensiones de imágenes y contenedores utilizando unidades relativas (%, rem, vh)
- [x] ¿Qué animación o transición implementaste y por qué consideraste que era adecuada para tu proyecto? Se implementaron varias transiciones:
- **Animación de entrada (slideInDown)**: El header entra suavemente desde arriba al cargar la página
- **Hover en tarjetas**: Elevación suave con `translateY(-10px)` e zoom de imagen (`scale(1.1)`) para indicar interactividad
- **Transiciones en botones**: `scale(1.05)` al hover y `scale(0.98)` al hacer click para feedback táctil
- **Efecto en habilidades**: `translateX(5px)` para deslizamiento sutil
- **Inputs en focus**: Cambio de borde y sombra para indicar interactividad
Estas animaciones permiten una retroalimentación visual al usuario sin invadir, sutiles y a la vez perceptibles.

### Consideraciones Adicionales
- [x] El diseño es responsivo y se visualiza correctamente en distintos dispositivos
- [x] Se aplicaron buenas prácticas de accesibilidad (atributos alt descriptivos en imágenes, labels asociados en formularios, navegación semántica)
- [x] Se añadieron comentarios adicionales describiendo decisiones de diseño

