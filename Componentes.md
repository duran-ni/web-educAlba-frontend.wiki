# 🧩 Componentes

La aplicación tiene **48 componentes**, **17 vistas** y **3 layouts**. Todos usan la **Composition API** con `<script setup>` y guardan sus estilos con nomenclatura **BEM** en el mismo archivo `.vue`.

---

## 📐 Patrones comunes

| Patrón | Dónde | Cómo |
|--------|-------|------|
| **Estado único `status`** | Formularios y listados | Un `ref` con texto (`idle`, `submitting`, `success`, `error` o `loading`, `empty`…) en vez de varios booleanos. Ver [Comunicación con la API](Comunicación-con-la-API#-patrones-asíncronos) |
| **Modo crear / editar en el mismo formulario** | `WorkshopForm`, `TeacherForm`, `StudentForm` | Si reciben el objeto por *prop*, precargan sus datos y al guardar actualizan en vez de crear; emiten `created` o `updated` |
| **Eventos para avisar al padre** | Formularios y listados de administración | `created`, `updated`, `cancel`, `delete`, `edit`… La vista decide qué hacer (recargar, cerrar el diálogo) |
| **Validación en el cliente antes de llamar al backend** | Todos los formularios | Mismas reglas que el backend (email, 8 caracteres de contraseña, teléfono español de 9 dígitos que empieza por 6, 7, 8 o 9) para avisar al instante sin esperar a la respuesta |
| **Confirmación antes de borrar** | Listados de administración | `window.confirm(...)` antes de emitir el borrado, para evitar borrados por un clic accidental |
| **Diálogos modales** | Vistas de administración | Elemento nativo `<dialog>` con `showModal()`, que gestiona el foco y la tecla Escape sin librerías |
| **Contenido fijo fuera de la plantilla** | `Timeline`, `MethodologyBlocks`, `ReinforcementStages` | Los textos que no vienen del backend se definen como un *array* en el `<script>` y se pintan con `v-for` |

---

## 🗂️ Catálogo por área

### Comunes (`components/`)

| Componente | Qué hace |
|------------|----------|
| `AppLogo` | Logotipo de la academia |
| `PageHeading` | Título de página reutilizable |
| `ContactForm` | Formulario de contacto (nombre, email, asunto, mensaje) |
| `ReinforcementStages` | Etapas educativas de la página de Refuerzo, con sus materias y edades |

### Cabecera (`header/`)

| Componente | Qué hace |
|------------|----------|
| `AppHeader` | Cabecera con variantes por área (`full`, `admin`, `user`, `reduced`) |
| `NavMenu` | Los enlaces principales de la navegación pública |
| `NavToggle` | Botón del menú hamburguesa en móvil, con `aria-expanded` y `aria-controls` |
| `AdminNav` | Menú del panel de administración y cierre de sesión |
| `UserNav` | Menú del área de la familia y accesos a las páginas públicas |
| `LoginButton` · `RegisterButton` | Accesos al login y al registro |
| `DashboardButton` | Vuelve al panel que corresponde según el rol de quien ha iniciado sesión |

### Pie (`footer/`)

`AppFooter` (completo o reducido), `FooterContact`, `FooterSocial` y `FooterLegal`.

### Inicio (`home/`)

| Componente | Qué hace |
|------------|----------|
| `HeroWelcome` | Bienvenida de la página de inicio |
| `NextWorkshopCard` | Carga y muestra el próximo taller |
| `QuickInterestForm` | Formulario rápido de interés (nombre y curso a reforzar) |
| `QuickContactCta` | Llamada a la acción hacia el contacto |

### Quiénes somos (`about/`) y Qué hacemos (`methodology/`)

| Componente | Qué hace |
|------------|----------|
| `AboutIntro` | Presentación de la academia |
| `Timeline` | Historia de la academia en tres hitos |
| `TeachersSection` | Carga el equipo de profesores y gestiona los estados de carga, vacío y error |
| `TeacherCard` | Tarjeta de un profesor, como polaroid inclinada (o avatar genérico si no tiene foto) |
| `MethodologyBlocks` · `MethodologyIllustration` | Bloques de la metodología y su ilustración |

### Talleres (`workshop/`)

| Componente | Qué hace |
|------------|----------|
| `WorkshopsCalendar` | Calendario mensual con los días que tienen taller |
| `WorkshopsList` · `WorkshopCard` | Listado público de talleres y tarjeta de cada uno |
| `WorkshopEnrollmentForm` | Inscripción pública a uno o varios talleres |
| `MyWorkshopCard` | Taller en el que está inscrito el alumno (panel de la familia) |
| `AdminWorkshopsList` | Gestión de talleres con sus inscritos desplegables, activar o desactivar y borrar |
| `WorkshopForm` | Crear o editar un taller |

### Galería (`gallery/`)

| Componente | Qué hace |
|------------|----------|
| `GalleryGrid` | Carpetas de la web pública con paginación "Cargar más" |
| `GalleryFolderCard` | Tarjeta de carpeta con sus dos fotos más recientes. Si una es un vídeo, no se reproduce en la rejilla: se muestra una imagen fija que Cloudinary genera a partir del primer fotograma, cambiando la extensión de la URL a `.jpg` |
| `GalleryPhotoCard` | Foto (`<img>`) o vídeo (`<video controls>`). El pie de foto se usa como texto alternativo |
| `AdminGalleryFolderCard` | Carpeta en el panel, con su portada (o la foto más reciente si no hay portada) |
| `AdminGalleryFolderDetail` | Contenido de una carpeta: elegir portada, editar y borrar fotos, borrar la carpeta |
| `GalleryFolderForm` | Crear una carpeta |
| `GalleryPhotoUploadForm` | Subir una o varias fotos y vídeos |
| `GalleryPhotoEditForm` | Editar el pie de foto |

### Alumnos (`student/`) y profesores (`teacher/`)

| Componente | Qué hace |
|------------|----------|
| `StudentForm` | Crear o editar un alumno y su inscripción |
| `AdminTeachersList` | Gestión del equipo de profesores |
| `TeacherForm` | Crear o editar un profesor y subir su foto |

### Autenticación (`auth/`)

`LoginForm`, `RegisterForm`, `ForgotPasswordForm` y `ResetPasswordForm`. Ver [Autenticación y rutas](Autenticación-y-rutas).

---

## 🖼️ Vistas

| Área | Vistas |
|------|--------|
| Pública | `HomeView`, `WorkshopsView`, `ReinforcementView`, `AboutView`, `WhatWeDoView`, `GalleryView`, `GalleryFolderView`, `ContactView` |
| Autenticación | `LoginView`, `RegisterView`, `ForgotPasswordView`, `ResetPasswordView` |
| Familia | `UserDashboardView` |
| Administración | `AdminDashboardView` (indicadores, talleres, inscripciones y profesores), `AdminStudentsView`, `AdminGalleryView` |
| Otras | `NotFoundView` (404) |

---

## ✅ Al crear un componente nuevo

- [ ] Va en la carpeta de su área; si es reutilizable entre áreas, en `components/`
- [ ] `<script setup>`, *props* con tipo y `required` o `default`, y `defineEmits` con la lista de eventos
- [ ] Si llama a la API, lo hace mediante un servicio, nunca con Axios directamente
- [ ] Un único `status` para los estados de carga y error
- [ ] Estilos con un bloque BEM propio que coincide con el nombre del componente en *kebab-case* (ver [Estilos SCSS y BEM](Estilos-SCSS-y-BEM))
- [ ] Repasar la [lista de accesibilidad](Accesibilidad#-lista-de-comprobación)
- [ ] Su test en la carpeta `__tests__` de su área (ver [Testing](Testing))
