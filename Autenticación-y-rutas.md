# 🔐 Autenticación y rutas

Esta página explica cómo sabe el frontend **quién ha iniciado sesión**, cómo **protege las pantallas** según el rol y cómo se organizan las rutas en **layouts**.

> 🔒 Todo lo que hace el frontend en este sentido es para la **experiencia de usuario**: no mostrar pantallas que no corresponden. La seguridad real la impone el backend, que rechaza cualquier petición sin la sesión o el rol adecuados. Ver [Seguridad en la wiki del backend](https://github.com/duran-ni/web-educAlba-backend/wiki/Seguridad).

---

## 🍪 Sesión por cookie, no por token

El frontend **no guarda ninguna credencial ni token**. Ni en `localStorage`, ni en `sessionStorage`, ni en una cookie accesible desde JavaScript.

1. En el login, la contraseña viaja **una sola vez** en la cabecera HTTP Basic.
2. El backend responde con una cookie `JSESSIONID` `HttpOnly`, que JavaScript no puede leer.
3. El navegador la envía sola en cada petición gracias a `withCredentials: true` en `http.js`.

```js
// services/auth.js
export function login(credentials) {
  return http.get('/auth/me', {
    auth: { username: credentials.email, password: credentials.password },
    params: credentials.rememberMe ? { 'remember-me': true } : undefined,
    skipAuthRedirect: true,
  })
}
```

| Detalle | Por qué |
|---------|---------|
| `auth: {…}` | Axios construye la cabecera `Authorization: Basic …` a partir del usuario y la contraseña |
| `remember-me: true` | Si se marca "Recordarme", el backend emite además una cookie que mantiene la sesión 14 días |
| `skipAuthRedirect: true` | Unas credenciales incorrectas devuelven `401`, pero aquí lo gestiona el propio formulario de login ("Usuario o contraseña incorrectos"); el interceptor global no debe redirigir |

---

## 🗃️ Store de autenticación (Pinia)

`stores/auth.js` guarda el usuario autenticado para que cualquier componente pueda consultarlo sin pasarlo de padres a hijos.

| Miembro | Tipo | Qué hace |
|---------|------|----------|
| `user` | `ref` | `null` o `{ id, email, roles }` |
| `isAuthenticated` | `computed` | `true` si `user` no es `null` |
| `login(credentials)` | `async` | Llama al servicio y guarda el usuario |
| `logout()` | `async` | Avisa al backend y **siempre** vacía `user`, aunque la petición falle (`try/finally`): si la sesión ya había caducado, el usuario tiene que quedar desconectado igualmente |
| `checkSession()` | `async` | Al arrancar, comprueba si la cookie sigue siendo válida. Un `401` aquí es normal (visitante sin sesión), no un error |

Está escrita con la sintaxis *setup store* (una función con `ref` y `computed`), la misma que se usa en los componentes con `<script setup>`.

### Tras el login

`LoginForm` redirige según el rol: el administrador a `/admin` y la familia a `/dashboard`. Los nombres de los roles salen de `config/roles.js` (`ROLES.ADMIN`, `ROLES.FAMILY`) para no repetir los literales del backend en cada componente.

---

## 🗺️ Rutas agrupadas por layout

Cada área de la aplicación tiene su **layout**: un componente con su propia cabecera y pie, dentro del cual se pintan las vistas hijas con `<RouterView />`.

```mermaid
flowchart TB
    R["/ (raíz)"]
    R --> P[PublicLayout<br/>cabecera completa + pie completo]
    R --> U[UserLayout<br/>meta: requiresAuth, role FAMILIA]
    R --> A[AdminLayout<br/>meta: requiresAuth, role ADMIN]
    R --> NF[PublicLayout → NotFoundView]

    P --> P1[Inicio · Talleres · Refuerzo · Quiénes somos<br/>Qué hacemos · Galería · Contacto]
    P --> P2[Login · Registro · Recuperar y restablecer contraseña]
    U --> U1["/dashboard"]
    A --> A1["/admin · /admin/alumnos · /admin/galeria"]
```

**¿Por qué así?** Antes de usar layouts anidados, `App.vue` tenía que calcular qué cabecera mostrar según la ruta. Ahora `App.vue` solo contiene `<RouterView />`, y añadir una pantalla nueva a un área es añadir una ruta hija: hereda la cabecera, el pie y la protección de su padre.

### Todas las rutas

| Ruta | Vista | Acceso |
|------|-------|--------|
| `/` | Inicio | Público |
| `/talleres` | Talleres (calendario, listado e inscripción) | Público |
| `/refuerzo` | Refuerzo por etapas | Público |
| `/quienes-somos` | Quiénes somos | Público |
| `/que-hacemos` | Qué hacemos | Público |
| `/galeria` | Galería (carpetas) | Público |
| `/galeria/:folderId` | Fotos y vídeos de una carpeta | Público |
| `/contacto` | Contacto y mapa | Público |
| `/login` · `/registro` | Login y registro | Público |
| `/recuperar-contrasena` · `/restablecer-contrasena` | Recuperación de contraseña | Público |
| `/dashboard` | Panel de la familia | Rol `ALUMNO_FAMILIA` |
| `/admin` | Panel de administración: indicadores, talleres, inscripciones y profesores | Rol `ADMINISTRADOR` |
| `/admin/alumnos` | Gestión de alumnos | Rol `ADMINISTRADOR` |
| `/admin/galeria` | Gestión de la galería | Rol `ADMINISTRADOR` |
| `/*` | Página 404 | Público |

---

## 🚧 Guard de navegación

`router.beforeEach` se ejecuta antes de cada cambio de ruta:

```js
router.beforeEach((to) => {
  const authStore = useAuthStore()

  // 1. Ruta privada sin sesion → al login
  if (to.meta.requiresAuth && !authStore.isAuthenticated) {
    return { name: 'login' }
  }

  // 2. Con sesion pero sin el rol necesario → a su propia zona
  if (to.meta.role && !authStore.user?.roles.includes(to.meta.role)) {
    return { name: authStore.user.roles.includes(ROLES.ADMIN) ? 'admin' : 'dashboard' }
  }
})
```

| Quién | Intenta entrar en | Resultado |
|-------|-------------------|-----------|
| Visitante sin sesión | `/admin` o `/dashboard` | Login |
| Familia | `/admin` | Su panel, `/dashboard` |
| Administrador | `/dashboard` | Su panel, `/admin` |
| Cualquiera | Ruta que no existe | Página 404 |

- El `meta` se define en la ruta padre (el layout), y Vue Router lo aplica a todas sus hijas.
- Si alguien con sesión entra en el área de otro rol, **no se le manda al login**, porque ya ha iniciado sesión: se le lleva a su propia zona.

---

## 🔁 Sesión caducada a mitad de uso

Si la sesión caduca mientras se usa la aplicación, la siguiente petición devuelve `401`. El interceptor de `http.js` lo detecta y lleva al login:

```js
http.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401 && !error.config?.skipAuthRedirect) {
      router.push({ name: 'login' })
    }
    return Promise.reject(error)
  }
)
```

El error se sigue propagando (`Promise.reject`), así que el componente que hizo la petición también puede reaccionar (por ejemplo, quitando su estado de carga).

---

## 🚪 Logout

`AdminNav` y `UserNav` llaman a `authStore.logout()` y después a `router.push({ name: 'home' })`. El backend invalida la sesión y borra la cookie, y el store vacía el usuario.

---

## 🔑 Registro y recuperación de contraseña

- **Registro** (`RegisterForm`): valida en el cliente (email con formato correcto, contraseña de al menos 8 caracteres, como exige el backend) y envía la contraseña codificada en Base64 con `btoa()`.
- **Recuperar contraseña** (`ForgotPasswordForm`): muestra siempre el mismo mensaje de éxito, exista o no el email, igual que hace el backend.
- **Restablecer** (`ResetPasswordForm`): lee el `token` de la URL del correo (`/restablecer-contrasena?token=…`). Si el enlace no trae token, muestra directamente el estado `invalid-link` sin llamar al backend.
