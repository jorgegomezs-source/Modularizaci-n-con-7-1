# 📐 Modularización con 7-1 - BEM & SCSS Architecture

Una demostración completa de una arquitectura escalable de CSS utilizando **BEM (Block Element Modifier)** y **SCSS**, con un sistema de carpetas bien organizado.

## 🎯 ¿Qué es este proyecto?

Este proyecto es un ejemplo funcional que demuestra:

1. **Metodología BEM** - Convenciones de nomenclatura consistentes
2. **Arquitectura SCSS** - Organización modular de estilos
3. **Componentes Reutilizables** - Botones, tarjetas, perfiles
4. **Responsive Design** - Grillas flexibles y adaptables
5. **Mejores Prácticas** - Variables, mixins, y organización clara

---

## 📁 Estructura de Carpetas

```
pixel-perfect-project/
├── scss/                           # Código fuente SCSS
│   ├── main.scss                   # Archivo principal (imports)
│   ├── abstracts/                  # Herramientas sin CSS directo
│   │   ├── _variables.scss         # Variables (colores, espacios, tipografía)
│   │   └── _mixins.scss            # Mixins reutilizables
│   ├── base/                       # Estilos globales
│   │   ├── _reset.scss             # Reset/Normalize
│   │   └── _typography.scss        # Tipografía base
│   ├── layout/                     # Componentes de estructura
│   │   ├── _header.scss            # Encabezado
│   │   ├── _footer.scss            # Pie de página
│   │   └── _grid.scss              # Sistema de grilla
│   └── components/                 # Componentes específicos (BEM)
│       ├── _buttons.scss           # Componente Button
│       ├── _course-card.scss       # Componente Course Card
│       └── _profile.scss           # Componente Profile
├── dist/
│   ├── index-complete.html         # Demo interactiva completa
│   └── css/
│       └── styles.css              # CSS compilado
└── assets/                         # Imágenes y recursos
```

---

## 🎨 Metodología BEM Explicada

### ¿Qué es BEM?

BEM = **Block Element Modifier**

Una convención de nomenclatura que hace el CSS más mantenible:

```
.block {}
.block__element {}
.block__element--modifier {}
```

### Ejemplos en el Proyecto

#### **Block** (Bloque principal)

```scss
.button {
}
.course-card {
}
.profile {
}
```

#### **Element** (Parte del bloque)

```scss
.button__icon {
}
.course-card__image {
}
.course-card__title {
}
.profile__avatar {
}
.profile__name {
}
```

#### **Modifier** (Variación)

```scss
.button--primary {
}
.button--secondary {
}
.button--large {
}
.course-card__tag--new {
}
.course-card--featured {
}
.profile--vertical {
}
```

---

## 🔧 Componentes Incluidos

### 1. **Button Component**

Variantes: Primary, Secondary, Success, Danger
Tamaños: Small, Default, Large
Estados: Normal, Hover, Disabled, Loading
Estilos: Full Width, Icon

```html
<button class="button button--primary">Primary</button>
<button class="button button--secondary button--large">Large Secondary</button>
<button class="button button--success" disabled>Disabled</button>
```

### 2. **Course Card Component**

Muestra tarjetas de cursos con:

- Imagen con efecto hover
- Etiquetas (Nuevo, Destacado, Popular)
- Metadatos (duración, nivel, rating)
- Precio con descuento
- Call-to-action button

Variantes:

- Standard
- Featured (con borde especial)
- Compact (versión reducida)

```html
<article class="course-card course-card--featured">
  <div class="course-card__image-container">
    <img src="..." alt="..." class="course-card__image" />
    <span class="course-card__tag course-card__tag--new">Nuevo</span>
  </div>
  <div class="course-card__content">
    <h3 class="course-card__title">Título del Curso</h3>
    <p class="course-card__description">Descripción...</p>
    <button class="course-card__button">Ver curso</button>
  </div>
</article>
```

### 3. **Profile Component**

Muestra perfiles de usuario con:

- Avatar con estado online/offline
- Nombre y rol
- Biografía
- Estadísticas (proyectos, rating, clientes)
- Skills/tags
- Acciones (seguir, mensaje)

Variantes:

- Horizontal
- Vertical (para grillas de equipo)
- Compact

```html
<div class="profile">
  <div class="profile__avatar">
    <img src="..." alt="..." class="profile__avatar-image" />
    <div class="profile__avatar-status"></div>
  </div>
  <div class="profile__info">
    <h3 class="profile__name">Juan López</h3>
    <p class="profile__role">Frontend Developer</p>
  </div>
  <!-- Más elementos... -->
</div>
```

---

## 🎯 Variables SCSS

### Colores

```scss
$primary-color: #4a90e2;
$secondary-color: #333333;
$accent-color: #f5a623;
$success-color: #27ae60;
$danger-color: #e74c3c;
```

### Espaciados (Escala 8px)

```scss
$spacing-xs: 0.25rem; // 4px
$spacing-sm: 0.5rem; // 8px
$spacing-md: 1rem; // 16px
$spacing-lg: 1.5rem; // 24px
$spacing-xl: 2rem; // 32px
```

### Tipografía

```scss
$font-main: "Inter", sans-serif;
$font-size-base: 1rem;
$font-weight-bold: 700;
$line-height-normal: 1.5;
```

### Sombras

```scss
$shadow-sm: 0 2px 4px rgba(0, 0, 0, 0.08);
$shadow-md: 0 4px 12px rgba(0, 0, 0, 0.1);
$shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.12);
```

---

## 🚀 Mixins Disponibles

