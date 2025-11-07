# Portfolio Web Moderno - Desarrollador en Formación

Un portfolio web moderno y minimalista diseñado para desarrolladores web en formación. Construido con HTML5 semántico, SCSS modular y Bootstrap 5.

## 🎨 Características del Diseño

- **Diseño minimalista y moderno** con paleta de colores profesional
- **Totalmente responsive** (móvil, tablet, escritorio)
- **Animaciones suaves** y efectos de hover
- **Navegación fija** con scroll suave
- **Secciones bien estructuradas** y organizadas
- **Código limpio y comentado**

## 🎯 Paleta de Colores

- **Primario:** #2563EB (Azul)
- **Secundario:** #1F2937 (Gris oscuro)
- **Fondo neutro:** #F9FAFB
- **Acento:** #10B981 (Verde esmeralda)
- **Blanco:** #FFFFFF

## 📂 Estructura del Proyecto

```
portfolio-web/
├── index.html              # Archivo HTML principal
├── css/
│   └── style.css          # CSS compilado desde SCSS
├── scss/
│   ├── style.scss         # Archivo SCSS principal
│   ├── _variables.scss    # Variables de colores, tipografía, etc.
│   ├── _header.scss       # Estilos del header y hero
│   ├── _about.scss        # Estilos de la sección "Sobre mí"
│   ├── _stack.scss        # Estilos del stack tecnológico
│   ├── _projects.scss     # Estilos de la sección proyectos
│   ├── _timeline.scss     # Estilos de timeline y experiencia
│   └── _contact.scss      # Estilos de contacto y footer
├── js/
│   └── main.js           # JavaScript para interacciones
├── img/
│   └── projects/         # Carpeta para imágenes de proyectos
└── README.md            # Documentación del proyecto
```

## 🚀 Secciones Incluidas

### 1. **Header/Navbar**
- Navegación fija con enlaces a todas las secciones
- Efecto de transparencia al hacer scroll
- Responsive con menú hamburguesa en móvil

### 2. **Hero/Presentación**
- Presentación personal con foto de perfil
- Botones de acción (Contacto y CV)
- Diseño centrado y atractivo

### 3. **Sobre mí**
- Descripción personal y profesional
- Habilidades blandas con tags interactivos
- Estadísticas destacadas con animaciones

### 4. **Stack Tecnológico**
- Tecnologías organizadas por categorías (Frontend, Backend, Herramientas)
- Barras de progreso con colores según nivel de dominio
- Sección "Actualmente aprendiendo"

### 5. **Proyectos**
- Cards de proyectos con imágenes y descripciones
- Filtros por categoría
- Enlaces a GitHub y demos en vivo
- Estadísticas de repositorios

### 6. **Experiencia/Timeline**
- Línea de tiempo visual con educación y trabajo
- Filtros por tipo (Educación, Trabajo)
- Diseño responsive adaptativo

### 7. **Intereses Personales**
- Grid de intereses con iconos
- Efectos hover atractivos

### 8. **Contacto**
- Múltiples formas de contacto
- Formulario funcional con validación
- Enlaces a redes sociales

### 9. **Footer**
- Enlaces rápidos y información adicional
- Redes sociales
- Copyright y créditos

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **SCSS/Sass** - Estilos modulares y variables
- **Bootstrap 5** - Framework CSS responsive
- **JavaScript** - Interacciones y animaciones
- **Font Awesome** - Iconos
- **Google Fonts** - Tipografía (Inter)

## 📱 Responsive Design

El portfolio está optimizado para:
- **Móvil:** < 576px
- **Tablet:** 576px - 992px  
- **Escritorio:** > 992px

## ⚙️ Instalación y Uso

### Prerrequisitos
- Node.js y npm instalados
- Sass instalado globalmente: `npm install -g sass`

### Pasos para usar el portfolio:

1. **Personalizar contenido:**
   - Edita `index.html` y reemplaza `[Tu Nombre]` con tu información
   - Actualiza enlaces de redes sociales y contacto
   - Añade tus proyectos reales en la sección correspondiente

2. **Añadir imágenes:**
   - Coloca tu foto de perfil en `img/profile.jpg`
   - Añade capturas de tus proyectos en `img/projects/`

3. **Compilar SCSS (si haces cambios):**
   ```bash
   sass scss/style.scss css/style.css --style=compressed
   ```

4. **Servir localmente:**
   ```bash
   python3 -m http.server 8000
   # O usar Live Server en VS Code
   ```

## 🎨 Personalización

### Cambiar colores:
Edita las variables en `scss/_variables.scss`:
```scss
$primary-color: #TU_COLOR;
$secondary-color: #TU_COLOR;
$accent-color: #TU_COLOR;
```

### Añadir nuevas secciones:
1. Crea un nuevo archivo parcial SCSS: `_nueva-seccion.scss`
2. Impórtalo en `scss/style.scss`
3. Añade la sección HTML en `index.html`
4. Actualiza la navegación

### Modificar animaciones:
Las animaciones están en `js/main.js` usando Intersection Observer API.

## 📋 Lista de Personalización

Antes de usar el portfolio, asegúrate de personalizar:

- [ ] Nombre y información personal
- [ ] Foto de perfil
- [ ] Enlaces de redes sociales
- [ ] Información de contacto (email, teléfono)
- [ ] Proyectos reales con capturas
- [ ] Enlaces a repositorios de GitHub
- [ ] Experiencia laboral y educativa
- [ ] Stack tecnológico personal
- [ ] CV/Resume para descarga

## 🚀 Despliegue

El portfolio puede desplegarse en:
- **Netlify** (recomendado para sitios estáticos)
- **Vercel**
- **GitHub Pages**
- **Cualquier hosting web**

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Puedes usarlo libremente para tu portfolio personal.

## 🤝 Contribuciones

Si encuentras algún error o tienes sugerencias de mejora, no dudes en crear un issue o pull request.

---

**¡Hecho con ❤️ y mucho café ☕**

*Portfolio template creado para desarrolladores web en formación*

