# 🎨 Guía Visual - Componentes y Combinaciones

Referencia visual rápida de todos los componentes.

---

## 🔘 BUTTONS - Todos los Estilos

### Variantes de Color

```
┌─────────────┬──────────────┬─────────────┐
│  PRIMARY    │  SECONDARY   │  SUCCESS    │
│  (Azul)     │  (Contorno)  │  (Verde)    │
├─────────────┼──────────────┼─────────────┤
│  DANGER     │  LOADING     │  DISABLED   │
│  (Rojo)     │  (Opaco)     │  (Gris)     │
└─────────────┴──────────────┴─────────────┘
```

### Tamaños

```
Small       : padding: 0.5rem 1rem;
Default     : padding: 1rem 1.5rem;
Large       : padding: 1.5rem 3rem;
Full Width  : width: 100%;
```

### Estados

```
Normal      → Color completo
Hover       → Color más oscuro
Active      → Scale(0.98)
Disabled    → Opacity: 0.5
Loading     → Pointer-events: none
```

### Grupos de Botones

```
╔════════════╦════════════╦════════════╗
║  Guardar   ║ Cancelar   ║  Eliminar  ║
╚════════════╩════════════╩════════════╝
```

---

## 🎓 COURSE CARDS - Variantes

### Card Standard

```
┌──────────────────────────┐
│   [Imagen con Etiqueta]  │ ← Nuevo
├──────────────────────────┤
│ Título de Curso          │
├──────────────────────────┤
│ ⏱ 24h | 📊 Intermedio    │
│ ⭐ 4.8 (230)             │
├──────────────────────────┤
│ Descripción del curso... │
│ Con máximo 3 líneas      │
├──────────────────────────┤
│      [Ver Curso Button]  │
└──────────────────────────┘
```

### Card Featured (Destacada)

```
┌──────────────────────────┐
│   [Imagen con Etiqueta]  │ ← Destacado
├──────────────────────────┤
│ Título de Curso          │
├──────────────────────────┤
│ $49 ~~$99~~ -50%         │
├──────────────────────────┤
│ Descripción del curso... │
├──────────────────────────┤
│   [Inscribirse Button]   │
├──────────────────────────┤
│     (Borde naranja)      │
└──────────────────────────┘
```

### Card Compact

```
┌──────────────────────┐
│  [Imagen Pequeña]    │
├──────────────────────┤
│ Título Corto         │
├──────────────────────┤
│  [Detalles Button]   │
└──────────────────────┘
```

### Grid de Tarjetas

```
┌────────┐ ┌────────┐ ┌────────┐
│ Card 1 │ │ Card 2 │ │ Card 3 │
└────────┘ └────────┘ └────────┘

┌────────┐ ┌────────┐ ┌────────┐
│ Card 4 │ │ Card 5 │ │ Card 6 │
└────────┘ └────────┘ └────────┘
```

---

## 👤 PROFILES - Variantes

### Profile Horizontal (Para Equipos)

```
┌─────────────────────────────────────────────┐
│ [Avatar]  Nombre           Estadísticas      │
│  ●       Rol              24  150  4.9      │
│           Bio             Prj Cli  ⭐       │
│                       [Seguir] [Mensaje]    │
└─────────────────────────────────────────────┘
```

### Profile Vertical (Para Grillas)

```
┌──────────────────┐
│    [Avatar]      │
│       ●          │
├──────────────────┤
│  Nombre Apellido │
│  Cargo/Rol       │
├──────────────────┤
│  Skill 1  Skill2 │
│  Skill 3  Skill4 │
└──────────────────┘
```

### Profile Compact

```
┌──────────────────────┐
│ [Avatar] Nombre Rol  │
│          [Ver Botón] │
└──────────────────────┘
```

### Estados del Avatar

```
Online   → ● Verde
Offline  → ● Gris
Busy     → ● Naranja
```

---

## 📐 LAYOUTS - Grillas

