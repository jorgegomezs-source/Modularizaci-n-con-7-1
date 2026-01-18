# 📚 Archivo: SCSS Structure Breakdown

Descripción detallada de cada archivo SCSS en el proyecto.

---

## 📂 scss/main.scss

**Propósito:** Archivo principal que importa todos los otros archivos en el orden correcto.

```scss
// 1. ABSTRACTS: Configuraciones que no generan CSS directo
@import "abstracts/variables";
@import "abstracts/mixins";

// 2. BASE: Estilos globales y reseteo
@import "base/reset";
@import "base/typography";

// 3. LAYOUT: Estructura de la página
@import "layout/grid";
@import "layout/header";
@import "layout/footer";

// 4. COMPONENTS: Elementos independientes (Metodología BEM)
@import "components/course-card";
@import "components/buttons";
@import "components/profile";
```

**¿Por qué este orden?**

1. Primero variables y mixins (necesarios para el resto)
2. Luego reset y tipografía base (estilos globales)
3. Después layout y estructuras (contenedores)
4. Finalmente componentes (usan todo lo anterior)

---

## 📂 scss/abstracts/\_variables.scss

**Propósito:** Centralizar todos los valores reutilizables.

### Contenido:

#### 🎨 Colores

```scss
$primary-color: #4a90e2; // Azul principal
$secondary-color: #333333; // Gris oscuro texto
$accent-color: #f5a623; // Naranja acentos
$success-color: #27ae60; // Verde éxito
$danger-color: #e74c3c; // Rojo peligro
$warning-color: #f39c12; // Amarillo advertencia
$white: #ffffff; // Blanco
$gray-light: #f5f5f5; // Gris claro
```

#### 📏 Espaciados

Escala modular de 8px:

```scss
$spacing-xs: 0.25rem; // 4px
$spacing-sm: 0.5rem; // 8px
$spacing-md: 1rem; // 16px
$spacing-lg: 1.5rem; // 24px
$spacing-xl: 2rem; // 32px
$spacing-2xl: 3rem; // 48px
$spacing-3xl: 4rem; // 64px
```

#### 🔤 Tipografía

```scss
$font-main: "Inter", "Segoe UI", sans-serif;
$font-size-base: 1rem;
$font-weight-bold: 700;
$font-weight-medium: 500;
$line-height-normal: 1.5;
```

#### 🔲 Bordes

```scss
$border-radius-sm: 4px;
$border-radius-md: 8px;
$border-radius-lg: 12px;
$border-radius-full: 9999px; // Para avatares redondos
```

#### 🌑 Sombras

```scss
$shadow-sm: 0 2px 4px rgba(0, 0, 0, 0.08);
$shadow-md: 0 4px 12px rgba(0, 0, 0, 0.1);
$shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.12);
```

**Ventajas:**

- ✅ Cambiar un color en un solo lugar
- ✅ Coherencia visual en todo el proyecto
- ✅ Fácil de mantener
- ✅ Escalable (agregar temas es simple)

---

## 📂 scss/abstracts/\_mixins.scss

**Propósito:** Definir patrones reutilizables.

### Media Queries

```scss
@mixin media-tablet {
  @media (max-width: 768px) {
    @content;
  }
}

@mixin media-mobile {
  @media (max-width: 480px) {
    @content;
  }
}
```

**Uso:**

```scss
.button {
  padding: 1rem;

  @include media-mobile {
    padding: 0.75rem;
  }
}
```

### Flexbox Centrado

```scss
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}
```

**Uso:**

```scss
.button-group {
  @include flex-center;
  gap: 1rem;
}
```

### Sombras

```scss
@mixin box-shadow-subtle {
  box-shadow: $shadow-sm;
}

@mixin box-shadow-medium {
  box-shadow: $shadow-md;
}
```

### Transiciones

```scss
@mixin transition($property: all, $duration: 0.3s) {
  transition: $property $duration ease-in-out;
}
```

**Uso:**

```scss
.button {
  @include transition; // O
  @include transition(background-color, 0.5s);
}
```

