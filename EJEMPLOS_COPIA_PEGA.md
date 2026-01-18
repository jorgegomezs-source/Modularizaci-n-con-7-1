# 🔧 Ejemplos de Uso - Copia y Pega

Este archivo contiene ejemplos listos para copiar y pegar de cada componente.

---

## 📌 Botones

### Button Primary

```html
<button class="button button--primary">Enviar</button>
```

### Button Secondary

```html
<button class="button button--secondary">Cancelar</button>
```

### Button Success

```html
<button class="button button--success">Confirmar</button>
```

### Button Danger

```html
<button class="button button--danger">Eliminar</button>
```

### Button Large

```html
<button class="button button--primary button--large">Crear Proyecto</button>
```

### Button Small

```html
<button class="button button--primary button--small">OK</button>
```

### Button Full Width

```html
<button class="button button--primary button--full">Aceptar Términos</button>
```

### Button Disabled

```html
<button class="button button--primary" disabled>Deshabilitado</button>
```

### Button Loading

```html
<button class="button button--primary button--loading">Cargando...</button>
```

### Button Group

```html
<div class="button-group">
  <button class="button button--primary">Guardar</button>
  <button class="button button--secondary">Cancelar</button>
  <button class="button button--danger">Eliminar</button>
</div>
```

---

## 🎓 Course Cards

### Card Básica

```html
<article class="course-card">
  <div class="course-card__image-container">
    <img
      src="https://via.placeholder.com/400x225"
      alt="Curso"
      class="course-card__image"
    />
    <span class="course-card__tag course-card__tag--new">Nuevo</span>
  </div>
  <div class="course-card__content">
    <h3 class="course-card__title">Desarrollo Web Moderno</h3>
    <div class="course-card__meta">
      <div class="course-card__meta-item course-card__meta-item--duration">
        24 horas
      </div>
      <div class="course-card__meta-item course-card__meta-item--level">
        Intermedio
      </div>
    </div>
    <p class="course-card__description">
      Aprende las tecnologías web más actuales: HTML5, CSS3, JavaScript y React.
    </p>
    <button class="course-card__button">Ver curso</button>
  </div>
</article>
```

### Card Featured (Destacada)

```html
<article class="course-card course-card--featured">
  <div class="course-card__image-container">
    <img
      src="https://via.placeholder.com/400x225"
      alt="Curso"
      class="course-card__image"
    />
    <span class="course-card__tag course-card__tag--featured">Destacado</span>
  </div>
  <div class="course-card__content">
    <h3 class="course-card__title">Arquitectura SCSS Avanzada</h3>
    <div class="course-card__price">
      <span class="course-card__price-current">$49</span>
      <span class="course-card__price-original">$99</span>
      <span class="course-card__discount">-50%</span>
    </div>
    <p class="course-card__description">
      Domina SCSS, BEM y crea sistemas de diseño escalables.
    </p>
    <button class="course-card__button">Inscribirse</button>
  </div>
</article>
```

### Card Compacta

```html
<article class="course-card course-card--compact">
  <div class="course-card__image-container">
    <img
      src="https://via.placeholder.com/400x225"
      alt="Curso"
      class="course-card__image"
    />
    <span class="course-card__tag course-card__tag--new">Nuevo</span>
  </div>
  <div class="course-card__content">
    <h3 class="course-card__title">JavaScript Avanzado</h3>
    <button class="course-card__button course-card__button--outline">
      Detalles
    </button>
  </div>
</article>
```

### Card Grid (3 columnas)

```html
<div class="grid grid--3cols">
  <article class="course-card">
    <div class="course-card__image-container">
      <img src="..." alt="..." class="course-card__image" />
    </div>
    <div class="course-card__content">
      <h3 class="course-card__title">Curso 1</h3>
      <button class="course-card__button">Ver</button>
    </div>
  </article>

  <article class="course-card">
    <!-- Más cards... -->
  </article>
</div>
```

---

## 👤 Profiles

### Profile Horizontal