### Grid Auto (Responsive)

```
Desktop:  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
          │ El1 │ │ El2 │ │ El3 │ │ El4 │
          └─────┘ └─────┘ └─────┘ └─────┘

Tablet:   ┌──────────┐ ┌──────────┐
          │ El1      │ │ El2      │
          └──────────┘ └──────────┘
          ┌──────────┐ ┌──────────┐
          │ El3      │ │ El4      │
          └──────────┘ └──────────┘

Mobile:   ┌──────────────┐
          │ El1          │
          └──────────────┘
          ┌──────────────┐
          │ El2          │
          └──────────────┘
```

### Grid 3 Columnas

```
Desktop:  ┌────────┐ ┌────────┐ ┌────────┐
          │ Col 1  │ │ Col 2  │ │ Col 3  │
          └────────┘ └────────┘ └────────┘

Tablet:   ┌──────────────┐ ┌──────────────┐
          │ Col 1        │ │ Col 2        │
          └──────────────┘ └──────────────┘
          ┌──────────────┐
          │ Col 3        │
          └──────────────┘

Mobile:   ┌──────────────┐
          │ Col 1        │
          ├──────────────┤
          │ Col 2        │
          ├──────────────┤
          │ Col 3        │
          └──────────────┘
```

---

## 🎨 PALETA DE COLORES

```
PRIMARY
┌────────────────────┐
│ #4A90E2            │  Azul principal
│ Botones, links     │
└────────────────────┘

SECONDARY
┌────────────────────┐
│ #333333            │  Gris oscuro
│ Texto principal    │
└────────────────────┘

ACCENT
┌────────────────────┐
│ #F5A623            │  Naranja
│ Destacados         │
└────────────────────┘

SUCCESS
┌────────────────────┐
│ #27AE60            │  Verde
│ Operaciones OK     │
└────────────────────┘

DANGER
┌────────────────────┐
│ #E74C3C            │  Rojo
│ Destructivas       │
└────────────────────┘

WARNING
┌────────────────────┐
│ #F39C12            │  Amarillo
│ Advertencias       │
└────────────────────┘

NEUTRAL
┌────────────────────┐
│ #FFFFFF    Blanco  │
│ #F5F5F5    Gris L  │
│ #CCCCCC    Gris D  │
│ #000000    Negro   │
└────────────────────┘
```

---

## 📏 ESCALA DE ESPACIADOS

```
1 unidad = 8px (1rem)

xs  (4px)   : Bordes, gaps pequeños
sm  (8px)   : Padding pequeño
md  (16px)  : Padding estándar
lg  (24px)  : Margin estándar
xl  (32px)  : Margin grande
2xl (48px)  : Margin muy grande
3xl (64px)  : Secciones completas

Visual:
├─ xs ─┤
├─── sm ───┤
├────── md ──────┤
├──────────── lg ────────────┤
├────────────────── xl ──────────────────┤
```

---

## 🔤 TIPOGRAFÍA

```
Encabezados

H1: 2.5rem (40px)
   Azul #4A90E2, Bold

H2: 2rem (32px)
   Gris #333, Bold

H3: 1.5rem (24px)
   Gris #333, Semibold

H4: 1.125rem (18px)
   Gris #333, Semibold

Body: 1rem (16px)
   Gris #333, Regular
   Line-height: 1.5

Small: 0.875rem (14px)
   Gris #666, Regular

Extra Small: 0.75rem (12px)
   Gris #999, Regular
```

---

## 🌑 SOMBRAS

```
Sombra SM
box-shadow: 0 2px 4px rgba(0,0,0,0.08)
► Uso: Hover en elementos

Sombra MD
box-shadow: 0 4px 12px rgba(0,0,0,0.1)
► Uso: Cards, containers

Sombra LG
box-shadow: 0 8px 24px rgba(0,0,0,0.12)
► Uso: Modales, elementos importantes

Sombra XL
box-shadow: 0 12px 32px rgba(0,0,0,0.15)
► Uso: Overlays, top-level elements
```

