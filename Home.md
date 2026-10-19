# 🎓 Wiki del frontend de EducAlba

Bienvenida a la wiki técnica del frontend de **EducAlba**, la plataforma web de una academia de refuerzo escolar y talleres infantiles. Es una SPA con **Vue 3**, **Vite**, **Vue Router**, **Pinia**, **Axios** y **Sass**. Es *responsive* (*mobile-first*) y accesible, y consume la API REST del [backend en Spring Boot](https://github.com/duran-ni/web-educAlba-backend).

El [README](https://github.com/duran-ni/web-educAlba-frontend#readme) es la puerta de entrada al proyecto: qué es, capturas, instalación, rutas y tests. Esta wiki va un paso más allá y explica **cómo está construido por dentro y por qué**.

---

## 📚 Contenido

| Página | Qué encontrarás |
|--------|-----------------|
| [Guía de instalación](Guía-de-instalación) | Puesta en marcha paso a paso, con el backend y sin él |
| [Arquitectura](Arquitectura) | Capas, carpetas y cómo arranca la aplicación |
| [Autenticación y rutas](Autenticación-y-rutas) | Login con sesión por cookie, store de Pinia, guards por rol y layouts |
| [Comunicación con la API](Comunicación-con-la-API) | `http.js`, servicios, asincronía, subida de archivos, paginación y tiempo real |
| [Componentes](Componentes) | Catálogo de componentes por área y patrones comunes |
| [Estilos SCSS y BEM](Estilos-SCSS-y-BEM) | Arquitectura Sass, variables, mixins, BEM y diseño *responsive* |
| [Accesibilidad](Accesibilidad) | Prácticas aplicadas y lista de comprobación para componentes nuevos |
| [Testing](Testing) | Tests unitarios con Vitest y *end-to-end* con Playwright |
| [Decisiones técnicas](Decisiones-técnicas) | Por qué se eligió cada solución |
| [Flujo de trabajo](Flujo-de-trabajo) | Git Flow, Conventional Commits e integración continua |
| [Solución de problemas](Solución-de-problemas) | Errores frecuentes y cómo resolverlos |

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