### Truncar Texto

```scss
@mixin truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

@mixin line-clamp($lines: 2) {
  display: -webkit-box;
  -webkit-line-clamp: $lines;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

**Uso:**

```scss
.course-card__title {
  @include line-clamp(2); // Máximo 2 líneas
}
```

---

## 📂 scss/base/\_reset.scss

**Propósito:** Normalizar estilos por defecto del navegador.

### Contenido Clave:

```scss
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box; // Incluye padding en width
}

html {
  font-size: 16px;
  scroll-behavior: smooth;
}

body {
  font-family: $font-main;
  color: $secondary-color;
  background-color: $white;
}

img {
  display: block;
  max-width: 100%;
  height: auto;
}

button {
  border: none;
  background: none;
  cursor: pointer;
  font: inherit;
}

a {
  color: $primary-color;
  text-decoration: none;
}
```

**¿Qué hace?**

- Elimina márgenes/paddings por defecto
- Reset de estilos de navegador
- Imágenes responsive por defecto
- Botones personalizables
- Links sin decoración

---

## 📂 scss/base/\_typography.scss

**Propósito:** Estilos tipográficos globales.

```scss
h1 {
  font-size: $font-size-3xl;
  font-weight: $font-weight-bold;
}
h2 {
  font-size: $font-size-2xl;
  font-weight: $font-weight-bold;
}
h3 {
  font-size: $font-size-xl;
  font-weight: $font-weight-semibold;
}

strong {
  font-weight: $font-weight-bold;
}
em {
  font-style: italic;
}

code {
  font-family: $font-mono;
  background-color: $gray-light;
  padding: $spacing-xs $spacing-sm;
  border-radius: $border-radius-sm;
}
```

**¿Qué hace?**

- Define tamaños de encabezados globales
- Semantización de elementos
- Estilos consistentes para código

---

## 📂 scss/layout/\_grid.scss

**Propósito:** Sistema de grilla responsive.

### `.container`

```scss
.container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 $spacing-lg;
}
```

- Centrado automático
- Máximo ancho en desktop
- Padding responsive

### `.grid`

```scss
.grid {
  display: grid;
  gap: $spacing-lg;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
}
```

- Auto-responsive
- Mínimo 300px por columna
- Espacio igual entre elementos

### Variantes

```scss
.grid--3cols {
  grid-template-columns: repeat(3, 1fr);
}
.grid--4cols {
  grid-template-columns: repeat(4, 1fr);
}
```

**Cómo funciona:**

- Desktop: 3 o 4 columnas
- Tablet: 2 columnas
- Mobile: 1 columna

---

## 📂 scss/layout/\_header.scss

**Propósito:** Estilos del encabezado.

### Clases BEM:

```scss
.header              // Contenedor principal
├── .header__logo    // Logo/marca
├── .header__nav     // Navegación (lista)
├── .header__nav-link
└── .header__actions // Botones de acción
```

**Características:**

- Sticky (se queda arriba al scroll)
- Z-index 100 (sobre otros elementos)
- Sombra sutil
- Responsive (nav se adapta)

---

## 📂 scss/layout/\_footer.scss

**Propósito:** Estilos del pie de página.

### Clases BEM:

```scss
.footer                    // Contenedor
├── .footer__grid          // Grilla de secciones
├── .footer__section-title // Títulos de secciones
├── .footer__links         // Listas de links
├── .footer__divider       // Separador
├── .footer__credit        // Créditos
└── .footer__social        // Links sociales
```

**Características:**

- Fondo oscuro
- Grid responsive
- Links con hover effects
- Iconos sociales

---

## 📂 scss/components/\_buttons.scss

**Propósito:** Componente botón con todas sus variantes.

### Block: `.button`

```scss
.button {
  display: inline-flex;
  padding: $spacing-md $spacing-lg;
  border-radius: $border-radius-md;
  @include transition;
}
```

### Modificadores de Color:

```scss
.button--primary {
  background-color: $primary-color;
}
.button--secondary {
  border-color: $primary-color;
}
.button--success {
  background-color: $success-color;
}
.button--danger {
  background-color: $danger-color;
}
```

### Modificadores de Tamaño:

```scss
.button--small {
  padding: $spacing-sm $spacing-md;
}
.button--large {
  padding: $spacing-lg $spacing-2xl;
}
```

### Modificadores Especiales:

```scss
.button--full {
  width: 100%;
}
.button--icon {
  border-radius: $border-radius-full;
}
.button--loading {
  pointer-events: none;
  opacity: 0.7;
}
```

### Estados:

```scss
&:hover {
  background-color: darken($color, 10%);
}
&:active {
  transform: scale(0.98);
}
&:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

