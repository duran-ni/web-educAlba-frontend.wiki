# 📐 Diagramas

Diagramas del proyecto relacionados con el frontend. Los de la base de datos, las clases y las secuencias completas están en la [wiki del backend](https://github.com/duran-ni/web-educAlba-backend/wiki/Diagramas).

| Diagrama | Dónde |
|----------|-------|
| [Casos de uso](#-diagrama-de-casos-de-uso) | Esta página |
| [Capas del frontend](#-capas-del-frontend) | Esta página |
| [Flujo de navegación por rol](#-navegación-por-rol) | Esta página |
| Entidad-relación (Chen) | [Wiki del backend](https://github.com/duran-ni/web-educAlba-backend/wiki/Diagramas#-diagrama-entidad-relación-chen) |
| Base de datos (pata de gallo) | [Wiki del backend](https://github.com/duran-ni/web-educAlba-backend/wiki/Diagramas#️-diagrama-de-base-de-datos) |
| Clases | [Wiki del backend](https://github.com/duran-ni/web-educAlba-backend/wiki/Diagramas#-diagrama-de-clases) |
| Secuencia: login, inscripción pública, tiempo real y subida a la galería | [Wiki del backend](https://github.com/duran-ni/web-educAlba-backend/wiki/Diagramas#-diagramas-de-secuencia) |

Los diagramas de secuencia del backend empiezan en el componente de Vue (`LoginForm`, `WorkshopEnrollmentForm`, `AdminDashboardView`, `GalleryPhotoUploadForm`), así que también documentan el recorrido dentro del frontend.

---

## 🎭 Diagrama de casos de uso

Qué puede hacer cada actor en la aplicación. `Familia` y `Administrador` heredan de `Visitante`, así que también pueden usar todo lo público.

![Diagrama de casos de uso](https://raw.githubusercontent.com/duran-ni/web-educAlba-frontend/main/src/assets/diagrama-casos-de-uso.png)

---

## 🧅 Capas del frontend

Cómo se relacionan las piezas de la aplicación, desde el router hasta la API. La explicación de cada capa está en [Arquitectura](Arquitectura).

```mermaid
flowchart LR
    subgraph Vistas
        V[Views<br/>public · auth · user · admin]
        L[Layouts<br/>Public · User · Admin]
        C[Components<br/>header · workshop · gallery · teacher…]
    end
    R[Vue Router<br/>guards requiresAuth y role]
    S[(Pinia<br/>authStore)]
    CO[Composables<br/>useDashboardSummaryStream]
    SV[Services<br/>auth · workshops · gallery · teachers…]
    H[http.js<br/>Axios + interceptor 401]
    API[(API REST<br/>Spring Boot)]

    R --> L --> V --> C
    R -. comprueba sesión y rol .-> S
    V --> SV
    C --> SV
    S --> SV
    SV --> H -->|cookie JSESSIONID| API
    V --> CO -->|EventSource SSE| API
```

---

## 🧭 Navegación por rol

Qué ocurre cuando alguien intenta entrar en una zona privada. La lógica está en el guard del router (ver [Autenticación y rutas](Autenticación-y-rutas)).

```mermaid
flowchart TD
    A[Navegar a una ruta] --> B{"¿La ruta exige sesión?<br/>meta.requiresAuth"}
    B -- No --> OK[Mostrar la vista]
    B -- Sí --> C{¿Hay sesión?}
    C -- No --> L[Redirigir al login]
    C -- Sí --> D{"¿Tiene el rol de la ruta?<br/>meta.role"}
    D -- Sí --> OK
    D -- No --> E{¿Es administrador?}
    E -- Sí --> AD["Redirigir a /admin"]
    E -- No --> US["Redirigir a /dashboard"]
```
