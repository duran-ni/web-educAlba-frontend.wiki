# 🧱 Arquitectura

El frontend es una **SPA** (*Single Page Application*): el navegador descarga la aplicación una vez y, a partir de ahí, Vue cambia de pantalla sin recargar la página, pidiendo solo datos JSON al backend.

El código está organizado en **capas con una responsabilidad cada una**, y la regla principal es que **los componentes nunca hablan directamente con Axios**.

---

## 💻 Tecnologías

| Categoría | Tecnología |
|-----------|-----------|
| Framework | Vue 3 (Composition API, `<script setup>`) |
| Build | Vite |
| Enrutado | Vue Router 4 (lazy loading y guards de autenticación y de rol) |
| Estado global | Pinia |
| Peticiones HTTP | Axios (instancia única con interceptores) |
| Estilos | Sass (SCSS modular) + metodología BEM, mobile-first |
| Tests unitarios y de componentes | Vitest + Vue Test Utils + jsdom |
| Tests end-to-end | Playwright (Chromium, Firefox y WebKit) |
| Cobertura | @vitest/coverage-v8 |
| Calidad de código | ESLint + Prettier |
| CI | GitHub Actions |

---

## 🧅 Capas

```mermaid
flowchart TB
    subgraph Presentación
        R[router<br/>rutas, guards y layouts]
        L[layouts<br/>Public · User · Admin]
        V[views<br/>una por pantalla]
        C[components<br/>piezas reutilizables]
    end
    subgraph Estado y lógica
        S[stores<br/>Pinia: authStore]
        CO[composables<br/>useDashboardSummaryStream]
        U[utils<br/>funciones puras]
        CF[config<br/>roles y datos de contacto]
    end
    subgraph Datos
        SV[services<br/>una función async por endpoint]
        H[http.js<br/>instancia única de Axios]
    end
    API[(API REST)]

    R --> L --> V --> C
    V --> SV
    C --> SV
    S --> SV
    V --> CO
    C --> U
    SV --> H --> API
    CO -->|EventSource| API
```

| Carpeta | Responsabilidad | Ejemplo |
|---------|-----------------|---------|
| `router/` | Qué vista se muestra en cada URL y quién puede verla | `/admin` exige el rol `ADMINISTRADOR` |
| `layouts/` | El "marco" de cada área: cabecera, menú y pie | `AdminLayout` con el menú de administración |
| `views/` | Una pantalla completa. Carga los datos y coordina sus componentes | `AdminDashboardView` |
| `components/` | Piezas reutilizables, agrupadas por área | `WorkshopCard`, `GalleryPhotoUploadForm` |
| `stores/` | Estado global compartido entre componentes | `authStore`: quién ha iniciado sesión |
| `composables/` | Lógica reutilizable con estado reactivo y ciclo de vida | `useDashboardSummaryStream` |
| `services/` | Una función `async` por endpoint de la API | `fetchWorkshops()`, `uploadGalleryPhoto()` |
| `utils/` | Funciones puras, sin dependencias de Vue | `formatWorkshopDate`, `formatWorkshopTime` |
| `config/` | Constantes compartidas | `ROLES`, datos de contacto |
| `styles/` | SCSS global: variables, mixins, *reset* | ver [Estilos SCSS y BEM](Estilos-SCSS-y-BEM) |

**¿Por qué tantas capas?** Cada cambio tiene un único sitio:

- Si cambia la URL del backend, solo se toca `.env`.
- Si cambia un endpoint, solo su función en `services/`.
- Si cambia cómo se gestiona una sesión caducada, solo `http.js`.

Y en los tests se puede simular un servicio entero con `vi.mock` sin tocar Axios.

---

## 📁 Estructura de carpetas