```scss
@include media-tablet {
} // @media (max-width: 768px)
@include media-mobile {
} // @media (max-width: 480px)
@include flex-center {
} // Flexbox centrado
@include box-shadow-subtle {
} // Sombra suave
@include transition {
} // Transición suave
@include line-clamp(2) {
} // Truncar a 2 líneas
```

---

## 📱 Responsive Design

La arquitectura incluye breakpoints para:

- **Desktop**: Sin restricción (1200px max container)
- **Tablet**: `@media (max-width: 768px)` - 2 columnas, espacios reducidos
- **Mobile**: `@media (max-width: 480px)` - 1 columna, stack vertical

Ejemplo con grid:

```scss
.grid {
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));

  @include media-tablet {
    grid-template-columns: repeat(2, 1fr);
  }

  @include media-mobile {
    grid-template-columns: 1fr;
  }
}
```

---

## 💡 Principios Aplicados

### 1. **Separación de Responsabilidades**

- `abstracts/` → Solo variables y mixins
- `base/` → Estilos globales
- `layout/` → Estructura de la página
- `components/` → Componentes independientes

### 2. **Nomenclatura BEM Consistente**

```
.block__element--modifier
```

Evita conflictos de nombres y mejora la mantenibilidad

### 3. **Variables Reutilizables**

Todos los valores (colores, espacios, fuentes) están centralizados

### 4. **Mixins para Patrones Comunes**

```scss
@mixin transition {
  transition: all 0.3s ease-in-out;
}
```

### 5. **Mobile-First (opcional)**

Estilos base para mobile, luego media queries para screens mayores

---

## 🛠️ Cómo Compilar SCSS

### Opción 1: Con Sass CLI

```bash
# Instalar Sass globalmente
npm install -g sass

# Compilar a CSS
sass scss/main.scss dist/css/styles.css

# Compilar en modo watch
sass --watch scss:dist/css
```

### Opción 2: Con npm scripts

En `package.json`:

```json
{
  "scripts": {
    "sass": "sass --watch scss:dist/css",
    "build": "sass scss/main.scss dist/css/styles.css"
  }
}
```

Luego:

```bash
npm run sass
```

---

## 📖 Cómo Usar los Componentes

### Button Simples

```html
<!-- Variante primaria -->
<button class="button button--primary">Enviar</button>

<!-- Con modificadores -->
<button class="button button--danger button--large button--full">
  Eliminar (Ancho completo)
</button>

<!-- Grupo de botones -->
<div class="button-group">
  <button class="button button--primary">Guardar</button>
  <button class="button button--secondary">Cancelar</button>
</div>
```

### Course Cards en Grid

```html
<div class="grid grid--3cols">
  <article class="course-card">
    <!-- contenido -->
  </article>
  <!-- más cards... -->
</div>
```

### Perfiles de Equipo

```html
<div class="grid grid--4cols">
  <div class="profile profile--vertical">
    <!-- contenido del perfil -->
  </div>
  <!-- más perfiles... -->
</div>
```

---

## 🎓 Lo que Aprenderás

1. **Cómo organizar un proyecto CSS grande** - Estructura clara y modular
2. **Metodología BEM** - Convenciones consistentes
3. **Potencia de SCSS** - Variables, mixins, anidamiento
4. **Componentes reutilizables** - Código DRY (Don't Repeat Yourself)
5. **Responsive design** - Mobile-first y breakpoints
6. **Mejores prácticas** - Mantenibilidad y escalabilidad

---

## 📊 Estructura de Colores

| Variable           | Color     | Uso                   |
| ------------------ | --------- | --------------------- |
| `$primary-color`   | `#4A90E2` | CTA principal, links  |
| `$secondary-color` | `#333333` | Texto principal       |
| `$accent-color`    | `#F5A623` | Acentos, destacados   |
| `$success-color`   | `#27AE60` | Estados exitosos      |
| `$danger-color`    | `#E74C3C` | Destructivas, errores |
| `$warning-color`   | `#F39C12` | Advertencias          |

---

## 🔄 Flujo de Trabajo Típico

1. **Define variables** en `abstracts/_variables.scss`
2. **Crea mixins** en `abstracts/_mixins.scss` para patrones comunes
3. **Importa todo** en `main.scss` en el orden correcto
4. **Crea componentes** en `components/` siguiendo BEM
5. **Compila SCSS** a CSS
6. **Usa clases BEM** en HTML

---

## 💾 Archivo Compilado

El archivo `dist/css/styles.css` ya está compilado y listo para usar.

Para hacerlo manualmente:

```bash
sass scss/main.scss dist/css/styles.css
```

---

## 📝 Notas Importantes

- Los espaciados siguen una **escala modular de 8px**
- Todos los componentes son **mobile-responsive**
- Las **transiciones y animaciones** son suaves (0.3s)
- Las **sombras** varían según importancia (sm, md, lg)
- Los **bordes redondeados** tienen consistencia

---

## 🚀 Próximos Pasos

Para extender este proyecto:

1. **Agregar más componentes** (cards, modales, navegación)
2. **Crear variantes** de componentes existentes
3. **Implementar temas** (light/dark mode)
4. **Documentar con Storybook** o similar
5. **Automatizar compilación** con herramientas build

---

## 📚 Recursos Externos

- [BEM Methodology](http://getbem.com/)
- [SCSS Documentation](https://sass-lang.com/documentation)
- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

---

## ✨ Características Destacadas

✅ Arquitectura clara y escalable
✅ Componentes BEM bien estructurados
✅ Variables centralizadas
✅ Mixins reutilizables
✅ Totalmente responsive
✅ CSS compilado listo para usar
✅ Ejemplos funcionales completos
✅ Comentarios explicativos
✅ Fácil de mantener y extender

---

**Creado con ❤️ para demostraciones educativas**

Ver `dist/index-complete.html` para ver todos los componentes en acción.
