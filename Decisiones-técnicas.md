# 🧠 Decisiones técnicas

Registro de las decisiones importantes del frontend: qué se eligió, qué alternativas había y por qué.

---

## 1. Composition API con `<script setup>`

**Decisión:** todos los componentes usan la Composition API con la sintaxis `<script setup>`, y el store de Pinia también se escribe como una función (*setup store*).

**Por qué:** la lógica relacionada queda junta (el estado, la función que lo carga y su `onMounted`), se puede extraer a *composables* como `useDashboardSummaryStream` y hay menos código repetitivo que con la Options API.

---

## 2. Sesión por cookie, sin tokens en el navegador

**Decisión:** el frontend no guarda credenciales ni tokens; usa la cookie `HttpOnly` del backend con `withCredentials: true`.

**Por qué:** lo que se guarda en `localStorage` está al alcance de cualquier script de la página, y una cookie `HttpOnly` no. Detalle en [Autenticación y rutas](Autenticación-y-rutas).

**Coste:** hay que configurar CORS con credenciales en el backend, y al recargar la página hay que preguntar al backend si la sesión sigue activa (`checkSession()` en `main.js`).

---

## 3. Una capa de servicios entre los componentes y Axios

**Decisión:** ningún componente importa Axios; todos llaman a funciones de `services/`, que usan una instancia única `http.js`.

**Por qué:** la URL base, las cookies y la gestión del `401` están en un solo sitio, y en los tests se simula el servicio con `vi.mock` sin tocar la red. Ver [Comunicación con la API](Comunicación-con-la-API).

---

## 4. Pinia solo para lo que es realmente global

**Decisión:** solo el usuario autenticado está en un store. Talleres, alumnos, fotos… viven en la vista que los usa.

**Por qué:** esos datos no se comparten entre pantallas. Guardarlos en un store global obligaría a pensar cuándo se quedan desactualizados; pidiéndolos al entrar en la vista, siempre están al día.

---

## 5. Layouts anidados en el router

**Decisión:** cada área (pública, familia, administración) es una ruta padre con su layout, y las pantallas son rutas hijas.

**Por qué:** `App.vue` no necesita lógica para decidir qué cabecera mostrar, y la protección por rol (`meta`) se declara una sola vez en la ruta padre.

---

## 6. Server-Sent Events con un composable

**Decisión:** `EventSource` nativo dentro de `useDashboardSummaryStream`, que se cierra solo en `onUnmounted`.

**Por qué:** es la API estándar del navegador para recibir avisos del servidor, reconecta sola y no necesita librerías. Encapsularla en un composable garantiza que nunca se olvida cerrar la conexión.

---

## 7. Sass con BEM, sin `scoped`

**Decisión:** estilos globales por componente con nomenclatura BEM, y variables y mixins inyectados automáticamente por Vite.

**Por qué:** BEM evita los choques de nombres por convención, las clases se leen igual en el HTML y en el CSS, y la paleta y los *breakpoints* se cambian en un solo archivo. Ver [Estilos SCSS y BEM](Estilos-SCSS-y-BEM).

**Coste:** depende de la disciplina: si dos componentes usaran el mismo bloque, sus estilos chocarían, porque nada lo impide automáticamente.

---

## 8. Elementos nativos antes que librerías

**Decisión:** `<dialog>` para los modales, `window.confirm` para las confirmaciones, `<video controls>` para los vídeos y `EventSource` para el tiempo real. No se usa ninguna librería de componentes.

**Por qué:** menos dependencias, menos peso y accesibilidad de serie (el `<dialog>` gestiona el foco y la tecla Escape).

**Coste:** `window.confirm` no se puede personalizar visualmente; en una siguiente versión se podría sustituir por un `<dialog>` propio con el estilo de la web.

---

## 9. Tests *end-to-end* con respuestas simuladas

**Decisión:** los tests de Playwright interceptan las peticiones con `page.route` en lugar de usar el backend real.

**Por qué:** son rápidos, estables, funcionan en CI sin levantar PostgreSQL y permiten probar los casos de error. La integración real con la base de datos ya la cubren los tests del backend. Ver [Testing](Testing).

---

## 10. Validación duplicada en el cliente

**Decisión:** los formularios validan en el navegador con las mismas reglas que el backend (email, contraseña de 8 caracteres, teléfono español).

**Por qué:** el usuario ve el error al instante, sin esperar a la respuesta del servidor. **No sustituye** a la validación del backend, que es la que manda: cualquiera puede saltarse el JavaScript del navegador.
