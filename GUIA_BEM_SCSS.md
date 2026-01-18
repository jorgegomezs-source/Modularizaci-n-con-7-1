# 📚 Guía Práctica: BEM y Arquitectura SCSS

## 🎯 Entendiendo BEM

### ¿Por qué BEM?

Sin BEM:

```css
.button {
}
.button-primary {
} /* ¿Es primario o es un botón primario? */
.button-large {
} /* Confusión en la nomenclatura */
.header .button {
} /* Dependencia de contexto */
```

Con BEM:

```css
.button {
} /* Block */
.button__icon {
} /* Element */
.button--primary {
} /* Modifier */
.button--large {
} /* Modifier */
```

**Ventajas:**

- ✅ Nombres auto-descriptivos
- ✅ Sin especificidad innecesaria
- ✅ Escalable a proyectos grandes
- ✅ Fácil de mantener

---

## 🏗️ Estructura SCSS

### 1️⃣ ABSTRACTS (No genera CSS directo)

**\_variables.scss** - Define todo lo reutilizable:

```scss
// Colores
$primary-color: #4a90e2;

// Espaciados
$spacing-md: 1rem;

// Tipografía
$font-main: "Inter", sans-serif;
$font-size-lg: 1.125rem;
```

**\_mixins.scss** - Patrones reutilizables:

```scss
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

@mixin transition {
  transition: all 0.3s ease-in-out;
}

@mixin media-mobile {
  @media (max-width: 480px) {
    @content;
  }
}
```

---

### 2️⃣ BASE (Estilos globales)

**\_reset.scss** - Normalización:

```scss
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: $font-main;
  color: $secondary-color;
}
```

**\_typography.scss** - Tipografía por defecto:

```scss
h1 {
  font-size: $font-size-3xl;
}
h2 {
  font-size: $font-size-2xl;
}
p {
  margin-bottom: $spacing-md;
}
```

---

### 3️⃣ LAYOUT (Estructura de página)

**\_grid.scss** - Sistema responsive:

```scss
.container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: $spacing-lg;

  @include media-mobile {
    grid-template-columns: 1fr;
  }
}
```

**\_header.scss** - Encabezado:

```scss
.header {
  background-color: $white;
  position: sticky;
  top: 0;
}

.header__logo {
}
.header__nav {
}
.header__nav-link {
}
```

**\_footer.scss** - Pie de página:

```scss
.footer {
  background-color: $secondary-color;
}

.footer__link {
}
.footer__social-link {
}
```

---

### 4️⃣ COMPONENTS (Elementos reutilizables)

Cada componente es **independiente** y sigue **BEM**:

**\_buttons.scss**:

```scss
.button {
  padding: $spacing-md $spacing-lg;
  border-radius: $border-radius-md;
  @include transition;

  // MODIFICADORES
  &--primary {
    background-color: $primary-color;
    color: white;
  }

  &--secondary {
    border: 1px solid $primary-color;
    color: $primary-color;
  }

  &--large {
    padding: $spacing-lg $spacing-2xl;
  }
}
```

**\_course-card.scss**:

```scss
.course-card {
  border-radius: $border-radius-lg;
  box-shadow: $shadow-md;

  &:hover {
    transform: translateY(-4px);
  }
}

// ELEMENTOS
.course-card__image-container {
}
.course-card__image {
}
.course-card__title {
}
.course-card__description {
}
.course-card__button {
}

// MODIFICADORES
.course-card--featured {
  border: 2px solid $accent-color;
}

.course-card--compact {
  .course-card__description {
    display: none;
  }
}
```

---

## 📋 Checklist: Cómo Crear un Componente

### Paso 1: Definir la estructura HTML

```html
<div class="card">
  <!-- Block -->
  <img class="card__image" src="..." />
  <!-- Element -->
  <h3 class="card__title">Título</h3>
  <!-- Element -->
  <button class="card__button">...</button>
</div>
```

### Paso 2: Escribir los estilos (en order)

```scss
// 1. Block base
.card {
  padding: $spacing-lg;
  border-radius: $border-radius-lg;
  box-shadow: $shadow-md;
}

// 2. Elements
.card__image {
  width: 100%;
  border-radius: $border-radius-md;
}

.card__title {
  font-size: $font-size-lg;
  margin-bottom: $spacing-md;
}

// 3. Modifiers
.card--featured {
  border: 2px solid $accent-color;
}

.card--compact {
  padding: $spacing-md;
}
```

### Paso 3: Agregar responsiveness

```scss
.card {
  @include media-mobile {
    padding: $spacing-md;
  }
}
```

### Paso 4: Agregar interacción

```scss
.card {
  @include transition;

  &:hover {
    box-shadow: $shadow-lg;
    transform: translateY(-2px);
  }
}
```

---

## 🎨 Ejemplos Prácticos

### Button Component

**HTML:**

```html
<!-- Básico -->
<button class="button button--primary">Enviar</button>

<!-- Con tamaño -->
<button class="button button--primary button--large">Crear</button>

<!-- Secundario -->
<button class="button button--secondary">Cancelar</button>

<!-- Con estado -->
<button class="button button--primary" disabled>Deshabilitado</button>
```

**SCSS:**

