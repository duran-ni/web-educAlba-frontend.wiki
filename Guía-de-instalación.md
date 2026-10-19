# 🛠️ Guía de instalación

Guía completa para poner en marcha el frontend en local. El [README](https://github.com/duran-ni/web-educAlba-frontend#readme) tiene un resumen rápido de estos pasos.

---

## 1. Requisitos

| Herramienta | Versión | Para qué |
|-------------|---------|----------|
| Node.js | 22 o superior (incluye npm) | Instalar dependencias y ejecutar Vite |
| Git | Cualquiera | Clonar el repositorio |
| [Backend de EducAlba](https://github.com/duran-ni/web-educAlba-backend) | — | Necesario para usar la aplicación con datos reales. **No** hace falta para los tests |

```bash
node -v
npm -v
```

---

## 2. Instalar

```bash
git clone https://github.com/duran-ni/web-educAlba-frontend.git
cd web-educAlba-frontend
npm install
```

---

## 3. Configurar la URL de la API

```bash
cp .env.example .env
```

En Windows con PowerShell también funciona `cp`; en CMD, usa `copy .env.example .env`.

El archivo `.env` solo tiene una variable:

```env
VITE_API_URL=http://localhost:8080/api
```

- Vite solo expone al código las variables que empiezan por `VITE_`, y se leen con `import.meta.env.VITE_API_URL`.
- El valor se fija **al arrancar** Vite: si lo cambias, hay que parar y volver a ejecutar `npm run dev`.
- `.env` no se sube al repositorio; `.env.example` sí, como plantilla.

---

## 4. Arrancar

Primero el backend (ver su [guía de instalación](https://github.com/duran-ni/web-educAlba-backend/wiki/Guía-de-instalación)), y después:

```bash
npm run dev
```

La aplicación queda en `http://localhost:5173`.

> ℹ️ El puerto `5173` importa: el backend solo acepta peticiones con credenciales desde ese origen (CORS), y el enlace del correo de recuperación de contraseña también apunta ahí.

---

## 5. Comprobar que funciona

| Prueba | Resultado esperado |
|--------|--------------------|
| Abrir `/talleres` | Aparecen los talleres de ejemplo del backend |
| Iniciar sesión con el administrador inicial | Redirige a `/admin` y se ven los indicadores |
| Recargar la página en `/admin` | Sigue dentro (la sesión se conserva) |
| Crear un taller en otra pestaña | El indicador "Talleres activos" de la primera pestaña se actualiza solo |

---

## 6. Scripts

| Script | Qué hace |
|--------|----------|
| `npm run dev` | Servidor de desarrollo con recarga en caliente |
| `npm run build` | Build de producción en `dist/` |
| `npm run preview` | Sirve la build de producción en local |
| `npm run lint` | ESLint con corrección automática |
| `npm run format` | Formatea `src/` con Prettier |
| `npm run test:unit` | Vitest en modo *watch* |
| `npm run test:unit:coverage` | Vitest con informe de cobertura en `coverage/index.html` |
| `npm run test:e2e` | Playwright (la primera vez, `npx playwright install`) |

---

¿Algo no funciona? Consulta [Solución de problemas](Solución-de-problemas).
