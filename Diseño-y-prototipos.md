# 🎨 Diseño y prototipos

Todas las vistas se diseñaron **antes de programarlas**. Esta página recoge el proceso de diseño, la identidad visual y los prototipos.

> 🎨 **Diseño en Figma:** _(enlace pendiente)_

---

## 🛤️ Proceso de diseño

```mermaid
flowchart LR
    A[Boceto] --> B[Prototipos rápidos con IA<br/>Stitch]
    B --> C[Mockup y prototipo final<br/>Figma]
    C --> D[Desarrollo en Vue]
```

1. **Boceto**: estructura de cada página y qué contenido lleva.
2. **Prototipos rápidos con IA (Stitch)**: para explorar ideas de composición y estilo sin invertir mucho tiempo.
3. **Mockup y prototipo final en Figma**: el diseño definitivo de cada vista, del que salen los colores, las tipografías y los componentes.
4. **Desarrollo**: el diseño se traslada a variables de Sass y componentes de Vue (ver [Estilos SCSS y BEM](Estilos-SCSS-y-BEM)).

Vistas diseñadas: Inicio, Talleres, Refuerzo, Quiénes somos, Qué hacemos, Galería, Contacto, Login, Registro y los paneles de la familia y del administrador.

---

## 📓 Identidad visual: "cuaderno de clase"

El objetivo es **transmitir cercanía y confianza a las familias**, con la estética de un cuaderno escolar.

| Elemento | Cómo se aplica |
|----------|----------------|
| Fondo | Cuadriculado, como el de una libreta escolar (`.grid-background`) |
| Tarjetas y botones | Borde y sombra "dibujados a mano" (mixin `doodle-frame`) |
| Títulos | Letra manuscrita en algunos detalles |
| Galería | Carpetas cuadradas |
| Profesores | Fotos como polaroids inclinadas (o un avatar genérico si no hay foto) |

### Paleta

| Uso | Color | Variable |
|-----|-------|----------|
| Primario | `#1d4ed8` (azul) | `$color-primary` |
| Texto | `#121c2a` (casi negro) | `$color-text-dark` |
| Acento | `#fed01b` (amarillo) | `$color-accent-yellow` |
| Acento | `#ffafd3` (rosa) | `$color-accent-pink` |
| Fondo suave | `#f8f9ff` (azulado muy claro) | `$color-background-alt` |

### Tipografías

| Uso | Tipografía |
|-----|------------|
| Títulos | Space Grotesk |
| Texto | Be Vietnam Pro |
| Detalles manuscritos | Playwrite IN |

---

## 🖼️ Prototipos

Primeros prototipos generados con Stitch para explorar el estilo. El diseño final se ajustó después en Figma y durante el desarrollo, así que la web real no es idéntica.

| Inicio | Talleres | Refuerzo | Quiénes somos |
|--------|----------|----------|---------------|
| ![Prototipo de Inicio](https://raw.githubusercontent.com/wiki/duran-ni/web-educAlba-frontend/images/prototipo-inicio.png) | ![Prototipo de Talleres](https://raw.githubusercontent.com/wiki/duran-ni/web-educAlba-frontend/images/prototipo-talleres.png) | ![Prototipo de Refuerzo](https://raw.githubusercontent.com/wiki/duran-ni/web-educAlba-frontend/images/prototipo-refuerzo.png) | ![Prototipo de Quiénes somos](https://raw.githubusercontent.com/wiki/duran-ni/web-educAlba-frontend/images/prototipo-quienes-somos.png) |

| Qué hacemos | Galería | Contacto | Login |
|-------------|---------|----------|-------|
| ![Prototipo de Qué hacemos](https://raw.githubusercontent.com/wiki/duran-ni/web-educAlba-frontend/images/prototipo-que-hacemos.png) | ![Prototipo de Galería](https://raw.githubusercontent.com/wiki/duran-ni/web-educAlba-frontend/images/prototipo-galeria.png) | ![Prototipo de Contacto](https://raw.githubusercontent.com/wiki/duran-ni/web-educAlba-frontend/images/prototipo-contacto.png) | ![Prototipo de Login](https://raw.githubusercontent.com/wiki/duran-ni/web-educAlba-frontend/images/prototipo-login.png) |

---

## 📱 Diseño *responsive*

El diseño es ***mobile-first***: primero se maqueta para el móvil y después se amplía para tableta (768px) y escritorio (1024px). En el móvil, la navegación se recoge en un menú hamburguesa.

Detalle técnico en [Estilos SCSS y BEM](Estilos-SCSS-y-BEM#-responsive), y las prácticas de accesibilidad en [Accesibilidad](Accesibilidad).
