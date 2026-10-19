# ✅ Testing

El frontend tiene dos niveles de tests:

| Nivel | Herramienta | Cantidad | Qué comprueba |
|-------|-------------|----------|---------------|
| **Unitarios y de componentes** | Vitest + Vue Test Utils (jsdom) | 431 tests en 80 archivos | Cada pieza por separado: componentes, vistas, layouts, router, servicios, store, composables y utilidades |
| **End-to-end** | Playwright | 71 tests en 14 archivos × 3 navegadores = **213 ejecuciones** | Recorridos completos en un navegador real, como lo haría un usuario |

Cobertura de los tests unitarios:

| Sentencias | Ramas | Funciones | Líneas |
|------------|-------|-----------|--------|
| 100 % (1347/1347) | 100 % (1093/1093) | 100 % (374/374) | 100 % (1271/1271) |

![Cobertura de tests del frontend](https://raw.githubusercontent.com/duran-ni/web-educAlba-frontend/main/src/assets/coverage-frontend.png)

---

## 🧪 Tests unitarios con Vitest

### Dónde están

Cada carpeta de `src` tiene su propia carpeta `__tests__`, con la misma estructura que el código:

```
src/components/workshop/WorkshopForm.vue
src/components/__tests__/workshop/WorkshopForm.spec.js
```

### Configuración

En `vite.config.js`, sección `test`:

| Opción | Valor | Para qué |
|--------|-------|----------|
| `environment` | `jsdom` | Simula el DOM del navegador dentro de Node |
| `globals` | `true` | `describe`, `it` y `expect` sin importarlos |
| `exclude` | `**/e2e/**` | Los tests de Playwright no los ejecuta Vitest |
| `coverage.provider` | `v8` | Cobertura con el motor de V8 |

### Patrones habituales

**Simular los servicios, nunca Axios.** Gracias a la capa de servicios, un componente se prueba sustituyendo el módulo entero:

```js
vi.mock('@/services/workshops', () => ({
  fetchAdminWorkshops: vi.fn(),
  deleteWorkshop: vi.fn(),
}))

fetchAdminWorkshops.mockResolvedValue({ data: [WORKSHOP_A, WORKSHOP_B] })
```

**Esperar a las promesas con `flushPromises`.** Como los datos se cargan en `onMounted` de forma asíncrona, el test espera a que se resuelvan antes de comprobar:

```js
const wrapper = mount(AdminDashboardView)
await flushPromises()

expect(wrapper.text()).toContain('Robótica')
```

**Probar también los errores.** Cada componente que llama a la API tiene un test en el que el servicio falla, para comprobar que muestra su mensaje de error:

```js
fetchAdminTeachers.mockRejectedValue(new Error('Network error'))
```

**`mount` o `shallowMount`.** Casi siempre `mount` (con los componentes hijos reales). `shallowMount` sustituye los hijos por *stubs* y se usa en algunas vistas grandes para probar solo su lógica.

**Lo que jsdom no tiene, se simula:**

| Falta en jsdom | Cómo se resuelve |
|----------------|------------------|
| `EventSource` | Se simula el composable entero: `vi.mock('@/composables/useDashboardSummaryStream', …)` |
| `<dialog>`: `showModal()` y `close()` | `HTMLDialogElement.prototype.showModal = vi.fn()` |
| `window.confirm` | `vi.spyOn(window, 'confirm').mockImplementation(() => true)`, y `mockReturnValueOnce(false)` para probar la cancelación |

**Pinia.** Los tests que usan el store crean uno nuevo antes de cada test con `setActivePinia(createPinia())`, para que el estado de un test no se cuele en el siguiente.

### Ejecutar

```bash
npm run test:unit              # modo watch: se repiten al guardar
npx vitest run                 # una sola vez (como en CI)
npm run test:unit:coverage     # con informe en coverage/index.html
npx vitest run WorkshopForm    # solo los archivos cuyo nombre coincide
```

---

## 🎭 Tests end-to-end con Playwright

### Sin backend: respuestas simuladas

Los tests e2e **no necesitan el backend arrancado**. Interceptan las peticiones con `page.route` y responden con datos preparados:

```js
await page.route('**/auth/me', (route) => {
  route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify({ id: 1, email: 'admin@educalba.com', roles: ['ADMINISTRADOR'] }),
  })
})

await page.goto('/dashboard')
await expect(page).toHaveURL('/admin')
```

| Ventaja | Por qué |
|---------|---------|
| Rápidos y estables | No dependen de la base de datos ni de su estado |
| Prueban los errores | Es fácil responder un `409` o un `500` para comprobar el mensaje que ve el usuario |
| Funcionan en CI | No hace falta levantar PostgreSQL ni el backend en GitHub Actions |

La contrapartida es que **no** comprueban la integración real con el backend; esa parte la cubren los tests de integración del backend.

### Qué se prueba

| Archivo | Área |
|---------|------|
| `auth/login`, `auth/register`, `auth/password-reset`, `auth/role-based-access` | Login, registro, recuperación de contraseña y redirecciones por rol |
| `public/workshops`, `public/contact`, `public/gallery`, `public/about` | Inscripción, contacto, galería con "Cargar más" y profesores |
| `user-dashboard` | Panel de la familia |
| `admin/workshops`, `admin/students`, `admin/teachers`, `admin/gallery` | Gestión desde el panel, incluidos los avisos de conflicto (`409`) |
| `navigation` | Rutas protegidas y página 404 |

### Localizar elementos como un usuario

Se usa sobre todo `getByRole` (con el nombre accesible), y también `getByText` o `getByPlaceholder`:

```js
await page.getByRole('button', { name: 'Entrar a clase' }).click()
await expect(page.getByRole('heading', { name: 'Panel de Administración' })).toBeVisible()
```

Así el test no depende de clases CSS, que pueden cambiar, sino de lo que ve y oye el usuario.

### Diálogos de confirmación

Los borrados piden confirmación con `window.confirm`. En Playwright se acepta o rechaza escuchando el evento `dialog` **antes** de hacer clic:

```js
page.once('dialog', (dialog) => dialog.accept())
await page.getByRole('button', { name: 'Eliminar carpeta' }).click()
```

### Configuración (`playwright.config.js`)

| Opción | Valor |
|--------|-------|
| Navegadores | Chromium, Firefox y WebKit (el motor de Safari) |
| `webServer` | Arranca `npm run dev` automáticamente antes de los tests |
| `fullyParallel` | Los tests se ejecutan en paralelo |
| En CI | 2 reintentos, 1 *worker* y `forbidOnly` (falla si se olvidó un `test.only`) |
| `trace` | Se guarda la traza al reintentar un test fallido, para poder depurarlo |

### Ejecutar

```bash
npx playwright install                  # solo la primera vez: descarga los navegadores
npm run test:e2e                        # todos
npx playwright test --project=chromium  # solo en un navegador
npx playwright test --ui                # modo visual, para depurar paso a paso
npx playwright show-report              # abre el último informe HTML
```

---

## 🤖 En la integración continua

GitHub Actions ejecuta los dos niveles en cada `push` y *pull request* a `main` y `dev`, y guarda el informe de Playwright como artefacto durante 7 días, también cuando los tests fallan. Ver [Flujo de trabajo](Flujo-de-trabajo).
