# 📡 Comunicación con la API

Todo el tráfico con el backend pasa por dos piezas: una **instancia única de Axios** (`services/http.js`) y una **capa de servicios** con una función por endpoint. Esta página explica cómo funcionan y los patrones asíncronos que se usan en las vistas.

---

## 🔌 `http.js`: una sola instancia de Axios

```js
const http = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true,
  headers: { 'Content-Type': 'application/json' },
})
```

| Opción | Para qué |
|--------|----------|
| `baseURL` | Los servicios escriben solo la ruta (`/public/workshops`); la URL del backend sale de `.env` |
| `withCredentials: true` | El navegador envía y recibe la cookie de sesión aunque el backend esté en otro origen (otro puerto). Sin esto, el login funcionaría pero la siguiente petición llegaría sin sesión |
| Interceptor de respuesta | Ante un `401` inesperado, lleva al login (ver [Autenticación y rutas](Autenticación-y-rutas#-sesión-caducada-a-mitad-de-uso)) |

### La opción `skipAuthRedirect`

Es una opción propia del proyecto (no de Axios) que se pasa en la configuración de la petición y que lee el interceptor. Sirve para las peticiones en las que un `401` **es un resultado normal**, no una sesión caducada:

- `getCurrentUser()` al arrancar: un visitante sin sesión recibe `401`.
- `login()` con credenciales incorrectas: el formulario muestra su propio error.

---

## 🧰 La capa de servicios

Hay un archivo por recurso del backend, y cada función devuelve la promesa de Axios:

| Servicio | Funciones |
|----------|-----------|
| `auth.js` | `login`, `logout`, `getCurrentUser`, `register`, `requestPasswordReset`, `resetPassword` |
| `workshops.js` | `fetchNextWorkshop`, `fetchWorkshops`, `fetchAdminWorkshops`, `createWorkshop`, `updateWorkshop`, `deleteWorkshop` |
| `enrollments.js` | `submitEnrollment` (pública), `fetchEnrollments`, `createEnrollment`, `deleteEnrollment` |
| `students.js` | `fetchStudents`, `createStudent`, `updateStudent`, `deleteStudent` |
| `teachers.js` | `fetchTeachers` (pública), `fetchAdminTeachers`, `createTeacher`, `updateTeacher`, `deleteTeacher`, `uploadTeacherPhoto` |
| `gallery.js` | `fetchGalleryFolders`, `fetchGalleryFolder` (públicas y paginadas), `fetchAdminGalleryFolders`, `createGalleryFolder`, `setGalleryFolderCover`, `deleteGalleryFolder`, `fetchAdminGalleryPhotos`, `uploadGalleryPhoto`, `updateGalleryPhotoCaption`, `deleteGalleryPhoto` |
| `dashboard.js` | `fetchDashboardSummary` (administrador), `fetchMyProfile`, `fetchMyWorkshops` (familia) |
| `contact.js` | `submitContactMessage` |
| `interestSubmissions.js` | `submitInterest` |

**Convención de nombres:** `fetch…` para leer, `create…` / `update…` / `delete…` para el CRUD, y `submit…` para enviar formularios públicos.

**Por qué los componentes no usan Axios directamente:** la URL, las cookies y el manejo de errores están en un solo sitio, los componentes no saben nada de HTTP y en los tests basta con simular el módulo del servicio (`vi.mock('@/services/workshops')`).

---

## ⏳ Patrones asíncronos

### Estado de cada petición con `status`

En lugar de varios booleanos (`isLoading`, `hasError`…) que podrían contradecirse, cada componente guarda **un único estado** como texto:

```js
// idle | submitting | success | error
const status = ref('idle')

async function handleSubmit() {
  if (!validate()) return

  status.value = 'submitting'
  try {
    await submitContactMessage(payload)
    status.value = 'success'
  } catch {
    status.value = 'error'
  }
}
```

La plantilla muestra cada estado con `v-if` / `v-else-if`, y el botón se desactiva durante `submitting` para evitar envíos dobles.

| Tipo de componente | Estados habituales |
|--------------------|--------------------|
| Formularios | `idle` → `submitting` → `success` o `error` |
| Listados | `loading` → `loaded` / `has-…` / `empty` / `error` |

### Varias peticiones en paralelo con `Promise.all`

Cuando una vista necesita varios datos independientes, los pide **a la vez** en lugar de uno detrás de otro:

```js
// AdminDashboardView: cuatro peticiones en paralelo al montar la vista
onMounted(async () => {
  await Promise.all([loadSummary(), loadWorkshops(), loadEnrollments(), loadTeachers()])
})
```

Si cada petición tarda 200 ms, en paralelo se tarda unos 200 ms en total, y no 800 ms.

Se usan dos variantes, según si los datos tienen sentido por separado:

| Variante | Dónde | Comportamiento si falla una petición |
|----------|-------|--------------------------------------|
| Cada `load…` con **su propio `try/catch` y su propio estado** | `AdminDashboardView` (resumen, talleres, inscripciones y profesores) y `UserDashboardView` (perfil y talleres) | Solo esa sección muestra su error; el resto del panel se ve igualmente |
| Un único `try/catch` alrededor del `Promise.all` | `AdminGalleryView` (carpetas + fotos) y `AdminStudentsView` (alumnos + inscripciones) | Toda la vista muestra el error, porque un dato no sirve sin el otro (las fotos se reparten por carpetas; cada alumno se muestra con su inscripción) |

```js
// AdminGalleryView: los dos resultados se necesitan juntos
const [foldersResponse, photosResponse] = await Promise.all([
  fetchAdminGalleryFolders(),
  fetchAdminGalleryPhotos(),
])
```

### Subida de varios archivos, uno detrás de otro

`GalleryPhotoUploadForm` permite elegir varias fotos o vídeos, pero los sube **de uno en uno** con `for…of` + `await`:

```js
// El pie de foto solo tiene sentido cuando se sube un unico archivo
const sharedCaption = files.value.length === 1 ? caption.value : ''

for (const file of files.value) {
  try {
    const response = await uploadGalleryPhoto({ image: file, caption: sharedCaption, folderId: props.folderId })
    emit('photo-uploaded', response.data)
  } catch {
    // Se detiene el resto del lote; los ya subidos se conservan
    status.value = 'error'
    return
  }
}

status.value = 'idle'
emit('all-uploaded')
```

- Cada subida correcta emite `photo-uploaded`, así el panel muestra la foto al instante sin esperar a las demás.
- Si un archivo falla, se muestra el error y se detiene el resto del lote; los que ya se habían subido se conservan.
- `all-uploaded` solo se emite si se han subido todos, y entonces el formulario se puede cerrar.
- El pie de foto solo se aplica si se sube un único archivo; con varios, cada uno se edita después por separado.

### Archivos con `FormData`

Un archivo no se puede enviar como JSON, así que se usa `multipart/form-data`:

```js
export function uploadGalleryPhoto({ image, caption, folderId }) {
  const formData = new FormData()
  formData.append('image', image)
  if (caption) formData.append('caption', caption)
  formData.append('folderId', folderId)

  return http.post('/admin/gallery', formData, {
    headers: { 'Content-Type': undefined },
  })
}
```

`'Content-Type': undefined` anula el `application/json` por defecto de la instancia. Así el navegador pone él mismo `multipart/form-data` con el separador (*boundary*) correcto entre los campos; si se escribiera a mano, faltaría ese separador y el backend no podría leer el archivo.

---

## 📄 Paginación con "Cargar más"

La galería pública pide las carpetas y las fotos **de 8 en 8**. El backend devuelve `hasMore` para saber si quedan más:

```js
async function loadPage(pageNumber) {
  const response = await fetchGalleryFolders(pageNumber, PAGE_SIZE)
  folders.value = [...folders.value, ...response.data.folders]
  hasMore.value = response.data.hasMore
  page.value = pageNumber
}
```

- Cada página nueva **se añade** a las ya cargadas, no las sustituye.
- El botón "Cargar más" se muestra solo mientras `hasMore` sea `true`, y se desactiva mientras carga.
- En `GalleryGrid`, además, se filtran las carpetas vacías: no se muestran carpetas sin fotos en la web pública.

---

## ⚡ Tiempo real con `EventSource`

El composable `useDashboardSummaryStream` mantiene actualizados los indicadores del administrador:

```js
export function useDashboardSummaryStream(onChange) {
  const eventSource = new EventSource(
    `${import.meta.env.VITE_API_URL}/admin/dashboard/summary/stream`,
    { withCredentials: true }
  )

  eventSource.addEventListener('summary-changed', () => {
    onChange()
  })

  // Al salir de la vista, se cierra la conexion
  onUnmounted(() => {
    eventSource.close()
  })

  return eventSource
}
```

| Detalle | Por qué |
|---------|---------|
| `EventSource` nativo, no Axios | Es la API del navegador para Server-Sent Events: mantiene la conexión abierta y **reconecta sola** si se corta |
| `withCredentials: true` | Para enviar la cookie de sesión; el stream solo está disponible para el administrador |
| El evento no trae datos | Solo avisa de que algo cambió; `onChange` (en la vista, `loadSummary`) vuelve a pedir el resumen |
| `onUnmounted` | Sin cerrarla, la conexión seguiría abierta en segundo plano al cambiar de pantalla |

**Por qué un composable:** encapsula la lógica y su limpieza en una función reutilizable, y se puede simular en los tests de la vista (jsdom no implementa `EventSource`).

Más detalle del lado del servidor en [Tiempo real con SSE (backend)](https://github.com/duran-ni/web-educAlba-backend/wiki/Tiempo-real-con-SSE).
