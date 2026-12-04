# AGENTS.md (client)

Frontend del proyecto de blogs, escrito en React 19 + Vite (ESM). Se comunica con la API backend a través de rutas relativas `/api/*` y depende del proxy de Vite a `http://localhost:3003` en desarrollo (`vite.config.js`).

## Alcance
- Solo frontend (`React 19` + `Vite`, ESM). Las llamadas a la API usan rutas relativas `/api/*` y dependen del proxy de Vite a `http://localhost:3003` en desarrollo (`vite.config.js`).
- `../AGENTS.md` cubre el setup del repo completo, flujo server/e2e y CI.

## Comandos (ejecutar desde `client/`)
- Desarrollo: `npm run dev`
- Build: `npm run build` (salida en `dist/`)
- Lint: `npm run lint`
- Tests: `npm test` (`vitest run --coverage`, jsdom según `vite.config.js` + `testSetup.js`)
- Un test puntual: `npm test -- src/tests/Blog.test.jsx` (u otro `src/tests/*.test.jsx`)

## Convenciones de código
- ESLint es estricto (`eslint.config.js`): comillas simples, sin punto y coma, saltos de línea Unix, `eqeqeq`, sin espacios al final, espacios en llaves de objetos y espacios en flechas. `no-console` permitido; variables sin usar son error excepto `^[A-Z_]`.
- Respeta el formato existente; hay Prettier (`.prettierrc` es `{}`), pero las reglas de ESLint son la restricción fuerte.
- Componentes funcionales en `src/components/`; hooks en `src/hooks/`; API/localStorage en `src/services/`.
- Routing con `react-router-dom` (`BrowserRouter` en `main.jsx`, rutas en `App.jsx`).

## Arquitectura y buenas prácticas
- Mantén separación clara: UI en componentes, estado global/acciones en `src/hooks/useStore.js`, llamadas HTTP en `src/services/`, persistencia en `services/persistentUser.js`.
- Prefiere componentes pequeños y con responsabilidad única; reutiliza hooks/patrones existentes antes de agregar abstracciones nuevas.
- Evita duplicar lógica de estado o notificaciones: usa `use*Actions()` y `setNotification/clearNotification`.
- Mantén los efectos secundarios fuera del render; sigue el patrón actual (carga inicial en `App.jsx`, acciones async en el store).
- Antes de cambios de UI/arquitectura React, consulta la skill existente si hay una disponible en el entorno y aplica sus buenas prácticas cuando encajen con este proyecto.

## Estado / datos
- Estado global con Zustand en `src/hooks/useStore.js`. Usa los hooks selectores existentes (`useBlog`, `useUser`, `useNotification`, etc.) y `use*Actions()`; no leas el estado del store de forma ad hoc en componentes.
- Notificaciones vía `useNotificationActions().setNotification/clearNotification`; las acciones de blogs ya notifican éxito/error.
- Auth: `services/blogs.js` mantiene un token bearer a nivel de módulo (`setToken`). El login guarda el usuario en localStorage con la clave `loggedBlogappUser` vía `services/persistentUser.js`; al cargar, `App.jsx` restaura token/usuario y limpia localStorage inválido.
- `useField(type)` devuelve `{ type, value, onChange, onReset }`; se hace spread en inputs de MUI y se llama `onReset()` tras un submit exitoso cuando aplica.

## Tests
- Tests en `src/tests/*.test.jsx` con globals de Vitest + React Testing Library + `user-event`.
- Mockea hooks/servicios con `vi.mock(...)` y limpia con `vi.clearAllMocks()` en `beforeEach` (ver tests existentes).
- Renderiza componentes con rutas usando `MemoryRouter`; para rutas específicas pasa `initialEntries` que coincidan con la ruta.

## Forma de trabajar
- no añadir dependencias nuevas sin preguntar, no tocar vite.config.js ni eslint.config.js salvo que se pida y no modificar services/blogs.js en la lógica de auth sin avisar
- levantar el servidor backend (`npm run dev` en la raíz) antes de probar el frontend (`npm run dev` en `client/`)
- Haz solo lo que el usuario pida; no refactorices ni cambies archivos no relacionados sin necesidad.
- Al terminar, resume brevemente qué cambiaste y qué verificaste.
- Haz siempre preguntas cuando haya decisiones técnicas con trade-offs (estructura, estado, UX, manejo de errores, testing, naming) para debatirlas antes de asumir.