```scss
.button {
  padding: $spacing-md $spacing-lg;
  border-radius: $border-radius-md;
  font-weight: $font-weight-medium;
  @include transition;

  &--primary {
    background-color: $primary-color;
    color: white;

    &:hover {
      background-color: darken($primary-color, 10%);
    }
  }

  &--secondary {
    background-color: transparent;
    border: 1px solid $primary-color;
    color: $primary-color;
  }

  &--large {
    padding: $spacing-lg $spacing-2xl;
    font-size: $font-size-lg;
  }

  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
}
```

---

### Course Card Component

**HTML:**

```html
<article class="course-card course-card--featured">
  <div class="course-card__image-container">
    <img src="..." class="course-card__image" />
    <span class="course-card__tag course-card__tag--new">Nuevo</span>
  </div>

  <div class="course-card__content">
    <h3 class="course-card__title">Título</h3>
    <p class="course-card__description">...</p>
    <button class="course-card__button">Ver más</button>
  </div>
</article>
```

**SCSS:**

```scss
.course-card {
  border-radius: $border-radius-lg;
  box-shadow: $shadow-md;
  @include transition;

  &:hover {
    box-shadow: $shadow-lg;
    transform: translateY(-4px);
  }
}

.course-card__image-container {
  position: relative;
  overflow: hidden;
  aspect-ratio: 16 / 9;
}

.course-card__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  @include transition;

  .course-card:hover & {
    transform: scale(1.05);
  }
}

.course-card__tag {
  position: absolute;
  top: $spacing-md;
  right: $spacing-md;
  padding: $spacing-xs $spacing-md;
  background-color: $accent-color;

  &--new {
    background-color: $success-color;
  }
}

.course-card__content {
  padding: $spacing-lg;
}

.course-card__title {
  font-size: $font-size-lg;
  margin-bottom: $spacing-md;
}

.course-card--featured {
  border: 2px solid $accent-color;
}
```

---

## ⚡ Tips y Trucos

### 1. Usa `@extend` para reutilizar estilos

```scss
.button--large {
  @extend .button; // Hereda todos los estilos de .button
  font-size: $font-size-lg;
}
```

### 2. Crea alias con variables

```scss
$base-padding: $spacing-md;
$base-margin: $spacing-md;

.card {
  padding: $base-padding;
}
```

### 3. Usa funciones SCSS

```scss
// Oscurecer un color
.button--primary:hover {
  background-color: darken($primary-color, 10%);
}

// Aclarar un color
.button--light {
  background-color: lighten($primary-color, 20%);
}
```

### 4. Mapas para variantes

```scss
$button-variants: (
  primary: $primary-color,
  secondary: $secondary-color,
  success: $success-color,
  danger: $danger-color,
);

@each $name, $color in $button-variants {
  .button--#{$name} {
    background-color: $color;
  }
}
```

### 5. Nesting para media queries

```scss
.button {
  padding: 1rem;

  @include media-mobile {
    padding: 0.75rem;
  }

  &--large {
    padding: 1.5rem;

    @include media-mobile {
      padding: 1rem;
    }
  }
}
```

---

## ❌ Anti-patterns: Lo que NO hacer

### ❌ Evitar especificidad innecesaria

```scss
/* MALO */
.header .button {
}
.header .button.button--primary {
}

/* BIEN */
.button {
}
.button--primary {
}
```

### ❌ Evitar nombres confusos

```scss
/* MALO */
.big-text {
}
.left-text {
}

/* BIEN */
.text--large {
}
.text--left {
}
```

### ❌ Evitar clases muy anidadas

```scss
/* MALO */
.button {
  .icon {
    .svg {
    }
  }
}

/* BIEN */
.button {
}
.button__icon {
}
.button__icon-svg {
}
```

### ❌ Evitar valores hardcodeados

```scss
/* MALO */
.card {
  margin-bottom: 24px;
  padding: 16px;
}

/* BIEN */
.card {
  margin-bottom: $spacing-lg;
  padding: $spacing-md;
}
```

---

## 🔍 Validar tu Código

### Buena estructura BEM:

```
✅ .button
✅ .button__text
✅ .button--primary
❌ .button-primary (usa -- para modificadores)
❌ .primary-button (el orden es confuso)
```

### Buena organización de archivos:

```
✅ scss/abstracts/_variables.scss
✅ scss/components/_buttons.scss
❌ scss/buttons.scss (sin carpeta)
❌ scss/my-buttons.scss (nombres inconsistentes)
```

---

## 📊 Comparación: Con vs Sin BEM

### ❌ SIN BEM (Caótico)

```css
.header {
}
.button {
}
.button-blue {
}
.big {
}
.header button {
}
.active {
}
```

### ✅ CON BEM (Claro)

```css
.button {
}
.button__text {
}
.button__icon {
}
.button--primary {
}
.button--large {
}
.header {
}
.header__nav {
}
.header__nav-link {
}
.header__nav-link--active {
}
```

---

## 🚀 Resumen

1. **BEM** = Nombres consistentes y mantenibles
2. **SCSS** = Organización en carpetas lógicas
3. **Variables** = Centraliza valores
4. **Mixins** = Reutiliza patrones
5. **Components** = Elementos independientes
6. **Responsive** = Mobile-first siempre

**Resultado:** Código escalable, fácil de mantener y entender. 🎉