```html
<div class="profile">
  <div class="profile__avatar">
    <img
      src="https://via.placeholder.com/80"
      alt="Usuario"
      class="profile__avatar-image"
    />
    <div class="profile__avatar-status"></div>
  </div>

  <div class="profile__info">
    <h3 class="profile__name">Juan López</h3>
    <p class="profile__role">Frontend Developer</p>
    <p class="profile__bio">Especialista en React y diseño responsivo.</p>
  </div>

  <div class="profile__stats">
    <div class="profile__stat">
      <div class="profile__stat-value">24</div>
      <div class="profile__stat-label">Proyectos</div>
    </div>
    <div class="profile__stat">
      <div class="profile__stat-value">4.9</div>
      <div class="profile__stat-label">Rating</div>
    </div>
    <div class="profile__stat">
      <div class="profile__stat-value">150</div>
      <div class="profile__stat-label">Clientes</div>
    </div>
  </div>

  <div class="profile__actions">
    <button class="button button--primary">Seguir</button>
    <button class="button button--secondary">Mensaje</button>
  </div>
</div>
```

### Profile Vertical (Para Grillas de Equipo)

```html
<div class="profile profile--vertical">
  <div class="profile__avatar">
    <img
      src="https://via.placeholder.com/80"
      alt="Usuario"
      class="profile__avatar-image"
    />
    <div class="profile__avatar-status"></div>
  </div>

  <div class="profile__info">
    <h3 class="profile__name">María García</h3>
    <p class="profile__role">UX Designer</p>
  </div>

  <div class="profile__skills">
    <ul class="profile__skills-list">
      <li><span class="profile__skill-tag">Figma</span></li>
      <li><span class="profile__skill-tag">UI Design</span></li>
      <li><span class="profile__skill-tag">User Research</span></li>
    </ul>
  </div>
</div>
```

### Profile Compact

```html
<div class="profile profile--compact">
  <div class="profile__avatar">
    <img
      src="https://via.placeholder.com/64"
      alt="Usuario"
      class="profile__avatar-image"
    />
  </div>

  <div class="profile__info">
    <h3 class="profile__name">Carlos Ruiz</h3>
    <p class="profile__role">Backend Dev</p>
  </div>

  <div class="profile__actions">
    <button class="button button--primary button--small">Ver</button>
  </div>
</div>
```

### Profile Grid (Equipo)

```html
<div class="grid grid--4cols">
  <div class="profile profile--vertical">
    <div class="profile__avatar">
      <img src="..." alt="..." class="profile__avatar-image" />
      <div class="profile__avatar-status"></div>
    </div>
    <div class="profile__info">
      <h3 class="profile__name">Nombre 1</h3>
      <p class="profile__role">Posición</p>
    </div>
  </div>

  <!-- Más perfiles... -->
</div>
```

---

## 📐 Layout

### Container

```html
<main class="container">
  <!-- Contenido centrado con máximo ancho -->
</main>
```

### Grid Auto

```html
<div class="grid">
  <!-- Se adapta automáticamente -->
  <div>Elemento 1</div>
  <div>Elemento 2</div>
  <div>Elemento 3</div>
</div>
```

### Grid 3 Columnas

```html
<div class="grid grid--3cols">
  <div>Columna 1</div>
  <div>Columna 2</div>
  <div>Columna 3</div>
</div>
```

### Grid 4 Columnas

```html
<div class="grid grid--4cols">
  <div>Columna 1</div>
  <div>Columna 2</div>
  <div>Columna 3</div>
  <div>Columna 4</div>
</div>
```

### Header Básico

```html
<header class="header">
  <div class="header__container">
    <a href="#" class="header__logo">Pixel Perfect</a>

    <nav>
      <ul class="header__nav">
        <li>
          <a href="#" class="header__nav-link header__nav-link--active"
            >Inicio</a
          >
        </li>
        <li><a href="#" class="header__nav-link">Cursos</a></li>
        <li><a href="#" class="header__nav-link">Equipo</a></li>
      </ul>
    </nav>

    <div class="header__actions">
      <button class="button button--primary button--small">Ingresar</button>
    </div>
  </div>
</header>
```

### Footer Completo

