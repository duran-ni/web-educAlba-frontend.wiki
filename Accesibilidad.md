# ♿ Accesibilidad

La web la usan familias con niños pequeños, desde el móvil y con prisa, y debe poder usarla cualquier persona: con lector de pantalla, solo con teclado o con la vista cansada. Esta página recoge lo que se ha aplicado y una lista para revisar cada componente nuevo.

---

## 🏗️ Estructura semántica

- Cada layout tiene `<header>`, `<main>` y `<footer>`, así un lector de pantalla puede saltar directamente al contenido principal.
- Las zonas de navegación son `<nav>`, y cuando hay más de una en la página se distinguen con `aria-label`: "Navegación del panel de administración", "Navegación del área privada", "Redes sociales"…
- Las tarjetas son `<article>` (un taller, un profesor) y los bloques de contenido, `<section>`.
- Las vistas de talleres, refuerzo, galería, contacto, los formularios de acceso y los dos paneles empiezan con un único `<h1>`, y los títulos bajan de nivel a partir de ahí.

> ⚠️ **Pendiente:** `HomeView`, `AboutView` y `WhatWeDoView` no tienen ningún `<h1>`, y `AdminGalleryView` empieza en un `<h2>`. El componente `PageHeading` (que pinta un `<h1>` con subtítulo opcional) existe y tiene tests, pero ninguna vista lo usa todavía; sería la forma más sencilla de completar esas cuatro pantallas.
- Los botones son `<button>` y los enlaces son `<a>` o `<RouterLink>`; nunca un `<div>` con `@click`.

---

## 📝 Formularios

Todos los formularios siguen el mismo patrón:

```vue
<label for="contact-email">Email</label>
<input
  id="contact-email"
  v-model="email"
  type="email"
  :aria-invalid="Boolean(emailError)"
  :aria-describedby="emailError ? 'contact-email-error' : undefined"
/>
<p v-if="emailError" id="contact-email-error">{{ emailError }}</p>
```

| Técnica | Para qué |
|---------|----------|
| `<label for>` asociado a cada campo | El lector anuncia el nombre del campo, y al pulsar la etiqueta se activa el campo |
| `aria-invalid` | Anuncia que el campo tiene un error |
| `aria-describedby` | Lee el mensaje de error al llegar al campo |
| `role="alert"` en el mensaje de error del envío | Si el envío falla (por ejemplo, credenciales incorrectas), se anuncia en el momento en que aparece, sin que el usuario tenga que buscarlo |
| `role="status"` + `aria-live="polite"` en el mensaje de éxito | Se anuncia cuando el lector termina lo que está leyendo, de forma más discreta que una alerta |
| `type="email"`, `type="tel"`… | En el móvil aparece el teclado adecuado |
| Botón desactivado durante el envío | Evita envíos dobles y comunica que se está procesando |

---

## ⌨️ Teclado y foco

- **Todo se puede usar con el teclado**, porque se usan elementos nativos (`button`, `a`, `input`, `dialog`).
- **Foco visible con `:focus-visible`**: los botones y enlaces muestran un contorno de 2px (azul o amarillo, según el fondo) solo cuando se navega con el teclado, no al hacer clic con el ratón. En los campos de texto, el contorno se sustituye por un cambio de color del borde.
- **Diálogos con `<dialog>` nativo**: `showModal()` mueve el foco dentro del diálogo, lo mantiene ahí y permite cerrarlo con Escape.
- **Al cambiar de página**, el *scroll* vuelve arriba (`scrollBehavior` del router), para que la nueva página se lea desde el principio.

---

## 🍔 Menú móvil

El botón hamburguesa (`NavToggle`) informa de su estado:

```vue
<button
  type="button"
  :aria-expanded="isOpen"
  :aria-controls="controls"
>
  <span class="nav-toggle__bar"></span>
  <span class="nav-toggle__label">{{ isOpen ? 'Cerrar menú' : 'Abrir menú' }}</span>
</button>
```

- `aria-expanded` dice si el menú está abierto o cerrado.
- `aria-controls` apunta al `id` del menú que abre.
- El texto del botón cambia entre "Abrir menú" y "Cerrar menú".
- Mide 44×44 px, el tamaño mínimo recomendado para tocar con el dedo.

---

## 🖼️ Imágenes, iconos y vídeos

| Caso | Qué se hace |
|------|-------------|
| Imagen con información | `alt` descriptivo, por ejemplo `` `Foto de ${teacher.name}` `` |
| Foto de la galería | El pie de foto se usa como `alt`, o como etiqueta del vídeo |
| Imagen decorativa (miniaturas de carpetas, ilustraciones) | `alt=""`, para que el lector la ignore |
| Iconos SVG y de Material Symbols | `aria-hidden="true"`: el texto de al lado ya da la información |
| Enlaces que solo tienen un icono | `aria-label`, por ejemplo "Llamar a EducAlba" |
| Vídeos | Reproductor nativo `<video controls>`, accesible con el teclado |
| Mapa de Google | `<iframe>` con `title`, fuera del orden de tabulación (`tabindex="-1"`) porque el enlace que lo rodea ya lleva a Google Maps con su propio `aria-label` |

---

## 🎞️ Movimiento y color

- **`prefers-reduced-motion`**: si el usuario lo ha activado en su sistema, se anulan prácticamente todas las animaciones y transiciones (en `_reset.scss`).
- **Contraste**: el texto principal es casi negro (`#121c2a`) sobre fondos blancos o pastel.
- **El color nunca es la única pista**: los errores llevan siempre un texto, no solo un borde rojo.
- **Tamaños en `rem`**: si el usuario aumenta el tamaño de letra del navegador, toda la interfaz crece en proporción.

---

## 🧪 Accesibilidad en los tests

- Los tests de componentes comprueban los atributos ARIA del menú (`aria-expanded`, `aria-controls`).
- Los tests *end-to-end* de Playwright localizan los elementos sobre todo por su **rol accesible** y su nombre (`getByRole('button', { name: 'Entrar a clase' })`), igual que un lector de pantalla. Si un botón perdiera su nombre accesible, el test fallaría.

---

## ✅ Lista de comprobación

Antes de dar por terminado un componente:

- [ ] Si es una vista, ¿tiene un único `<h1>`?
- [ ] ¿Usa elementos semánticos (`button`, `nav`, `article`…) en vez de `div`?
- [ ] ¿Cada campo de formulario tiene su `label`?
- [ ] ¿Los errores de cada campo están enlazados con `aria-describedby` y marcados con `aria-invalid`?
- [ ] ¿El error del envío lleva `role="alert"` y el mensaje de éxito `role="status"`?
- [ ] ¿Las imágenes tienen `alt` (vacío si son decorativas)?
- [ ] ¿Los iconos decorativos llevan `aria-hidden="true"`?
- [ ] ¿Se puede usar entero con el teclado (Tab, Enter, Escape)?
- [ ] ¿Se ve dónde está el foco (`:focus-visible`)?
- [ ] ¿Funciona y se lee bien a 360px de ancho?
- [ ] ¿Las animaciones respetan `prefers-reduced-motion`?
- [ ] ¿Hay un test que lo localice por su rol accesible?