```
src
├── assets          # Imágenes y logo
├── components      # Componentes reutilizables, agrupados por área
│   ├── about       ├── auth        ├── footer      ├── gallery
│   ├── header      ├── home        ├── methodology ├── student
│   ├── teacher     └── workshop
├── composables     # Lógica reutilizable (useDashboardSummaryStream)
├── config          # Constantes compartidas (roles, datos de contacto)
├── layouts         # PublicLayout, UserLayout, AdminLayout
├── router          # Rutas y guards de autenticación y de rol
├── services        # Llamadas a la API, una por recurso (auth, workshops…)
├── stores          # Store de Pinia (auth)
├── styles          # SCSS: abstracts (variables, mixins), base, components
├── utils           # Funciones puras (formato de fechas y horas)
└── views           # Vistas por área: public, auth, user, admin

e2e                 # Tests end-to-end de Playwright: admin, auth, public y panel de la familia
```

Cada carpeta tiene su propia carpeta `__tests__` con los tests de sus archivos.

---

## 🚀 Cómo arranca la aplicación

`main.js` tiene un detalle importante: **comprueba la sesión antes de montar la aplicación**.

```js
const app = createApp(App)
app.use(createPinia())

const authStore = useAuthStore()

// Primero se comprueba si hay sesion activa y solo despues se instala el router
authStore.checkSession().finally(() => {
  app.use(router)
  app.mount('#app')
})
```

```mermaid
sequenceDiagram
    autonumber
    participant M as main.js
    participant S as authStore
    participant API as Backend
    participant R as router

    M->>S: checkSession()
    S->>API: GET /api/auth/me (solo con la cookie)
    alt la cookie de sesión sigue siendo válida
        API-->>S: 200 { id, email, roles }
        S->>S: user = datos
    else sin sesión
        API-->>S: 401 (esperado: no redirige)
        S->>S: user = null
    end
    M->>R: app.use(router)
    R->>R: primera navegación → el guard ya sabe si hay sesión
    M->>M: app.mount('#app')
```

**¿Por qué?** Al instalarse, el router hace su primera navegación y ejecuta el guard. Si el guard se ejecutara antes de comprobar la sesión, `isAuthenticated` sería `false` y quien recargara la página en `/admin` sería expulsado al login aunque su sesión fuera válida.

---

## 🧩 Vistas, componentes y comunicación entre ellos

- **Las vistas de los paneles cargan los datos** (llamando a los servicios) y se los pasan a los componentes por *props*. Por ejemplo, `AdminDashboardView` carga talleres, inscripciones y profesores y se los pasa a `AdminWorkshopsList` y `AdminTeachersList`.
- **Las secciones autónomas de la parte pública cargan sus propios datos**: `TeachersSection`, `GalleryGrid`, `NextWorkshopCard`, `WorkshopsList` o `WorkshopsCalendar` se pueden colocar en cualquier vista sin que esta tenga que preparar nada.
- **Los formularios llaman a su servicio** directamente (enviar el formulario es su responsabilidad) y emiten el resultado al terminar. Por ejemplo, `WorkshopForm` emite `created` o `updated`, y la vista recarga la lista.
- **Los componentes de presentación solo reciben *props* y emiten eventos** (`WorkshopCard`, `TeacherCard`, `NavToggle`…).
- **El estado global es mínimo**: solo el usuario autenticado vive en Pinia. El resto de datos pertenece a la vista que los muestra, porque no se comparten entre pantallas.

---

## ⚡ Carga diferida (*lazy loading*)

Todas las vistas y layouts se importan de forma dinámica en el router:

```js
{ path: 'galeria', name: 'gallery', component: () => import('@/views/public/GalleryView.vue') }
```

Vite genera un archivo JavaScript separado por vista, que solo se descarga cuando se visita esa ruta. Así, una familia que entra en la página de inicio no descarga el código del panel de administración.

---

## 🗺️ Diagramas relacionados

En la página [Diagramas](Diagramas) están el diagrama de casos de uso y el de capas, y los enlaces a los diagramas de secuencia del backend, que empiezan en el componente de Vue y terminan en la base de datos.
