# 🌐 HTML-Fundamentos

¡Bienvenido a **HTML-Fundamentos**! 🚀 Un proyecto educativo perfecto para principiantes en desarrollo web. Aprende los fundamentos de HTML y CSS a través de ejemplos prácticos y un blog temático sobre gatos. 🐱

## 📖 Descripción

Este proyecto es una colección de páginas web simples diseñadas para enseñar y demostrar los conceptos básicos de **HTML** (HyperText Markup Language) y **CSS** (Cascading Style Sheets). Incluye una página de blog con estructura semántica HTML5, artículos entretenidos sobre gatos, y estilos CSS que ilustran selectores básicos.

Ideal para quienes dan sus primeros pasos en el front-end, combinando marcado y estilos para crear páginas web atractivas y funcionales.

## ✨ Características Principales

- 📝 **Página de Blog (blog.html)**: Blog completo con:
  - Estructura semántica HTML5 (`<header>`, `<section>`, `<article>`, `<footer>`)
  - Dos artículos divertidos sobre gatos
  - Imágenes integradas
  - Información de contacto

- 🎨 **Estilos CSS (style.css)**: Demostración de selectores CSS:
  - Selectores por etiqueta (ej. `header h1`)
  - Selectores por clase (ej. `.subtitulo`)
  - Selectores por ID (ej. `#pie-pagina`)
  - Colores vibrantes para resaltar elementos

- 📁 **Archivos Adicionales**: Notas y carpetas para organización
- 🖼️ **Imágenes**: Incluye `cat-pray-cat.png` para ilustrar el contenido

## 📂 Estructura del Proyecto

```
HTML-Fundamentos/
├── .git/                          # 🗂️ Repositorio Git
├── .gitignore                     # 🚫 Archivo de ignorados
├── blog.html                      # 📄 Página principal del blog
├── style.css                      # 🎨 Estilos CSS
├── cat-pray-cat.png               # 🐱 Imagen de gato
├── notes.txt                      # 📝 Notas generales
├── fotos/                         # 📸 Carpeta para fotos
│   └── fotos.txt                  # 📄 Notas sobre fotos
└── README.md                      # 📖 Este archivo
```

## 🛠️ Requisitos Previos

- 🌐 **Navegador web**: Chrome, Firefox, Safari, Edge, etc.
- ✏️ **Editor de código**: VS Code, Sublime Text, Notepad++, etc.
- 🔧 **Git** (opcional): Para clonar y versionar el proyecto
- 📚 **Conocimientos**: Básicos de HTML/CSS (¡o ninguno, es educativo!)

## 🚀 Instalación y Configuración

1. **Clona el repositorio**:
   ```bash
   git clone <URL-del-repositorio>
   cd HTML-Fundamentos
   ```

2. **Verifica archivos**: Asegúrate de que `blog.html`, `style.css` y `cat-pray-cat.png` estén presentes.

3. **¡Abre y disfruta!** Haz doble clic en `blog.html` o arrástralo a tu navegador.

¡Eso es todo! No necesitas servidores ni dependencias complejas. 🎉

## 📋 Uso

### Visualización
- Abre `blog.html` en tu navegador para ver el blog completo con artículos sobre gatos.

### Edición
- Modifica `blog.html` para cambiar contenido, agregar artículos o enlaces.
- Edita `style.css` para experimentar con colores y estilos.
- Guarda y recarga (F5) para ver cambios instantáneos.

### Personalización
- ➕ **Más artículos**: Copia la estructura `<article>` en `blog.html`.
- 🎨 **Nuevos estilos**: Prueba diferentes colores en `style.css`.
- 🖼️ **Imágenes**: Agrega fotos en `fotos/` y actualiza rutas.

## 💻 Ejemplos de Código

### HTML (blog.html)
```html
<header>
    <h1>Blog de Alejandro Gonzalo</h1>
    <h2>Lecheria</h2>
</header>
<section>
    <article>
        <h2>Los gatos son geniales</h2>
        <p class="subtitulo">Porque cazan ratones</p>
        <img src="cat-pray-cat.png" alt="Imagen de gato">
        <p>Lorem ipsum dolor sit amet...</p>
    </article>
</section>
```

### CSS (style.css)
```css
/* Selector por etiquetas */
header h1 {
    color: blueviolet;
}

/* Selector por clases */
.subtitulo {
    color: blue;
}

/* Selector por ID */
#pie-pagina {
    color: brown;
}
```

## 🛠️ Tecnologías

- **HTML5**: Estructura semántica y elementos web.
- **CSS3**: Estilos y presentación visual.
- **Git**: Control de versiones.

## 📚 Guía de Aprendizaje

### HTML Básico
- Estructura: `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`
- Elementos: `<h1>-<h6>`, `<p>`, `<img>`, `<a>`, `<article>`

### CSS Básico
- Selectores: Etiqueta, clase, ID
- Propiedades: `color`, `font-size`, etc.

Recursos: [MDN Docs](https://developer.mozilla.org/es/docs/Web/HTML), [W3Schools](https://www.w3schools.com/html/)

## 🤝 Contribución

¡Contribuciones welcome! 🌟

1. Fork el repo
2. Crea una rama: `git checkout -b feature/nueva-funcion`
3. Commit: `git commit -m 'Agrega nueva función'`
4. Push: `git push origin feature/nueva-funcion`
5. Pull Request

Ideas: Más artículos, estilos avanzados, responsive design, JavaScript básico.

## 📄 Licencia

Licencia MIT - Libre uso con atribución.

## 👨‍💻 Autor

**Alejandro Gonzalo** - Desarrollador web apasionado por el aprendizaje y los gatos. 🐱
- Email: [info@tugato.com](mailto:info@tugato.com)
- Ubicación: Lecheria

## 🔧 Solución de Problemas

- **Página no carga**: Verifica rutas de archivos.
- **Estilos no aplican**: Confirma `<link>` en HTML.
- **Imágenes faltan**: Asegura `cat-pray-cat.png` presente.

## 🚀 Próximos Pasos

- Agregar más páginas
- Diseño responsive
- JavaScript para interactividad
- Tema oscuro

¡Diviértete aprendiendo! Si tienes ideas, contribuye. 😊
