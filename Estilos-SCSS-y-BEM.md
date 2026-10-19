# 🎨 Estilos SCSS y BEM

Los estilos están escritos en **Sass (SCSS)**, organizados en módulos, con nomenclatura **BEM** y enfoque ***mobile-first***. La identidad visual es la de un **cuaderno de clase**: fondo cuadriculado, bordes dibujados a mano y colores pastel.

---

## 📁 Arquitectura de los estilos

```
src/styles
├── abstracts               # No generan CSS por sí mismos: solo herramientas
│   ├── _variables.scss     # Colores, tipografías, breakpoints, cuadrícula
│   └── _mixins.scss        # respond-to() y doodle-frame
├── base
│   └── _reset.scss         # Reset, box-sizing y prefers-reduced-motion
├── components              # Estilos globales compartidos por varios layouts
│   ├── _grid-background.scss
│   └── _page-content.scss
└── main.scss               # Punto de entrada: reúne todo con @use
```

Además, **cada componente lleva sus propios estilos** en el bloque `<style lang="scss">` de su archivo `.vue`.

### Variables y mixins en todos los componentes, sin importarlos

En `vite.config.js`, Sass añade automáticamente al principio de cada bloque de estilos:

```js
css: {
  preprocessorOptions: {
    scss: {
      additionalData: `@use "@/styles/abstracts/variables" as *; @use "@/styles/abstracts/mixins" as *;`,
    },
  },
},
```

Así cualquier componente puede usar `$color-primary` o `@include respond-to(tablet)` directamente. Como `abstracts` solo contiene variables y mixins (no genera CSS), inyectarlo en cada archivo no duplica ningún estilo.

Se usa `@use` (el sistema de módulos moderno de Sass) en lugar del antiguo `@import`, que está obsoleto.

---

## 🎨 Variables

| Grupo | Variables |
|-------|-----------|
| Color principal y texto | `$color-primary` (`#1d4ed8`), `$color-text-dark` (`#121c2a`) |
| Fondos | `$color-background`, `$color-background-alt`, `$color-background-soft`, `$color-background-highlight` |
| Acentos pastel | `$color-accent-pink`, `$color-accent-yellow`, `$color-accent-green-soft`, `$color-accent-purple-soft`… |
| Estados | `$color-error`, `$color-green`, `$color-green-dark` |
| Tipografías | `$font-body` (Be Vietnam Pro), `$font-heading` (Space Grotesk), `$font-doodle` (Playwrite IN) |
| Breakpoints | `$breakpoint-tablet` (768px), `$breakpoint-desktop` (1024px) |
| Cuadrícula | `$grid-line-color`, `$grid-cell-size` (24px) |

Las tipografías se cargan desde Google Fonts en `index.html`.

**Regla:** ningún componente escribe un color en hexadecimal; siempre usa una variable. Así, cambiar la paleta es tocar un único archivo.

---

## 🧰 Mixins

### `respond-to($breakpoint)`: *media queries* *mobile-first*

```scss
@mixin respond-to($breakpoint) {
  @if $breakpoint == tablet {
    @media (min-width: $breakpoint-tablet) { @content; }
  } @else if $breakpoint == desktop {
    @media (min-width: $breakpoint-desktop) { @content; }
  }
}
```

Uso:

```scss
.nav-toggle {
  display: flex;               // en móvil, visible

  @include respond-to(tablet) {
    display: none;             // desde 768px, oculto (el menú se ve entero)
  }
}
```

**Mobile-first** significa que el estilo base es el del móvil y las *media queries* solo **añaden** cambios para pantallas más grandes (`min-width`). El CSS del móvil, que suele ser el dispositivo más limitado, es el más sencillo.

### `doodle-frame`: el marco dibujado a mano

```scss
@mixin doodle-frame {
  border: 2px solid $color-text-dark;
  border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px;
  box-shadow: 4px 4px 0 0 $color-text-dark;
}
```

El `border-radius` con valores tan distintos en cada esquina (y separados por `/` para el radio horizontal y vertical) hace que el borde parezca trazado a mano. La sombra desplazada sin difuminar da el efecto de "pegatina". Es la seña de identidad de tarjetas, marcos de imagen y botones destacados.

---

## 🧱 Metodología BEM

Cada componente define **un bloque** cuyo nombre coincide con el del componente en *kebab-case*:

| Parte | Sintaxis | Ejemplo en `NavToggle.vue` |
|-------|----------|----------------------------|
| **Bloque** | `bloque` | `.nav-toggle` |
| **Elemento** (parte del bloque) | `bloque__elemento` | `.nav-toggle__bar`, `.nav-toggle__label` |
| **Modificador** (variante o estado) | `bloque--modificador` | `.nav-toggle--active` |

```vue
<template>
  <button
    class="nav-toggle"
    :class="{ 'nav-toggle--active': isOpen }"
    :aria-expanded="isOpen"
  >
    <span class="nav-toggle__bar"></span>
    <span class="nav-toggle__label">{{ isOpen ? 'Cerrar menú' : 'Abrir menú' }}</span>
  </button>
</template>

<style lang="scss">
.nav-toggle {
  display: flex;

  &__bar {
    width: 24px;
    height: 2px;
    background-color: $color-text-dark;
  }

  &--active {
    // estado abierto
  }
}
</style>
```

- El `&` de Sass permite escribir `&__bar` dentro de `.nav-toggle` y obtener `.nav-toggle__bar`, sin repetir el nombre del bloque.
- Los modificadores se aplican con `:class` según el estado reactivo (`nav-toggle--active`, `app-header--reduced`, `app-footer--reduced`…).
- **Los selectores son, casi siempre, de una sola clase**, y no se usan ids para dar estilos. Así la especificidad es baja y predecible. Las pocas excepciones son estilos para contenido que no tiene clase propia: el enlace `a` dentro del texto final de los formularios de acceso y los iconos de Material Symbols (`.material-symbols-outlined`) dentro de un botón.

### ¿Por qué BEM si Vue tiene `scoped`?

Los estilos de los componentes **no** usan el atributo `scoped`: son globales. Lo que evita que choquen es BEM: como cada bloque lleva el nombre único de su componente, `.workshop-card__name` nunca afectará a `.teacher-card__name`. Además, las clases se leen igual en el HTML que en el CSS (sin atributos `data-v-…` generados) y se pueden localizar fácilmente desde las herramientas del navegador y los tests.

---

## 📱 Responsive

| Ancho | Breakpoint | Cambios típicos |
|-------|------------|-----------------|
| < 768px | (base) | Una columna, menú hamburguesa, márgenes laterales de 1rem |
| ≥ 768px | `tablet` | Menú completo, varias columnas, márgenes de 4rem |
| ≥ 1024px | `desktop` | Rejillas más anchas |

Otras técnicas:

- **Unidades relativas** (`rem`) para tamaños y espacios, que respetan el tamaño de letra elegido por el usuario.
- **Flexbox y Grid** con `gap` en lugar de márgenes entre elementos.
- **Imágenes fluidas**: el *reset* aplica `max-width: 100%` a `img`, `picture` y `svg`.
- **Áreas táctiles de al menos 44×44 px** en los botones del móvil, como `NavToggle`.

---

## 🎞️ Movimiento reducido

El *reset* desactiva prácticamente las animaciones y transiciones si el usuario lo ha pedido en su sistema operativo:

```scss
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

Más en [Accesibilidad](Accesibilidad).