```html
<footer class="footer">
  <div class="footer__container">
    <div class="footer__grid">
      <div>
        <h4 class="footer__section-title">Sobre Nosotros</h4>
        <ul class="footer__links">
          <li><a href="#" class="footer__link">Quiénes somos</a></li>
          <li><a href="#" class="footer__link">Misión</a></li>
          <li><a href="#" class="footer__link">Blog</a></li>
        </ul>
      </div>

      <div>
        <h4 class="footer__section-title">Cursos</h4>
        <ul class="footer__links">
          <li><a href="#" class="footer__link">Desarrollo Web</a></li>
          <li><a href="#" class="footer__link">Diseño</a></li>
          <li><a href="#" class="footer__link">Backend</a></li>
        </ul>
      </div>

      <div>
        <h4 class="footer__section-title">Comunidad</h4>
        <ul class="footer__links">
          <li><a href="#" class="footer__link">Foro</a></li>
          <li><a href="#" class="footer__link">Eventos</a></li>
          <li><a href="#" class="footer__link">Mentores</a></li>
        </ul>
      </div>

      <div>
        <h4 class="footer__section-title">Legal</h4>
        <ul class="footer__links">
          <li><a href="#" class="footer__link">Privacidad</a></li>
          <li><a href="#" class="footer__link">Términos</a></li>
          <li><a href="#" class="footer__link">Contacto</a></li>
        </ul>
      </div>
    </div>

    <div class="footer__divider">
      <div class="footer__credit">
        <span>&copy; 2024 Pixel Perfect. Todos los derechos reservados.</span>
        <ul class="footer__social">
          <li><a href="#" class="footer__social-link" title="Twitter">𝕏</a></li>
          <li>
            <a href="#" class="footer__social-link" title="LinkedIn">in</a>
          </li>
          <li><a href="#" class="footer__social-link" title="GitHub">⚡</a></li>
        </ul>
      </div>
    </div>
  </div>
</footer>
```

---

## 🎯 Estados de Avatar

### Online

```html
<div class="profile__avatar">
  <img src="..." class="profile__avatar-image" />
  <div class="profile__avatar-status"></div>
</div>
```

### Offline

```html
<div class="profile__avatar">
  <img src="..." class="profile__avatar-image" />
  <div class="profile__avatar-status profile__avatar-status--offline"></div>
</div>
```

### Ocupado

```html
<div class="profile__avatar">
  <img src="..." class="profile__avatar-image" />
  <div class="profile__avatar-status profile__avatar-status--busy"></div>
</div>
```

---

## 💡 Combinaciones Útiles

### Tarjeta de Producto Completa

```html
<div class="grid grid--3cols">
  <article class="course-card">
    <div class="course-card__image-container">
      <img src="..." alt="..." class="course-card__image" />
      <span class="course-card__tag course-card__tag--featured"
        >Bestseller</span
      >
    </div>
    <div class="course-card__content">
      <h3 class="course-card__title">Título del Curso</h3>

      <div class="course-card__meta">
        <div class="course-card__meta-item course-card__meta-item--duration">
          40 horas
        </div>
        <div class="course-card__meta-item course-card__meta-item--level">
          Avanzado
        </div>
        <div class="course-card__meta-item course-card__meta-item--rating">
          4.8 (320)
        </div>
      </div>

      <div class="course-card__price">
        <span class="course-card__price-current">$79</span>
        <span class="course-card__price-original">$129</span>
        <span class="course-card__discount">-39%</span>
      </div>

      <p class="course-card__description">
        Descripción del curso en máximo 3 líneas. Aprenderás lo mejor.
      </p>

      <button class="course-card__button">Comprar Ahora</button>
    </div>
  </article>
</div>
```

### Hero con Botones

```html
<section style="padding: 4rem 2rem; text-align: center;">
  <div class="container">
    <h1 style="font-size: 2.5rem; margin-bottom: 1rem;">
      Aprende Diseño Moderno
    </h1>
    <p style="font-size: 1.125rem; margin-bottom: 2rem; color: #666;">
      Domina BEM, SCSS y crea arquitecturas escalables con nosotros.
    </p>
    <div class="button-group">
      <button class="button button--primary button--large">
        Empezar Ahora
      </button>
      <button class="button button--secondary button--large">
        Ver Ejemplo
      </button>
    </div>
  </div>
</section>
```

---

## 📝 Notas Importantes

- Todos los componentes son **responsive** por defecto
- Los modificadores se combinan con `button button--primary button--large`
- Las grillas se adaptan automáticamente en móvil
- Los colores vienen de las variables SCSS
- Usa clases BEM: `.block__element--modifier`

---

**¡Copia, pega y personaliza! 🚀**
