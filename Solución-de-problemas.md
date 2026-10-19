# 🧯 Solución de problemas

Errores frecuentes al arrancar o desarrollar el frontend, y cómo resolverlos.

---

## Conexión con el backend

### ❌ La web carga, pero no aparecen datos (talleres, galería…)

**Posibles causas, por orden de probabilidad:**

1. **El backend no está arrancado.** Comprueba que `http://localhost:8080/api/public/workshops` responde en el navegador.
2. **Falta el archivo `.env`** o `VITE_API_URL` está mal escrita. Debe ser `http://localhost:8080/api`, con `/api` al final y sin barra final.
3. **Has cambiado `.env` con Vite en marcha.** Las variables se leen al arrancar: para `npm run dev` (Ctrl+C) y vuelve a ejecutarlo.

Abre las herramientas de desarrollo del navegador (F12), pestaña **Red** (*Network*), y mira qué URL se está pidiendo y qué responde.

### ❌ Error de CORS en la consola

```
Access to XMLHttpRequest at 'http://localhost:8080/api/...' from origin 'http://localhost:5173' has been blocked by CORS policy
```

**Causa:** el backend solo acepta peticiones con credenciales desde `http://localhost:5173`. Si Vite arrancó en otro puerto (por ejemplo `5174`, porque el `5173` estaba ocupado), el backend las rechaza.

**Solución:** cierra la otra aplicación que ocupa el `5173` y vuelve a arrancar. Fíjate en la URL que muestra Vite al arrancar. Usar `127.0.0.1:5173` en vez de `localhost:5173` también cuenta como otro origen.

### ❌ Inicio sesión correctamente, pero al entrar en el panel me devuelve al login

**Causa:** la cookie de sesión no viaja en las siguientes peticiones.

**Comprueba:**

- Que `http.js` mantiene `withCredentials: true`.
- Que entras por `http://localhost:5173` y no por `127.0.0.1`: las cookies se guardan por nombre de dominio, y son dos distintos.
- En F12 → **Aplicación** (*Application*) → **Cookies**, que existe `JSESSIONID` para `localhost`.

### ❌ Al recargar la página en `/admin` me manda al login

Si **no** has marcado "Recordarme" y has cerrado el navegador, es el comportamiento esperado: la sesión ha terminado. Si ocurre sin cerrar el navegador, revisa el punto anterior.

---

## Panel de administración

### ❌ Los indicadores no se actualizan solos

- Comprueba en F12 → **Red** que hay una petición a `summary/stream` en estado pendiente (es normal que no termine nunca: es la conexión abierta).
- Si no aparece, revisa que has iniciado sesión como administrador: el stream solo está disponible para ese rol.
- Recuerda que solo se actualizan al **crear o borrar** un taller o una inscripción; editar no cambia los indicadores.

### ❌ No puedo subir una foto o un vídeo

| Lo que ves | Causa |
|------------|-------|
| Mensaje de error al subir un archivo grande | Supera el límite de 15 MB del backend |
| Error en todas las subidas | Faltan las variables `CLOUDINARY_*` en el backend (responde `502`) |

### ❌ No puedo borrar un taller, un alumno o una carpeta

No es un error: el backend responde `409` porque el taller o el alumno tiene inscripciones, o la carpeta tiene fotos. La interfaz muestra el aviso; borra antes lo que depende de él.

---

## Tests

### ❌ `npm run test:e2e` falla con "Executable doesn't exist"

**Causa:** faltan los navegadores de Playwright.

**Solución:** `npx playwright install` (solo la primera vez, o tras actualizar Playwright).

### ❌ Los tests e2e fallan con un error de `webServer` o de puerto ocupado

Playwright arranca `npm run dev` por su cuenta. Si ya tienes Vite en marcha en el `5173`, lo reutiliza (`reuseExistingServer`). Si el puerto lo ocupa otra aplicación distinta, ciérrala.

### ❌ Un test e2e pasa en Chromium pero falla en WebKit o Firefox

Suele ser un problema de tiempos: el test hace una acción antes de que la página esté lista. Evita las esperas fijas y usa las aserciones de Playwright, que esperan solas (`await expect(locator).toBeVisible()`). En los diálogos de confirmación, registra `page.once('dialog', …)` **antes** del clic que los abre.

### ❌ Un test unitario falla con `EventSource is not defined` o `showModal is not a function`

jsdom no implementa esas APIs del navegador. Simula el composable o el método, como se explica en [Testing](Testing#-tests-unitarios-con-vitest).

---

## Estilos

### ❌ `Undefined variable` en un bloque de estilos

- Comprueba que el bloque es `<style lang="scss">`: sin `lang="scss"`, Vite no procesa Sass ni inyecta las variables.
- Comprueba el nombre exacto en `_variables.scss`.

### ❌ Un estilo de un componente afecta a otro

Los estilos no son `scoped`, así que dos componentes con el mismo nombre de clase chocan. Asegúrate de que todas las clases del componente empiezan por su propio bloque BEM. Ver [Estilos SCSS y BEM](Estilos-SCSS-y-BEM).