---

## 🔲 BORDES REDONDEADOS

```
SM    : 4px    (Inputs pequeños)
MD    : 8px    (Buttons, inputs)
LG    : 12px   (Cards)
FULL  : 9999px (Avatares, badges)

Visual:
└┬┘     ┣┫     ┗┫     ╭╮
 └─────┘       └─┐ └────╯
```

---

## ⚡ TRANSICIONES

```
Fast    : 0.15s ease-in-out
► Hover en elementos pequeños

Normal  : 0.3s ease-in-out
► Hover en componentes
► Cambios de color

Slow    : 0.5s ease-in-out
► Animaciones de entrada
► Transiciones de página
```

---

## 📊 BEM - Estructura Visual

```
Bloque (Block)
┌───────────────────────────┐
│ .button                   │
│                           │
└───────────────────────────┘

Bloque + Elemento
┌───────────────────────────┐
│ .button                   │
├──────────────┬────────────┤
│ .button__text│.button__icon│
└──────────────┴────────────┘

Bloque + Modificador
┌──────────────────────────┐
│ .button.button--primary  │
│ (Azul)                   │
└──────────────────────────┘

┌──────────────────────────┐
│ .button.button--secondary│
│ (Contorno)               │
└──────────────────────────┘

Bloque + Elemento + Modificador
┌───────────────────────────┐
│ .course-card              │
├───────────────────────────┤
│ .course-card__tag         │
│ .course-card__tag--new    │
│ (Verde)                   │
└───────────────────────────┘
```

---

## 📱 BREAKPOINTS - Responsive

```
Desktop (1200px+)
┌─────────────────────────────────────────┐
│ 4 columnas, espacios normales           │
└─────────────────────────────────────────┘

Tablet (768px - 1199px)
┌──────────────────────┐┌──────────────────┐
│ 2 columnas, espacios ││ reducidos         │
└──────────────────────┘└──────────────────┘

Mobile (< 768px)
┌──────────────────────┐
│ 1 columna            │
│ Stack vertical       │
│ Padding reducido     │
└──────────────────────┘
```

---

## 🎯 Combinaciones Populares

### CTA Hero

```
┌──────────────────────────┐
│ H1 Título Grande         │
│ Párrafo descriptivo      │
├──────────────────────────┤
│  [Primary Button]        │
│  [Secondary Button]      │
└──────────────────────────┘
```

### Card Grid

```
┌─────┐ ┌─────┐ ┌─────┐
│Card1│ │Card2│ │Card3│
└─────┘ └─────┘ └─────┘
┌─────┐ ┌─────┐ ┌─────┐
│Card4│ │Card5│ │Card6│
└─────┘ └─────┘ └─────┘
```

### Team Grid

```
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│Prof1 │ │Prof2 │ │Prof3 │ │Prof4 │
└──────┘ └──────┘ └──────┘ └──────┘
```

### Navigation + Content + Footer

```
┌─ HEADER ──────────────────────┐
│ Logo     [Nav]    [Login Btn] │
├────────────────────────────────┤
│                                │
│ [Content / Grid of Cards]      │
│                                │
├────────────────────────────────┤
│ FOOTER [Links] [Social]        │
└────────────────────────────────┘
```

---

## ✅ Checklist Visual

Cuando uses componentes, verifica:

- [ ] ¿El color es coherente?
- [ ] ¿El espaciado es consistente?
- [ ] ¿Es responsive?
- [ ] ¿Tiene hover effects?
- [ ] ¿El texto es legible?
- [ ] ¿La sombra es apropiada?
- [ ] ¿El tamaño es correcto?
- [ ] ¿Está bien alineado?

---

**Esta guía visual ayuda a entender la estructura sin leer código. ¡Úsala como referencia rápida! 🎨**
