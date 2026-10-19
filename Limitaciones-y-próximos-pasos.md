# 🔮 Limitaciones y próximos pasos

Lo que queda por hacer y lo que se sabe que se puede mejorar en el frontend. Las limitaciones del lado del servidor están en la [wiki del backend](https://github.com/duran-ni/web-educAlba-backend/wiki/Limitaciones-y-próximos-pasos).

---

## 🚀 Próximos pasos

| Prioridad | Tarea | Detalle |
|-----------|-------|---------|
| 1 | **Despliegue** | Publicar la web junto con el backend y configurar `VITE_API_URL` con la URL de producción |
| 2 | **Gestión de materiales, notas, avisos y agenda** | La API ya existe y está probada en el backend; falta su interfaz en el panel del administrador y en el de la familia |
| 3 | **Capturas reales en la documentación** | Añadir capturas de la aplicación terminada, en escritorio y en móvil |

---

## ⚠️ Limitaciones conocidas

| Limitación | Dónde | Posible solución |
|------------|-------|------------------|
| Inicio, Quiénes somos y Qué hacemos no tienen un `<h1>`, y la galería del administrador empieza en un `<h2>` | `HomeView`, `AboutView`, `WhatWeDoView`, `AdminGalleryView` | Usar el componente `PageHeading`, que ya existe y tiene tests pero no se usa en ninguna vista. Ver [Accesibilidad](Accesibilidad) |
| En una carpeta cuya portada es una foto antigua, al pulsar "Cargar más" la portada aparece dos veces y una foto no se llega a ver | Origen en el backend (paginación); se ve en `GalleryFolderView` | Corregirlo en el backend. Mientras tanto, el frontend podría descartar las fotos con un `id` ya cargado |
| Las confirmaciones de borrado usan `window.confirm`, que no sigue el estilo de la web | Listados de administración | Un diálogo propio con `<dialog>`, como los formularios del panel |
| Los tests *end-to-end* simulan el backend | `e2e/` | Añadir algunos tests contra el backend real en un entorno de pruebas, para cubrir la integración completa |

---

## ✅ Mejoras incorporadas durante el desarrollo

- **Mantener la sesión al recargar**: la aplicación comprueba si hay sesión antes de montarse, así que recargar `/admin` o `/dashboard` no expulsa al login (ver [Arquitectura](Arquitectura#-cómo-arranca-la-aplicación)).
- **Control de acceso por rol en el router**: al principio el router solo comprobaba que hubiera sesión; ahora comprueba también el rol de cada zona y lleva a cada usuario a su propio panel.
- **Sin la ventana nativa de login del navegador**: el backend dejó de enviar la cabecera `WWW-Authenticate`, que hacía aparecer la ventana gris del navegador.
- **Indicadores en tiempo real**: el panel del administrador pasó de refrescar el resumen solo tras sus propias acciones a recibir los avisos del servidor con SSE.
