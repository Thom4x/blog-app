# AGENTS.md

Guía para agentes de código que trabajen en este repositorio de blogs. 

## Estructura del repo
- `client/`: frontend en React 19 + Vite (ESM). En desarrollo, Vite redirige `/api` a `http://localhost:3003` (`client/vite.config.js`).
- `server/`: API en Express + Mongoose (CommonJS). Punto de entrada: `server/index.js`, que carga `server/app.js`.
- `e2e/`: tests de Playwright en `e2e/tests/*.spec.js`. Se ejecutan en serie (`workers: 1`, `fullyParallel: false`).
- El `package.json` raíz orquesta los paquetes con `concurrently` y `cross-env`. No hay configuración de workspaces de npm.

## Configuración
- Instala dependencias en cada paquete: `npm install`, `npm install --prefix server`, `npm install --prefix client` y `npm install --prefix e2e`. Los pasos completos están en `README.MD`.
- El servidor lee sus variables de `server/.env` (`server/utils/config.js`). Variables requeridas: `MONGODB_URI`, `TEST_MONGODB_URI` y `SECRET`. `PORT` es opcional y por defecto vale `3003`.
- En modo test, la configuración exige `TEST_MONGODB_URI` y falla si es igual a `MONGODB_URI`.
- No escribas valores reales de entorno en el repo ni en la documentación.

## Comandos
Ejecuta desde la raíz salvo que se indique otra cosa.

- Desarrollo (cliente y servidor): `npm run dev`
- Build del frontend: `npm run build` (genera `client/dist`)
- Producción: `npm start` (`NODE_ENV=production`; el servidor sirve la API y `client/dist`, y lanza error si `client/dist` no existe)
- Lint de todo: `npm run lint`
- Tests unitarios de todo: `npm test`

Comprobaciones por paquete:
- Servidor: `npm run lint --prefix server` y `npm test --prefix server`
- Cliente: `npm run lint --prefix client` y `npm test --prefix client`
- Un test del servidor, desde `server/`: `npx cross-env NODE_ENV=test node --test --test-concurrency=1 tests/blogs_api.test.js`. Mantén `--test-concurrency=1`, porque el script `npm test` busca `tests/*.test.js`.
- Un test del cliente: `npm test --prefix client -- src/tests/<archivo>.test.jsx`. Vitest, con `--coverage` incluido en el script.
- E2E: primero haz el build y luego ejecuta `npm run test:e2e`. Playwright arranca `npm run e2e:serve --prefix ..` (`NODE_ENV=test PORT=3003 node server/index.js`) y espera a `http://localhost:3003/api/ping`.

## Convenciones y detalles de implementación
- La API vive bajo `/api/*`. `POST /api/login` devuelve un token. Las mutaciones de blogs requieren `Authorization: Bearer <token>` (ver `server/utils/middleware.js` y `client/src/services/blogs.js`).
- `/api/testing/reset` solo está montado con `NODE_ENV=test` (`server/controllers/testing.js`). Los E2E dependen de esa ruta.
- El servidor sirve `client/dist` en producción o cuando el build existe. El fallback de SPA excluye `/api/*`.
- ESLint del cliente (`client/eslint.config.js`): comillas simples, sin punto y coma, saltos de línea Unix, `eqeqeq` y reglas de espaciado. Los tests usan los globals de Vitest.
- ESLint del servidor usa `@eslint/js` recomendado con globals de Node y navegador. Ignora `dist/`, `build/`, `node_modules/` y `coverage/`.

## Reglas de trabajo
- Haz solo lo que se pidió. No refactorices ni cambies archivos no relacionados.
- No añadas dependencias nuevas sin preguntar.
- No modifiques `vite.config.js`, `eslint.config.js` ni la lógica de autenticación sin avisar antes.
- Si una decisión técnica tiene trade-offs reales (estructura, estado, manejo de errores, testing), explica las opciones y pregunta antes de implementar. Si el código existente ya marca un patrón, síguelo sin preguntar.
- Los tests del cliente mockean servicios, así que no necesitan el backend levantado. Los E2E sí lo necesitan.

## Definición de terminado
Una tarea está terminada cuando:
1. `npm run lint` pasa sin errores en los paquetes afectados.
2. `npm test` pasa en los paquetes afectados.
3. Si cambió lógica, hay tests nuevos o actualizados que la cubran.
4. Si cambió flujo de usuario o rutas críticas, se ha ejecutado el E2E correspondiente.
5. El resumen final indica qué cambió, qué se verificó y qué quedó pendiente.

## CI y despliegue
- `.github/workflows/deploy_pipeline.yml` ejecuta jobs de backend y frontend filtrados por ruta y, después, los E2E en Chromium sobre Ubuntu. Los E2E necesitan los secretos `TEST_MONGODB_URI` y `SECRET`.
- El despliegue solo se lanza en push a `main`, cuando los E2E han pasado y el mensaje del commit no contiene `#skip`. Los pushes exitosos a `main` también generan un bump de tag de parche, con la misma regla de `#skip`.