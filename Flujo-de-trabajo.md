# 🔄 Flujo de trabajo

Cómo se ha organizado el desarrollo del frontend: diseño previo, planificación en Jira, control de versiones con Git y comprobación automática con GitHub Actions.

---

## 🎨 Diseño antes de programar

Antes de escribir código se hicieron prototipos de todas las vistas y el diseño final en **Figma**. De ahí salieron la paleta, las tipografías y el estilo "cuaderno" que luego se trasladaron a `_variables.scss` y a los mixins.

---

## 📋 Planificación en Jira

El proyecto completo (frontend y backend) se gestionó con metodología ágil en Jira:

| Nivel | Cantidad |
|-------|----------|
| Épicas | 17: infraestructura, seguridad y una por cada vista de la web |
| Historias de usuario | 59, con criterios de aceptación en formato Gherkin (*Dado / Cuando / Entonces*) |
| Tareas y subtareas | 217 |
| Sprints | 3 |

Cada subtarea se corresponde con **una rama** y sus **commits atómicos**.

---

## 🌿 Ramas

| Rama | Para qué | Se sube a GitHub |
|------|----------|------------------|
| `main` | Código estable, con todos los tests en verde | Sí |
| `dev` | Integración: aquí se fusiona cada tarea terminada | Sí |
| `feature/…`, `fix/…`, `test/…`, `e2e/…`, `style/…`, `refactor/…`, `docs/…`, `chore/…` | Una rama por tarea, con el prefijo según el tipo de trabajo | No: viven solo en local y se borran al fusionarlas |

### El ciclo de una tarea

```bash
# 1. Partir de dev y crear la rama de la tarea
git checkout dev
git checkout -b feature/router-role-guard

# 2. Commits atómicos: un cambio lógico por commit
git add src/router/index.js
git commit -m "feat(router): enforce role-based access on protected routes"

git add src/router/__tests__/index.spec.js
git commit -m "test(router): cover role-based redirects for mismatched roles"

# 3. Fusionar en dev y subir
git checkout dev
git merge feature/router-role-guard
git push origin dev

# 4. Borrar la rama local
git branch -d feature/router-role-guard
```

Como es un proyecto individual, no hace falta `git pull` antes de fusionar, y como las ramas de tarea nunca se suben, no hay que borrarlas en el remoto.

### Pasar a `main`

```bash
git checkout main
git merge dev
git push origin main
git checkout dev
```

---

## ✍️ Conventional Commits

Los mensajes siguen [Conventional Commits](https://www.conventionalcommits.org/es/), en inglés, indicando el módulo cuando aplica:

| Tipo | Cuándo | Ejemplo real del repositorio |
|------|--------|------------------------------|
| `feat` | Funcionalidad nueva | `feat(router): enforce role-based access on protected routes` |
| `test` | Tests | `test(e2e): add public gallery end-to-end tests` |
| `fix` | Corregir un error | `fix(e2e): avoid WebKit dialog race in workshop delete-conflict test` |
| `style` | Cambios visuales (CSS) | `style(gallery): make folder cards square and match the admin panel's card size` |
| `refactor` | Mejorar el código sin cambiar lo que hace | `refactor(gallery): remove unreachable branch when clearing the selected folder on delete` |
| `docs` | Documentación | `docs: update README with current features, diagrams and test stats` |
| `ci` | Integración continua | `ci: define VITE_API_URL so unauthenticated requests fail cleanly in CI` |
| `chore` | Mantenimiento | `chore: renormalize line endings across the repository` |

> En el frontend, `style` se usa para cambios de estilos CSS. En la especificación de Conventional Commits, `style` está pensado para cambios de formato del código (espacios, punto y coma…), pero en este proyecto se ha usado para los cambios visuales, de forma coherente en todo el historial.

En el repositorio del frontend hay más de 500 commits. Después de `feat`, el tipo más usado es `test`, porque cada funcionalidad se acompaña de sus tests.

---

## 🤖 Integración continua

El workflow `.github/workflows/ci.yml` se ejecuta en cada `push` y *pull request* hacia `main` y `dev`:

```mermaid
flowchart LR
    A[push a dev o main] --> B[Node 22<br/>npm ci]
    B --> C[ESLint]
    C --> D[Vitest<br/>431 tests]
    D --> E[Playwright<br/>213 ejecuciones]
    E --> F[Guardar informe<br/>de Playwright]
    E --> G[vite build]
```

| Paso | Si falla… |
|------|-----------|
| `npm ci` | Instala exactamente las versiones de `package-lock.json`, para que CI use las mismas que en local |
| `npm run lint` | Hay errores de estilo de código |
| `npx vitest run` | Algún test unitario falla |
| `npx playwright test` | Algún recorrido de usuario falla. El informe HTML se guarda como artefacto 7 días **aunque falle**, para poder ver qué pasó |
| `npm run build` | El código no compila para producción |

En CI se define `VITE_API_URL=http://localhost:8080/api`. No hay backend en CI, pero así cualquier petición que no esté simulada falla de forma limpia (conexión rechazada) en lugar de ir a una URL sin definir.

> ℹ️ Es **integración continua (CI)**, no despliegue continuo (CD): el workflow comprueba y compila, pero todavía no publica la web en ningún servidor.