---

## 📂 scss/components/\_course-card.scss

**Propósito:** Tarjeta de curso (BEM completo).

### Estructura BEM:

```
.course-card
├── .course-card__image-container
├── .course-card__image
├── .course-card__tag
│   ├── .course-card__tag--new
│   ├── .course-card__tag--featured
│   └── .course-card__tag--warning
├── .course-card__content
├── .course-card__title
├── .course-card__description
├── .course-card__meta
├── .course-card__meta-item
├── .course-card__price
├── .course-card__price-current
├── .course-card__price-original
├── .course-card__discount
└── .course-card__button
```

### Modificadores:

```scss
.course-card--featured {
  border: 2px solid $accent-color;
}
.course-card--compact {
  /* Versión reducida */
}
```

### Efectos:

- Hover: Sombra + zoom de imagen
- Etiquetas posicionadas
- Truncado de texto
- Precio con descuento

---

## 📂 scss/components/\_profile.scss

**Propósito:** Tarjeta de perfil de usuario.

### Estructura BEM:

```
.profile
├── .profile__avatar
│   ├── .profile__avatar-image
│   └── .profile__avatar-status
├── .profile__info
│   ├── .profile__name
│   ├── .profile__role
│   └── .profile__bio
├── .profile__stats
│   └── .profile__stat
├── .profile__skills
│   ├── .profile__skills-title
│   ├── .profile__skills-list
│   └── .profile__skill-tag
└── .profile__actions
```

### Estados del Avatar:

```scss
.profile__avatar-status          // Online (verde)
.profile__avatar-status--offline // Offline (gris)
.profile__avatar-status--busy    // Ocupado (naranja)
```

### Variantes:

```scss
.profile--horizontal {
  /* Layout por defecto */
}
.profile--vertical {
  flex-direction: column;
}
.profile--compact {
  /* Versión reducida */
}
```

---

## 🔄 Flujo de Cascada CSS

```
1. Reset (_reset.scss)
   ↓
2. Tipografía base (_typography.scss)
   ↓
3. Componentes (buttons, cards, profiles)
   ↓
4. Media queries (responsiveness)
```

---

## 📊 Estadísticas del Proyecto

| Archivo            | Líneas   | Propósito     |
| ------------------ | -------- | ------------- |
| main.scss          | 11       | Importaciones |
| \_variables.scss   | 80+      | Variables     |
| \_mixins.scss      | 50+      | Mixins        |
| \_reset.scss       | 40+      | Reset         |
| \_typography.scss  | 30+      | Tipografía    |
| \_grid.scss        | 60+      | Grillas       |
| \_header.scss      | 60+      | Header        |
| \_footer.scss      | 80+      | Footer        |
| \_buttons.scss     | 100+     | Botones       |
| \_course-card.scss | 150+     | Tarjetas      |
| \_profile.scss     | 130+     | Perfiles      |
| **Total**          | **~800** | **Modular**   |

---

## ✅ Checklist de Implementación

- [x] Variables centralizadas
- [x] Mixins reutilizables
- [x] Reset normalizado
- [x] Grid responsive
- [x] Componentes BEM
- [x] Hover effects
- [x] Mobile first
- [x] CSS compilado
- [x] Documentación completa

---

**Cada archivo es pequeño, específico y reutilizable. ¡Así funciona la arquitectura modular! 🎯**
