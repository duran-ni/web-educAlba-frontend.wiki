# 🎓 Wiki del frontend de EducAlba

Bienvenida a la documentación del frontend de **EducAlba**, la plataforma web de una academia de refuerzo escolar y talleres infantiles. Es una SPA con **Vue 3**, **Vite**, **Vue Router**, **Pinia**, **Axios** y **Sass**, *responsive* (*mobile-first*) y accesible, que consume la API REST del [backend en Spring Boot](https://github.com/duran-ni/web-educAlba-backend).

El [README](https://github.com/duran-ni/web-educAlba-frontend#readme) es un resumen del proyecto. **Aquí está toda la documentación**: instalación, diseño, arquitectura, rutas, comunicación con la API, estilos, accesibilidad y tests.

---

## 📚 Contenido

| Página | Qué encontrarás |
|--------|-----------------|
| [Guía de instalación](Guía-de-instalación) | Requisitos, `.env`, arranque, comprobaciones y scripts |
| [Gestión del proyecto](Gestión-del-proyecto) | Jira: épicas, historias de usuario con criterios Gherkin, tareas y sprints |
| [Diseño y prototipos](Diseño-y-prototipos) | Proceso de diseño, identidad "cuaderno de clase", paleta, tipografías y prototipos |
| [Diagramas](Diagramas) | Casos de uso, capas del frontend, navegación por rol y enlaces a los diagramas del backend |
| [Arquitectura](Arquitectura) | Tecnologías, capas, estructura de carpetas y cómo arranca la aplicación |
| [Autenticación y rutas](Autenticación-y-rutas) | Sesión por cookie, store de Pinia, todas las rutas, guards por rol y layouts |
| [Comunicación con la API](Comunicación-con-la-API) | `http.js`, servicios, asincronía, subida de archivos, paginación y tiempo real |
| [Componentes](Componentes) | Catálogo de componentes y vistas, y patrones comunes |
| [Estilos SCSS y BEM](Estilos-SCSS-y-BEM) | Arquitectura Sass, variables, mixins, BEM y diseño *responsive* |
| [Accesibilidad](Accesibilidad) | Prácticas aplicadas y lista de comprobación para componentes nuevos |
| [Testing](Testing) | Tests unitarios con Vitest y *end-to-end* con Playwright |
| [Decisiones técnicas](Decisiones-técnicas) | Por qué se eligió cada solución |
| [Flujo de trabajo](Flujo-de-trabajo) | Ramas, Conventional Commits e integración continua |
| [Limitaciones y próximos pasos](Limitaciones-y-próximos-pasos) | Lo que queda por hacer y lo que se puede mejorar |
| [Solución de problemas](Solución-de-problemas) | Errores frecuentes y cómo resolverlos |

---

## ✨ Qué permite hacer la web

**👀 Visitantes**
- Consultar los talleres en un calendario y en un listado, e **inscribirse** sin necesidad de cuenta.
- Ver la galería de fotos y vídeos organizada en carpetas, con el botón "Cargar más".
- Conocer al equipo de profesores, la metodología y la historia de la academia.
- Enviar el formulario de contacto o el formulario rápido de interés de la portada.

**👨‍👩‍👧 Familias (`ALUMNO_FAMILIA`)**
- Registrarse junto con los datos del alumno, iniciar sesión (con opción "recordarme") y recuperar la contraseña por correo.
- Consultar su panel con los talleres en los que está inscrito el alumno.

**🛠️ Administración (`ADMINISTRADOR`)**
- Ver los indicadores de la academia **actualizados en tiempo real**.
- Crear, editar, activar o desactivar y eliminar talleres, y gestionar las inscripciones.
- Gestionar los alumnos.
- Gestionar el equipo de profesores, con subida de foto y vista previa.
- Gestionar la galería: crear y borrar carpetas, elegir la portada, subir varias fotos y vídeos a la vez, editar su descripción y borrarlos.

---

## ⚡ El proyecto en cifras

| | |
|---|---|
| Vistas | 17 |
| Componentes | 48, agrupados por área |
| Servicios de API | 9, más la instancia común `http.js` |
| Tests unitarios | 431 en 80 archivos · cobertura del 100 % |
| Tests *end-to-end* | 71 en 14 archivos × 3 navegadores = 213 ejecuciones |

---

## 🔗 Enlaces

- ⚙️ [Repositorio del backend](https://github.com/duran-ni/web-educAlba-backend) y su [wiki](https://github.com/duran-ni/web-educAlba-backend/wiki)
- 📄 [README del frontend](https://github.com/duran-ni/web-educAlba-frontend#readme)

**Autora:** Nieves Durán · Proyecto final del Bootcamp Java Fullstack de Factoría F5
